## 문제

```cpp
void Session::SendByCopy(Buffer* packetBuffer)
{
	
	char* buffer = packetBuffer->ReadPos();

	PacketHeader header;
	memcpy(&header, buffer, sizeof(PacketHeader));

	Packet* p = new Packet(ePacketType::WRITE_PACKET, GetSendBuffer());
	p->startPacket(header.packetId);
	p->push(buffer + sizeof(PacketHeader), header.size - sizeof(PacketHeader));
	p->endPacket(header.packetId);

	bool Flush = false;

	_sendRegisteredPacket.push(p);
```

- SendBuffer를 Session에서 관리하고, 커서를 통해 관리해서 Broadcast시 복사가 발생한다.

**WHY?**

⇒ Send를 성공하면 커서를 옮겨 다시 그 값을 읽지 못함. → 보내고자하는 Session의 SendBuffer에 값을 복사해 모두 보낼 수 있도록하기

**SO**

⇒Broadcast해야하는 인원이 많아지면 복사또한 비례해 늘어난다.

## 해결 과정

1. 커서를 모두 broadcast 한 후 넘길 수 없을까?
    
    → SendComplete때 커서를 움직이는 것이아닌 Pakcet의 소멸자에서 Buffer의 커서를 옮기자. -> 패킷이 모두 소멸되었을 때

    → Send를 하는 Pakcet을 컨테이너에 담아둬 reference Count를 1 올려준다. → 소멸 X 유지
    
    → Send 완료 시 컨테이너 clear
    
    → 모두 broadcast 하면 referenceCount가 0이 되어 소멸자 call
    
2. Broadcast하는데 한 Session의 sendBuffer로 세팅된 packeet을 여러명에게 보내는게 일관성이 안맞는 거 같다.
    
    → packet 당 하나의 sendBuffer를 가지도록 변경

    → WriteBuffer는 Cursor를 사용하지않고 사용 후 그냥 Clear

## 결과
1. Packet을 shared_ptr로 관리
```cpp
shared_ptr<Packet> p =make_shared<Packet>(ePacketType::WRITE_PACKET);
p->startPacket(Protocol::C2S_CHAT_REQ);
p->push(chat);
p->endPacket(Protocol::C2S_CHAT_REQ);
```
2. SendBuffer를 Session이 아닌 Packet에서 관리
```cpp
Packet::Packet(unsigned char type)
{
	if (type != ePacketType::WRITE_PACKET)
		return;

	packetType = type;
	_writeBuffer = GBufferManager->AssignBuffer();
}
```