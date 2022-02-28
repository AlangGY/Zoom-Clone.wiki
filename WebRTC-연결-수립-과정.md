### WebRTC(Web Reaal-Time Communication)

웹 애플리케이션과 사이트가 중간자 없이, 브라우저 간에 오디오나 영상 미디어를 스트림하고, 임의의 데이터도 교환할 수 있도록 하는 기술.

브라우저 둘이 WebRTC 연결이 필요하다고 할때, 최초 연결 수립시 서로의 위치를 확인하기 위해 server가 중간자 역할을 수행해야한다.

[Instruction of WebRTC protocol](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols)

### **WebRTC 연결 수립 과정**
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/abf9202a-adeb-4f91-9317-e2790c6882f8/Untitled.png)
(연결 수립 클라이언트 A, B로 가정)

1. Both : RTCPeerConnection 객체를 생성.
2. Both : RTCPeerConnection.addTrack 메서드를 이용하여 공유할 트랙을 담아둔다.
3. A Client : RTCPeerConnection.createOffer() 를 이용하여 offer 생성 ( 초대장으로 비유 ) ( 비동기 )
4. A Client : 해당 offer를 RTCPeerConnection.setLocalDescription(offer)을 통해 할당.
5. A Client : offer 를 B Client 로 전달
6. B Client : 전달받은 offer를 RTCPeerConnection.setRemoteDescription(offer) 로 할당.
7. B Client : RTCPeerConnection.createAnswer() 를 통해 answer 생성
8. B Client : 해당 answer를 RTCPeerConnection.setLocalDescription(answer)
9. B Client : 해당 answer를 A Client에 전달.
10. A Client : 받은 answer를 setRemoteDescription(answer)
11. Both : icecandidate 이벤트가 발생.
12. Both : 생성된 ice의 candidate 프로퍼티를 상대에게 전달.
13. Both : 받은 Client는 RTCPeerConnection.addICECandidate(candidate) 를 통해 ice 추가.

연결 수립이 완료되면, 자동적으로 추가한 track이 전송되고, 각 클라이언트는 track 이벤트를 통해 해당 데이터를 전달 받는다.

---

** 연결 중에 전달 할 Track이 변경 되었을 경우는??
peerConnection.getSenders() 를 통해 생성된 Sender 객체를 반환. ( 이 Sender는 연결이 수립되기전 addTrack 할때 생성된다. 즉, 내부에는 통신중인 track 정보가 담겨있다 ) . 해당 Sender의 메소드 Sender.replaceTrack(newTrack) 을 통해 기존에 담긴 track을 교체 가능.

** 연결 중에 새롭게 전송 할 Track이 생겼을때는??
이때는 다시 연결 수립 요청을 보내야한다. 기본적으로, 재연결 수립이 필요하게 될경우, negotiationneeded 이벤트가 발생된다. 이때, offer를 다시 생성하여 기존의 연결 수립과정과 동이하게 연결을 수립한다.

** 두 클라이언트가 동일 local 네트워크 상에 존재하지 않다면, STUN server가 필요하다. 이를 통해 각 클라이언트의 public IP 주소를 확인 시켜줄 수 있고, 이를 통해 서로의 주소 교환이 가능해진다.
