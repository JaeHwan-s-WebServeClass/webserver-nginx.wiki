
# select(), epoll(), kqueue()
select(), epoll(), kqueue()는 모두 네트워크 입출력 작업을 처리할 때 사용되는 함수입니다. 

1. `select()`

    ```c
    int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
    ```
    - 블로킹 방식
    - 여러 개의 소켓을 모니터링하고 데이터가 수신되는 이벤트가 발생하면 해당 소켓에 대한 파일 디스크립터를 반환합니다. 

2. `epoll()`

    ```c
    int epoll_create(int size);
    int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
    int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
    ```
    - select() 함수와 비슷하지만,
    - 이벤트 발생 시점에서 해당 소켓에 대한 상태를 알아내는 데에 유리합니다. 

3. `kqueue()`

    ```c
    int kqueue(void);
    int kevent(int kq, const struct kevent *changelist, int nchanges, struct kevent *eventlist, int nevents, const struct timespec *timeout);
    ```
    - FreeBSD와 MacOS에서 사용
    - 이벤트 발생 시점에서 해당 소켓의 상태를 알아내는 데에 특화되어 있습니다.

***
# select()

## select()의 특징

## select()의 mode 설정

select 함수를 사용할 때 아래의 모드들을 조합하여 사용할 수 있습니다. 하지만, 잘못 조합하면 예기치 않은 동작이 발생할 수 있으므로 주의가 필요합니다.

1. `LT 모드`: select 함수의 3번째 인자를 설정하지 않거나, EPOLLONESHOT 플래그를 제외한 다른 플래그를 사용하지 않음으로써 설정할 수 있습니다.
2. `ET 모드`: select 함수의 3번째 인자로 EPOLLET 플래그를 설정함으로써 사용할 수 있습니다.
3. `Non Blocking 모드`: 파일 디스크립터를 O_NONBLOCK 플래그를 사용하여 생성한 뒤, select 함수를 호출할 때 timeout 값으로 0을 설정합니다.
4. `Blocking 모드`: select 함수를 호출할 때 timeout 값으로 NULL을 설정합니다.
5. `동기 모드`: select 함수를 호출하는 스레드는 블로킹됩니다.
6. `비동기 모드`: select 함수를 호출하는 스레드는 블로킹되지 않고, 나중에 이벤트가 발생하면 콜백 함수를 호출하도록 구현합니다.

***
예기치 않은 동작이나 오류를 유발할 수 있는 모드의 조합

- `ET 모드 + Blocking 모드`: select 함수가 블로킹되기 때문에, 이벤트가 발생할 때까지 다른 작업을 수행할 수 없습니다. 이 경우, 애플리케이션이 대기 중인 이벤트를 처리할 수 없는 상황이 발생할 가능성이 있습니다.
- `Non-Blocking 모드 + 동기 모드`: Non-Blocking 모드에서는 select 함수가 바로 반환됩니다. 그러나 이후에 이벤트를 처리하기 위해 동기적으로 파일 디스크립터를 읽거나 쓰는 경우, 해당 작업에서 블로킹될 가능성이 있습니다. 이 경우, 애플리케이션의 Non-Blocking 모드 설정이 무시되는 상황이 발생할 수 있습니다.
- `Non-Blocking 모드 + ET 모드`: ET 모드에서는 이벤트가 발생했을 때, 파일 디스크립터의 상태를 처리하지 않은 채로 이벤트를 처리하면 안됩니다. 그러나 Non-Blocking 모드에서는 select 함수가 바로 반환되기 때문에, 애플리케이션이 이벤트를 처리하지 않은 채로 다음 이벤트를 처리하는 상황이 발생할 수 있습니다.

***

# epoll()

## epoll()의 특징

## epoll()의 모드 설정

1. `LT 모드` (EPOLLIN, EPOLLOUT)
2. `ET 모드` (EPOLLET)
3. `Non Blocking 모드` (O_NONBLOCK)
4. `Blocking 모드`
5. `동기 모드`
6. `비동기 모드`

epoll 함수는 이벤트 처리 모드(ET/LT)와 I/O 연산 방식(비동기/동기, 블로킹/논블로킹) 모두 설정 가능합니다. 이벤트 처리 모드는 epoll_event 구조체의 events 필드를 설정함으로써 설정 가능하며, I/O 연산 방식은 epoll_create 함수를 호출할 때 flags 인자를 설정함으로써 설정 가능합니다. flags 인자에 O_NONBLOCK 플래그를 설정하면 논블로킹 모드로 동작하며, 설정하지 않으면 블로킹 모드로 동작합니다. EPOLLET 플래그를 설정하면 ET 모드로 동작하며, 설정하지 않으면 LT 모드로 동작합니다.

## select()와 epoll()의 모드 비교

1. epoll을 사용하는 것이 select보다 더 효율적입니다. 특히 파일 디스크립터 수가 많은 경우 epoll을 사용하는 것이 성능상 이점이 있습니다.

2. LT(Lever-Triggered) 모드보다 ET(Edge-Triggered) 모드가 더 효율적입니다. ET 모드는 이벤트가 발생한 파일 디스크립터만 처리하기 때문에 이벤트 처리가 끝나면 다시 epoll_wait 함수를 호출하여 새로운 이벤트를 기다릴 수 있습니다. 반면에 LT 모드는 파일 디스크립터에 대한 이벤트가 발생하지 않는 한 epoll_wait 함수가 반환될 때까지 대기하므로 처리하지 않은 이벤트가 큐에 계속 쌓이게 됩니다.

3. Non-Blocking 모드를 사용하는 것이 블로킹 모드보다 효율적입니다. Non-Blocking 모드에서는 I/O 작업이 완료되지 않았더라도 다른 작업을 수행할 수 있기 때문입니다. 또한, Non-Blocking 모드에서는 I/O 작업이 완료되지 않은 상태에서 epoll_wait 함수를 호출하여 이벤트를 처리할 수 있습니다.

4. EPOLLONESHOT 플래그를 사용하여 epoll_event 구조체를 등록하는 것이 효율적입니다. EPOLLONESHOT 플래그를 사용하면 epoll_wait 함수가 반환한 이벤트 중 하나를 처리한 후에는 다시 해당 파일 디스크립터를 epoll_event 구조체에 등록해주어야 하므로, 이벤트 처리 중 다른 이벤트가 발생하지 않도록 보장할 수 있습니다.

5. 동기/비동기 모드는 사용하는 API나 라이브러리에 따라 달라지기 때문에 상황에 따라서 적절히 선택해야 합니다. 일반적으로는 비동기 모드가 I/O 처리에 있어서 더 효율적이지만, 동기 모드를 사용해야 하는 경우도 있습니다. 예를 들어, 파일 디스크립터에 대한 입출력 작업이 짧은 시간 내에 처리될 것으로 예상되는 경우에는 동기 모드를 사용하는 것이 더 효율적일 수 있습니다.

***

# kqueue()

## kqueue()의 특징
- 동기 방식
- blocking과 non-blocking 둘 다 가능
- LT와 ET 둘 다 지원합니다. 또한, 이벤트 플래그를 통해 더 다양한 이벤트 모드를 지원합니다.

## kqueue()의 blocking/non-blocking

```c
// 공통부분
int kq = kqueue();

struct kevent kev;
EV_SET(&kev, fd, EVFILT_READ, EV_ADD, 0, 0, NULL);

int n_events = kevent(kq, &kev, 1, NULL, 0, NULL);
if (n_events < 0) {
    perror("kevent");
    exit(1);
}
```
1. blocking mode: 

    ```c
    // 이벤트가 발생할 때까지 블록킹 대기
    struct kevent events[10];
    n_events = kevent(kq, NULL, 0, events, 10, NULL);
    if (n_events < 0) {
        perror("kevent");
        exit(1);
    }

    // 이벤트 처리
    for (int i = 0; i < n_events; i++) {
        // ...
    }
    ```
    - kevent() 호출에서 NULL을 전달하면, kqueue는 이벤트가 발생할 때까지 블록킹 대기하게 됩니다.

2. non-blocking mode: 

    ```c
    // 즉시 반환되는 non-blocking 대기
    struct kevent events[10];
    n_events = kevent(kq, NULL, 0, events, 10, &(struct timespec){0,0});
    if (n_events < 0) {
        perror("kevent");
        exit(1);
    }

    // 이벤트 처리
    for (int i = 0; i < n_events; i++) {
        // ...
    }
    ```

    - kevent() 호출에서 &(struct timespec){0,0}을 전달하면, 이벤트가 발생하지 않으면 즉시 반환되게 됩니다.

***