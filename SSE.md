# 적용한 이유

기존 출석 앱에서는 polling 방식을 통해 출석 체크 시작 여부를 파악했습니다. 하지만 이러한 방식을 사용하면 과도한 DB 조회가 발생하여 로딩 시간이 굉장히 느려진다는 단점이 있었습니다. 따라서 SSE를 활용하여 이러한 문제를 해결하였습니다.

SSE의 작동 방식은 다음과 같습니다.

```
1. 클라이언트가 서버에 요청
2. 클라이언트와 서버가 연결되면 통신이 열린 상태로 유지
3. 서버에서 데이터가 업데이트 되면 클라이언트에게 응답이나 이벤트를 전송
```

따라서 출석 시작 여부가 서버에서 변경되었을시 바로 클라이언트 state에도 반영될 수 있도록 설정하였습니다.

# 예시 코드

### Backend

```jsx
//path 설정
router.get('/events/:id', authenticateToken, userController.checkAttendance);

exports.checkAttendance = async (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');
  res.flushHeaders();

// 유저가 존재하지 않을 경우 에러 메세지를 반환합니다.
  res.write(`event: error\ndata: ${JSON.stringify({ message: "출석 정보가 없습니다." })}\n\n`);

// 유저 정보가 존재할 경우 attendance의 변화를 지속적으로 확인합니다.
  res.write(`data: ${JSON.stringify({ message: "출석 정보가 확인되었습니다.", attendances: updatedAttendances, absent })}\n\n`);

  const intervalId = setInterval(sendAttendanceUpdate, 10000);

  req.on('close', () => {
      clearInterval(intervalId);
  });
});

```

### Frontend

```jsx
client.sse = function (endpoint) {
  .....
  .....
  return new EventSource(url);
};
```

```jsx
const AttendList = ({ userId }) => {

  .....
  .....
  useEffect(() => {
    if (userId) {
    // sse를 사용하여 event의 변화를 감지합니다.
      const eventSource = client.sse(`/user/events/${userId}`);
		// 만약 이벤트가 전달되었다면 state를 변화시킵니다.
		// 현재 변화시키고 있는 state는 AttendanceRecords입니다.
      eventSource.onmessage = function(event) {
        const data = JSON.parse(event.data);
        if (data && data.attendances) {
          setAttendanceRecords(data.attendances);
        } 
        .....
      };

      eventSource.onerror = function(event) {
        console.error("eventSource 실패:", event);
        eventSource.close();
      };
			
		// 페이지를 나갈 시 sse 연결을 해지합니다.
      return () => {
        eventSource.close();
      };
    }
  }, [userId]);

  .....
  .....
  
```
