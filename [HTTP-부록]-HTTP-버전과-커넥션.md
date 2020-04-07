***
# **HTTP 부록 : HTTP 버전과 커넥션 **
---
<br>

### HTTP / 0.9 & HTTP / 1.0 문제점

- 각 요청에 대해 새 커넥션을 열고 응답이 전송 된 직후 닫아야했다. 
- 새 연결이 설정 될 때마다 TCP 3-way Handshake가 발생한다. 
- 더 나은 성능을 위해서는 클라이언트와 서버 간의 왕복 시간을 줄이는 것이 중요했다. 
- HTTP / 1.1은 지속적인 연결을 통해 이를 해결했다.

![](https://miro.medium.com/max/1200/1*mxYdkCxS5MPFBDaHeFS8JQ.png)

  <Strong> TCP 3-way Handshake란?
  - TCP 장치들 사이에서 논리적인 접속을 성립하기 위하여 3-way Handshake를 사용하는데 3-way Handshake는
    TCP/IP 프로토콜을 이용해서 통신을 하는 응용프로그램이 데이터를 전송하기 전에 먼저 정확한 전송을 보장하기 위해
    상대방과 사전에 세션을 수립하는 과정을 의미한다.
    - 1. Client to Server: TCP SYN (Synchronize Sequence Numbers)
    - 2. Server to Client: TCP SYN + ACK(Acknowledgment)
    - 3. Client to Server: TCP ACK

  <Strong> TCP 3-way Handshake 역할
  - 양쪽 모두 데이터를 전송할 준비가 되었음을 보장하며, 실제로 데이터 전달이 시작하기전 한쪽이 다른쪽의 준비가 되었다는
    것을 알 수 있도록 한다.
  - 양쪽 모두 상대편에 대한 초기 순차 일련번호를 얻을 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/225A964D52F1BB6917)

  <Strong> TCP 3-way Handshake 과정
  -Step1: 클라이언트는 서버에 접속을 요청하는 SYN 패킷을 보낸다. 이때 클라이언트는 SYN을 보내고 SYN/ACK 응답을
   기다리는 SYN_SENT 상태에 돌입한다.
  -Step2: 서버는 SYN 요청을 받고 클라이언트에게 요청을 수락한다는 ACK와 SYN Flag가 설정된 패킷을 발송하고
   클라이언트가 다시 ACK로 응답하기를 기다린다. 이떄 서버는 SYN_RECEIVED 상태가 된다.
  -Step3: 클라이언트는 서버에게 ACK를 보낸 이후로 연결이 이루어지며 데이터가 오간다. 이때 서버 상태가 ESTABLISHED다.
 

  <Strong> TCP 4-way Handshake란?
  - TCP 3-way Handshake이 TCP의 연결 초기화를 위해 사용했다면 (연결을 시작하려) TCP 4-way Handshake은
    세션을 종료하기 위해 수행되는 절차이다.

![](https://t1.daumcdn.net/cfile/tistory/2152353F52F1C02835)

 <Strong> TCP 4-way Handshake 과정
  - Step1: 클라이언트가 연결을 종료하겠다는 신호 FIN플래그를 전송한다.
  - Step2: 서버는 확인 메시지를 보내고 자신의 통신이 끝날때까지 기다리는데 이 상태가 TIME_WAIT 상태이다.
  - Step3: 서버가 통신이 끝났으면 연결이 종료되었다고 클라이언트에게 FIN플래그를 전송한다. 
    - FIN을 전송하기 전 패킷이 라우팅 지연이나 패킷 유실로 인한 재전송 등으로 인해 FIN 패킷보다 늦게 도착하는 상황이 
      발생한다면 클라이언트는 세션을 종료시킨 후 뒤늦게 도착한 패킷이 있다면 이 패킷을 Drop하고 데이터는 유실될텐데 이러한
      현상을 대비한 과정이 TIME_WAIT 이다.
  - Step4: 클라이언트는 확인했다는 메시지를 보낸다.




참조:
blog.naver.com, webstylez.egloos.com, blazebyte.blogspot.kr, mindnet.tistory.com/entry
 

