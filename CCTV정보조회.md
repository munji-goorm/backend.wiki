
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /cctv?xOne={xOne}&xTwo={xTwo}&yOne={yOne}&yTwo={yTwo} | 실시간 영상 페이지 - cctv 위치 별 실시간 영상 조회|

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
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010001&cctvName=상암사거리&kind=Seoul&cctvip=null&cctvch=51&id=1&cctvpasswd=null&cctvport=null",
            "cctvName": "상암사거리",
            "XCoord": "126.899",
            "YCoord": "37.5731"
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010002&cctvName=상암교&kind=Seoul&cctvip=null&cctvch=51&id=2&cctvpasswd=null&cctvport=null",
            "cctvName": "상암교",
            "XCoord": "126.899",
            "YCoord": "37.5665"
        }
    ]
}
```

