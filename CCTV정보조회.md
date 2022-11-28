
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /cctv?mapLevel={지도 레벨}&xOne={남서쪽위도}&xTwo={북동쪽위도}&yOne={남서쪽경도}&yTwo={북동쪽경도} | 실시간 영상 페이지 - cctv 위치 별 실시간 영상 조회|

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디
#### 11~14 level일 때는 제공 X
```json
{
    "status": 200,
    "success": true,
    "data": null
}
```
#### cctv 위치 별 실시간 영상 제공
```json
{
    "status": 200,
    "success": true,
    "data": [
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010013&cctvName=철산대교&kind=Seoul&cctvip=null&cctvch=51&id=13&cctvpasswd=null&cctvport=null",
            "cctvName": "철산대교",
            "XCoord": 37.47533,
            "YCoord": 126.87825
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010039&cctvName=국립국악원&kind=Seoul&cctvip=null&cctvch=51&id=39&cctvpasswd=null&cctvport=null",
            "cctvName": "국립국악원",
            "XCoord": 37.47864,
            "YCoord": 127.00829
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010049&cctvName=박미고개&kind=Seoul&cctvip=null&cctvch=51&id=49&cctvpasswd=null&cctvport=null",
            "cctvName": "박미고개",
            "XCoord": 37.44716,
            "YCoord": 126.90376
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010050&cctvName=시흥IC&kind=Seoul&cctvip=null&cctvch=51&id=50&cctvpasswd=null&cctvport=null",
            "cctvName": "시흥IC",
            "XCoord": 37.47858,
            "YCoord": 126.898
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010053&cctvName=신림사거리&kind=Seoul&cctvip=null&cctvch=51&id=55&cctvpasswd=null&cctvport=null",
            "cctvName": "신림사거리",
            "XCoord": 37.48443,
            "YCoord": 126.92951
        },
        ...
}
```

