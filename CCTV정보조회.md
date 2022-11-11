
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /cctv | 실시간 영상 페이지 - cctv 위치 별 실시간 영상 조회|

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디
#### cctv 위치 별 실시간 영상 제공
```json
{
    "status": 200,
    "success": true,
    "data": [
        {
            "cctvName": "가덕영업소",
            "xCoord": 128.8173442,
            "yCoord": 35.0256198,
            "url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010023&cctvname=%25EC%2582%25BC%25EA%25B0%2581%25EC%25A7%2580&kind=Seoul&cctvip=null&cctvch=51&id=23&cctvpasswd=null&cctvport=null"
        },
        {
            "cctvName": "거가1교",
            "xCoord": 128.7319259,
            "yCoord": 35.0177349,
            "url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010023&cctvname=%25EC%2582%25BC%25EA%25B0%2581%25EC%25A7%2580&kind=Seoul&cctvip=null&cctvch=51&id=23&cctvpasswd=null&cctvport=null"
        },
        ...
    ]
}
```

