***
# select()

## select()의 특징

## select()의 mode 설정

1. `LT 모드`: select 함수의 3번째 인자를 설정하지 않거나, EPOLLONESHOT 플래그를 제외한 다른 플래그를 사용하지 않음으로써 설정할 수 있습니다.
2. `ET 모드`: select 함수의 3번째 인자로 EPOLLET 플래그를 설정함으로써 사용할 수 있습니다.
3. `Non Blocking 모드`: 파일 디스크립터를 O_NONBLOCK 플래그를 사용하여 생성한 뒤, select 함수를 호출할 때 timeout 값으로 0을 설정합니다.
4. `Blocking 모드`: select 함수를 호출할 때 timeout 값으로 NULL을 설정합니다.
5. `동기 모드`: select 함수를 호출하는 스레드는 블로킹됩니다.
6. `비동기 모드`: select 함수를 호출하는 스레드는 블로킹되지 않고, 나중에 이벤트가 발생하면 콜백 함수를 호출하도록 구현합니다.

***

# epoll()

## epoll()의 특징

## epoll()의 모드 설정

***

# kqueue()

## kqueue()의 특징

## kqueue()의 모드 설정

***