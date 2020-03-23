***
# **1부.HTTP : 웹의 기초**
---
<br>

## 5장.웹 서버
---
<br>

### 5.1 다채로운 웹 서버
- 웹서버는 HTTP 요청을 처리하고 응답을 제공한다. 
  '웹 서버'라는 용어는 웹 서버 소프트웨어와 웹페이지 제공에 특화된 장비 양쪽 모두를 가르킨다.
- 웹 서버는 기능, 형태, 크기가 다양하다.
- 모든 웹 서버는 리소스에 대한 HTTP 요청을 받아서 콘텐츠를 클라이언트에 돌려준다.

<br>
<br>

![](https://mdn.mozillademos.org/files/8659/web-server.svg)

  <Strong>1) 웹 서버 구현
  - 웹 서버는 자신이 제공하는 리소스를 관리하고 웹 서버를 설정, 통제, 확장하기 위한 관리 기능을 제공
  - 웹 서버는 HTTP 프로토콜을 구현하고, 웹 리소스를 관리하고, 웹 서버 관리 기능을 제공
  - 웹 서버는 TCP 커넥션 관리의 책임을 운영체제와 나눠 갖는다.

    <Strong> 운영체제

    - 운영체제는 TCP/IP 네트워크 지원, 파일 시스템, 연산 활동 제어를 위한 프로세스 관리를 제공

  <Strong>2) 다목적 소프트웨어 웹 서버
  - 네트워크에 연결된 표준 컴퓨터 시스템에서 동작
  - 거의 모든 컴퓨터와 운영체제에서 동작

    <Strong> 점유율

    - 마이크로소프트 37% , 아파치 35% , nginx 14% 정도를 점유하고 있다.

  <Strong>3) 임베디드 웹 서버
  - 일반 소비자용 제품에 내장될 목적으로 만들어진 작은 웹 서버 (프린터, 가전제품)

### 5.2 간단한 펄 웹 서버
- 완전한 기능을 갖춘 HTTP 서버를 만들고자 한다면 50,000줄이 넘는 코드로 되어있고, 부가적인 처리 모듈들을 더 하면 훨씬 커짐
- HTTP/1.1의 기능들을 지원하려면, 풍부한 리소스 지원, 가상 호스팅, 접근 제어, 로깅, 설정, 모니터링, 그 외 성능을 위한 기능 필요
- But. 최소한으로 기능하는 HTTP 서버라면 30줄 이하의 펄 코드로도 만들 수 있다.

```
#!/usr/bin/perl

use Socket;
use Carp;
use FileHandle;

/* 1. 기본 포트 설정 8080 */
$port = (@ARGV ? $ ARGV[0] : 8080);

/* 2. 로컬 TCP 소켓을 생성하고 커넥션을 기다리도록 listen 설정 */
$porto = getprotobyname('tcp');
socket(S, PRF_INET, SOCK_STREAM, $proto) || die;
setsockopt(S, SOL_SOCKET, SO_REUSEADDR, pack("l", 1)) || die;
bind(S, sockaddr_in($port, INADDR_ANY)) || die;
listen(S, SOMAXCONN) || die;

/* 3. 시작메세지 출력 */
printf("Type - O - Server Accepting on Port", $port);

while(1){
    /* 4. 커넥션을 기다린다. */
    $cport_caddr = accept(C,S);
    ($cport, $caddr) = sockaddr_in($cport_caddr);
    C->autoflush(1);


    /* 5. 누구로부터의 커넥션인지 출력 */
    $cname = gethostbyaddr($caddr, AF_INET);
    printf("Request From", $cname);

    /* 6. 빈 줄이 나올때까지 요청 메세지를 읽어서 출력 (요청메세지의 마지막은 빈 줄로 끝나기 때문.)*/
    while($line = <C>){
        print $line;
        if($line =~ /^\r/) {last;}
    }


    /* 7. 응답 메세지를 위한 프롬프트를 만들고 응답줄을 입력받는다.
          "." 하나만으로 되어있는 줄이 입력되기 전까지 입력된 줄을 클라이언트에게 보낸다. */
    printf("Type Response Followed by '.'>>>\n");

    while($line = <STDIN>){
        $line =~ s/\r//;
        $line =~ s/\n//;
        if($line =~ /^\./) {last;}
        print C $line . "\r\n";
    }
    close(C);
};
```
  