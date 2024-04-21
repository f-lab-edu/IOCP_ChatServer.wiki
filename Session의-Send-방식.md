![제목 없는 다이어그램 drawio](https://github.com/f-lab-edu/IOCP_ChatServer/assets/82389915/95247d2b-58cb-4801-accd-3a56694273a1)

- WSASend는 동시에 실행되선 안된다. 
-> 왜 그런지를 적어주세요. 동시에 일으켜도 동작은 하는데, 어떤 리스크나, 어떤 단점을 상쇄하고, 어떤 요소를 가져가기 위함인지 적어주세요.

### 패킷 모아 보내기
1. Send가 실행 중일 땐 Queue에 Packet을 적재한다.
2. Send가 실행하고 있지 않으면 Queue에 있는 Packet을 모두 모아 보낸다.

-> 패킷을 모아보내는 이유도 같이 있으면 좋을 거 같아요.
모아 보내는 것 말고 다른 방식의 예시
-> 매번 WSASend하는 방법이 있을 거고, 특정 전송 스레드에 모아놓고 보내기
-> 현재는 WSASend가 끝난 시점에 킵해둔 패킷이 있다면 보내기인건데, 나머지 방법과 비교

### Queue 임계영역 문제
- 패킷을 모아 보낼 때, Queue가 공유자원이 되어 임계영역 문제가 발생한다.
  => push, pop (동시 실행 가능성 O)
- concurrentQueue를 사용함.

### concurrentQueue 사용이유?
- mutex를 사용해 queue의 동기화를 진행한다면, RegisterSend에서 Queue의 모든 자원을 빼낼 때 까지 push하려는 스레드는 대기해야한다.
- 하지만 concurrentQueue를 사용할 경우, 모두 빼낼 때 까지 기다리는 것이 pop과 pop사이 Queue를 접근하고 있지않을 때 push 할 수 있다. 