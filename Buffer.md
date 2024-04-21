### ReadCursor와 WriteCursor
- Buffer에 데이터를 쓰면 Write커서를 움직이고, 쓴 데이터를 읽어 사용하면 ReadCursor를 움직인다.
- ReadCursor를 움직일 때, WriteCursor와 ReadCursor가 같은 위치에 있다면 모두 위치를 초기화 시킨다.

-> 코드 링크 걸어주시고

예시 코드가 같이 있으면 좋을 거 같아요