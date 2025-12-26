클라이언트 요청 처리에 대해 깊이 있는 학습을 하던 도중, Socket에 대한 깊이 있는 지식이 필요하다는 생각이 들어 학습을 진행하였습니다.

최종적으로 C언어를 통해 TCP 서버를 구축하여 간단한 통신을 진행해 볼 예정입니다.

# 01. 들어가면서

## 개요

<img width="545" height="435" alt="image" src="https://github.com/user-attachments/assets/99720d01-d998-43e8-afab-99483a99fb86" />

TCP/IP 프로토콜은 계층 구조로 구성되어 있다.

OSI 7 계층과 달리 TCP/IP는 5계층으로 이루어져 있다.

- 응용 계층
    - 사용자에게 서비스를 제공하기 위한 계층
    - SMTP, FTP, HTTP
- 전송 계층
    - 패킷의 전송을 담당하는 계층
    - TCP, UDP
- 네트워크 계층
    - 인터넷 계층이라고 하며 패킷이 전달되는 경로를 담당한다.
    - IP, ICMP, ARP
- 네트워크, 하드웨어 계층
    - 물리적인 네트워크와 연결을 담당한다.
    - Ethernet, FDDI

### TCP 자세히 알아보기

TCP/IP 프로토콜을 이용해서 데이터를 주고 받을 때 주소가 있어야 한다.

**IP**

이때 사용하는 주소가 바로 **IP**이다.

**IP** 주소는 데이터가 전송될 목적지 `HOST`를 알려주는 역할을 한다.

이때 목적지 `HOST`에는 여러 기능을 수행하는 `PROCESS`들이 동시에 동작하고 있을 수 있다.

**PORT**

따라서 데이터를 어느 프로세스가 수신할지도 결정을 해줘야 하는데 이때 사용하는 것이 `PORT` 번호이다.

PORT 번호는 `2byte` 정수로 되어 있으므로 `0~65535`까지 이용할 수 있다.

- well known port : 0 ~ 1023 번까지 자주 사용되는 포트를 부른다.

**SOCKET**

<img width="705" height="403" alt="image" src="https://github.com/user-attachments/assets/3f1607f5-d1dc-4471-8098-446a306f8980" />

소켓 인터페이스를 이용한 통신 구조

TCP/IP 프로토콜을 이용하여 프로그램을 작성할 때 TCP 계층에서 제공하는 인터페이스 함수를 직접 사용하는 프로그래밍은 매우 복잡하다.

복잡성을 해결하기 위해 `SOCKET INTERFACE` 를 사용한다.

`SOCKET INTERFACE`는 응용 계층에서 전송 계층의 기능을 사용할 수 있도록 제공하는 `API`이다.

[[라우터란?](https://www.notion.so/2d05046d9f3c8027a6dfe15dd1b6d78d?pvs=21)](https://www.notion.so/2d05046d9f3c8027a6dfe15dd1b6d78d?pvs=21)

# 02. IP 주소와 포트 번호

TCP/IP 프로토콜을 이용하여 통신하기 위해서는 `IP 주소`가 필요합니다.

또한 인터넷에서 동작하는 각종 서비스를 구분하기 위한 `PORT 번호`가 필요합니다.

## 2.1 IP 주소와 호스트명

`IP 주소`는 인터넷을 이용할 때 사용하는 주소로, 점으로 구분된 32비트 숫자로 표시한다.

하지만 사람은 숫자보다 이름으로 구분하는게 더 편하기 때문에 IP 주소 외에 `Hostname`을 지정한다.

<aside>

**IP** : 218.38.58.195

**Hostname** : [www.hanbit.co.kr](http://www.hanbit.co.kr/)

</aside>

→ www(호스트명), [hanbit.co.kr](http://hanbit.co.kr/)(도메인명)

호스트명과 도메인명을 관리하는 시스템을 **Domain Name System** `DNS`라고 한다.

# 3. 소켓 프로그래밍

## 3.1 소켓 종류

Socket은 크게 2가지로 구분된다.

- **Unix Domain Socket**
    - `같은` 호스트에서 프로세스 사이에 통신할 때 사용하는 소켓
- **Internet Socket**
    - 인터넷을 통해 `다른` 호스트와 통신할 때 사용하는 소켓

## 3.2 소켓 통신 방식

Socket을 사용할 때 하부 프로토콜로 TCP를 사용할지, UDP를 사용할지 지정해야 한다.

따라서 소켓을 사용하면 소켓의 종류와 통신 방식에 따라 4가지 통신 유형이 나타난다.

- AF_UNIX - SOCK_STREAM (같은 호스트에서 TCP 통신)
- AF_UNIX - SOCK_DGRAM (같은 호스트에서 UDP 통신)
- AF_INET - SOCK_STREAM (다른 호스트에서 TCP 통신)
- AF_INET - SOCK_DGRAM (다른 호스트에서 UDP 통신)

# 4. 소켓 인터페이스 함수

Socket도 파일의 하나이다.

따라서 Socket을 이용해 네트워크 프로그래밍을 할 때는 Socket을 생서아고, IP 주소와 연결한 뒤 서버와 클라이언트가 연결되면, 소켓을 통해 읽고 쓰면 된다.

## 4.1 소켓 인터페이스 함수의 종류

| socket() | 소켓 파일 기술자 생성 |
| --- | --- |
| bind() | 소켓 파일 기술자를 지정된 IP 주소/포트 번호와 결합 |
| listen() | 클라이언트 연결 요청 대기 |
| connect() | 클라이언트가 서버에 접속 요청 |
| accept() | 클라이언트의 연결 요청 수락 |
| send() | 데이터 송신 (TCP) |
| recv() | 데이터 수신 (TCP) |
| sendto() | 데이터 송신 (UDP) |
| recvfrom() | 데이터 수신 (UDP) |
| close() | 소켓 파일 기술자 종료 |

위에서 `bind()`, `listen()`, `accept()`는 서버 측에서만 사용한다.

`connect()` 함수는 클라이언트 측에서만 사용한다.

### 소켓 파일 기술자 생성: socket(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

- domain : 소켓 종류 (유닉스 도메인, 인터넷 소켓)
- type : 통신 방식 (TCP, UDP)
- protocol : 소켓에 이용할 프로토콜

```c
int sd;
sd = socket(AF_INET, SOCK_STREAM, 0);
```

- TCP 통신을 지원하는 인터넷 소켓 생성

### 소켓 파일 기술자를 지정된 IP 주소/포트 번호와 결합 : bind(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

- sockfd : socket() 함수가 생성한 소켓 기술자
- addr : 소켓의 이름을 표현하는 구조체
- addrlen : addr의 크기

여기서 sockaddr 구조체를 살펴보면 소켓의 종류, IP 주소, 포트 번호가 존재한다.

```c
int sockfd;
struct sockaddr_in addr;

// 1. 소켓 생성 (IPv4 + TCP)
sockfd = socket(AF_INET, SOCK_STREAM, 0);
if (sockfd < 0) {
    perror("socket");
    return 1;
}

// 2. sockaddr_in 구조체 설정
memset(&addr, 0, sizeof(addr));
addr.sin_family = AF_INET;
addr.sin_port = htons(9000); // 포트 번호 (네트워크 바이트 오더)
addr.sin_addr.s_addr = inet_addr("192.168.100.1");

// 3. bind 호출
if (bind(sockfd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
    perror("bind");
    close(sockfd);
    return 1;
}
```

- Socket을 생성하고 192.168.100.1 IP 주소와 9000 포트 번호로 바인딩 작업

### 클라이언트의 연결 요청 대기 : listen(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

int listen(int sockfd, int backlog);
```

- sockfd : socket 함수가 생성한 소켓 기술자
- backlog : 최대 허용 클라이언트 수

listen() 함수는 socketfd에서 클라이언트 연결을 받을 준비가 끝났음을 알린다. → 서버에서 호출함

접속이 가능한 클라이언트 수는 `backlog`에 지정한다.

listen() 함수는 소켓이 SOCK_STREAM 방식으로 통신할 때만 필요하다.

```c
listen(sd, 10);
```

- 클라이언트의 연결 요청을 받아드릴 준비가 마쳤고 최대 10개의 연결을 받음

### 클라이언트가 서버에 접속 요청 : connect(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

- sockfd : socket() 함수가 생성한 소켓 기술자
- addr : 접속하려는 서버의 IP 정보
- addrlen : addr의 크기

connect() 함수는 클라이언트가 서버에 연결을 요청할 때 사용한다.

이때 SOCK_STREAM (TCP) 방식으로 통신할 때만 필요하다.

연결에 성공하면 0, 연결에 실패하면 -1을 리턴하게 된다.

### 클라이언트의 연결 요청 수락 : accept(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

- sockfd : socket() 함수가 생성한 소켓 기술자
- addr : 접속을 수락한 클라이언트 IP 정보
- addrlen : addr 크기

서버는 accept() 함수를 사용하여 소켓 sockfd를 통해 요청한 클라이언트와의 연결을 수락한다.

서버는 새로운 소켓 기술자를 통해 클라이언트와 데이터를 주고 받을 수 있게 된다.

<aside>

### 🤔 accept()은 TCP 연결이 끝난 이후에 호출되는 걸까?

> TCP 3-way handshake가 커널에서 먼저 완료되고,
> 
> 
> 그다음 완료된 연결을 accept()가 꺼내서 애플리케이션에 전달한다.
> 
1. 클라이언트 connect() → **3-way handshake 진행**
2. handshake 완료 → **커널의 accept backlog에 들어감**
3. 서버 애플리케이션 accept() → **이미 연결된 소켓을 받음**

→ TCP 연결이 완료된 소켓을 인자로 받아서 처리함

만일 서버에서 accept backlog에 있는 소켓을 빠르게 처리하지 못하면 유실이 발생할 수 있다.

이때 Linux 기준으로 `somaxconn` 설정을 통해 accept backlog의 크기를 늘릴 수 있다.

</aside>

### 데이터 송신 : send() 함수

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t send(int sockfd, const void *buf, size_t len, int flags);
```

- sockfd : socket() 함수가 생성한 소켓 기술자
- buf : 전송할 메시지를 저장한 메모리 주소
- len : 메시지 크기
- flags : 데이터를 주고받을 방법을 지정한 플래그

send() 함수는 sockfd를 통해 크기가 len인 메시지 buf를 flags에 지정한 방법으로 전송한다.

send() 함수는 실제로 전송한 데이터의 바이트 수를 리턴하게 된다.

리턴값이 지정한 크기보다 작다면 모든 데이터를 전송하지 못했다는 의미이다.

만일 리턴값이 -1이라면 데이터 전송 자체에 실패했다는 의미가 된다.

### 데이터 수신 : recv(2)

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int sockfd, const void *buf, size_t len, int flags);
```

- sockfd : socket() 함수가 생성한 소켓 기술자
- buf : 전송받은 메시지를 저장할 메모리 주소
- len : buf 크기
- flags : 데이터를 주고받을 방법을 지정한 플래그

recv() 함수는 sockfd를 통해 전송받은 메시지를 크기가 len인 버퍼 buf에 저장한다.

마지막 인자인 flags는 send() 함수에서 사용하는 플래그와 동일하다.

recv() 함수는 실제 수신한 데이터의 바이트 수를 리턴하게 된다.

## 4.2 소켓 인터페이스 함수의 호출 순서

<img width="482" height="402" alt="image" src="https://github.com/user-attachments/assets/6281462b-ade8-4688-8555-0d200a26c73e" />

소켓 함수의 호출 순서

- [Server] socket() 함수로 먼저 소켓을 생성한 후 bind() 함수를 사용해서 특정 포트와 연결합니다.
- [Server] Client에서 오는 요청을 받을 준비가 끝났다는 listen() 함수를 통해 OS에 알리고 요청 대기
- [Server] Client에서 요청이 오면 accept() 함수로 요청을 받고 send()와 recv() 함수를 통해 데이터를 주고 받습니다.
- [Client] socket() 함수로 소켓을 생성하고 connect() 함수로 서버와 연결을 요청합니다.
- [Client] 서버에서 요청을 받으면 send(), recv() 함수로 데이터를 주고 받습니다.
- [Server, Client] 서버와 클라이언트 모두 close() 함수로 통신을 종료하게 됩니다.

## 5.1 C언어로 TCP 통신 해보기

인터넷 소켓은 서로 다른 시스템 사이에 통신하기 때문에 TCP/IP 프로토콜을 직접 이용합니다.

따라서 소켓 주소 구현체 항목에 IP 주소와 포트 번호를 지정해야 합니다.

간단한 예제 코드를 통해 동작 방식을 확인해봅시다.

클라이언트와 서버가 연결 이후 서버에서 클라이언트로 메시지를 보냅니다.

해당 메시지는 클라이언트의 주소를 알려주는 데이터입니다.

**Internet Socket (Server)**

```c
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

#define PORTNUM 9000

int main() {
    char buf[256];
    struct sockaddr_in sin, cli;
    int sd, ns, clientlen = sizeof(cli);

    if ((sd = socket(AF_INET, SOCK_STREAM, 0)) == -1) {
        perror("socket");
        exit(1);
    }

    memset((char *)&sin, '\0', sizeof(sin));
    sin.sin_family = AF_INET;
    sin.sin_port = htons(PORTNUM);
    sin.sin_addr.s_addr = inet_addr("192.168.147.129");

    if (bind(sd, (struct sockaddr *)&sin, sizeof(sin))) {
        perror("bind");
        exit(1);
    }

    if (listen(sd, 5)) {
        perror("listen");
        exit(1);
    }

    if ((ns = accept(sd, (struct sockaddr *)&cli, &clientlen)) == -1) {
        perror("accept");
        exit(1);
    }

    sprintf(buf, "Your IP address is %s", inet_ntoa(cli.sin_addr));
    if (send(ns, buf, strlen(buf) + 1, 0) == -1) {
        perror("send");
        exit(1);
    }
    close(ns);
    close(sd);
}

```

**Internet Socket(Client)**

```c
#include <sys/un.h>
#include <sys/socket.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <stdlib.h>
#include <stdio.h>
#include <string.h>

#define PORTNUM 9000

int main() {
    int sd;
    char buf[256];
    struct sockaddr_in sin;

    if ((sd = socket(AF_INET, SOCK_STREAM, 0)) == -1) {
        perror("socket");
        exit(1);
    }

    memset((char *)&sin, '\0', sizeof(sin));
    sin.sin_family = AF_INET;
    sin.sin_port = htons(PORTNUM);
    sin.sin_addr.s_addr = inet_addr("192.168.147.129");

    if (connect(sd, (struct sockaddr *)&sin, sizeof(sin))) {
        perror("connect");
        exit(1);
    }

    if (recv(sd, buf, sizeof(buf), 0) == -1) {
        perror("recv");
        exit(1);
    }
    close(sd);
    printf("From Server : %s\n", buf);
}

```

**실행**

<img width="1554" height="90" alt="image" src="https://github.com/user-attachments/assets/bac3ec6b-a889-4851-abb4-ec7a5fbfad54" />

```c
From Server : Your IP address is 192.168.147.128
```

### wireshark

<img width="1638" height="964" alt="image" src="https://github.com/user-attachments/assets/1b0d134e-0869-46ee-a96e-2c7784fbc80c" />

→ 3-way handshaking을 통한 연결과 4-way handshake로 연결 해제를 확인할 수 있다!

위 과정에서 TCP 구조에 대해 깊이 있는 학습이 필요하다고 생각이 들었다.