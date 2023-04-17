***

### try
1. server_socket 생성하기
2. server 생성하기
3. `server.run()`
    - `setChangeList`: EV_SET과 event의 push_back
    - `while`: 
        - `safeKevent`: kevent 
        - `for`: event를 감지해서 filter에 맞게 조건문으로 분기한다.
            1. error
                - `disconnectClient`
            2. `EVFILT_READ`
                1. server에게 connect 요청이 온 경우
                    - `safeAccept`
                    - `fcntl`
                    - `setChangeList`
                    - transaction 생성
                2. 이벤트가 발생한 client가 이미 연결되어있는 경우
                    - `executeRead`
                        - `disconnectClient`
                    - `executeMethod`
            3. `EVFILT_WRITE`
                - `executeWrite`
                    - `disconnectClient`
***

### catch
- catch 문에서 잡는 error 목록
    - server socket error
    - clinet socket error
    - `socket()` error
    - `bind()` error
    - `accept()` error
    - `listen()` error
    - `fcntl()` error
    - `kevent()` error
    - `read()` error
    - `write()` error

***