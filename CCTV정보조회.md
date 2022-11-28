
| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET   | /cctv?xOne={남서쪽위도}&xTwo={북동쪽위도}&yOne={남서쪽경도}&yTwo={북동쪽경도} | 실시간 영상 페이지 - cctv 위치 별 실시간 영상 조회|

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
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010084&cctvName=대공원후문&kind=Seoul&cctvip=null&cctvch=51&id=107&cctvpasswd=null&cctvport=null",
            "cctvName": "대공원후문",
            "XCoord": 37.55354,
            "YCoord": 127.08884
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010085&cctvName=천호대교남단&kind=Seoul&cctvip=null&cctvch=51&id=108&cctvpasswd=null&cctvport=null",
            "cctvName": "천호대교남단",
            "XCoord": 37.54111,
            "YCoord": 127.11892
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010108&cctvName=화양고가&kind=Seoul&cctvip=null&cctvch=51&id=131&cctvpasswd=null&cctvport=null",
            "cctvName": "화양고가",
            "XCoord": 37.54868,
            "YCoord": 127.06748
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010118&cctvName=한양대&kind=Seoul&cctvip=null&cctvch=52&id=141&cctvpasswd=null&cctvport=null",
            "cctvName": "한양대",
            "XCoord": 37.55699,
            "YCoord": 127.04326
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010119&cctvName=응봉고개&kind=Seoul&cctvip=null&cctvch=52&id=142&cctvpasswd=null&cctvport=null",
            "cctvName": "응봉고개",
            "XCoord": 37.55323,
            "YCoord": 127.03439
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010120&cctvName=용비IC&kind=Seoul&cctvip=null&cctvch=52&id=143&cctvpasswd=null&cctvport=null",
            "cctvName": "용비IC",
            "XCoord": 37.54256,
            "YCoord": 127.02938
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010121&cctvName=청담대교북단&kind=Seoul&cctvip=null&cctvch=52&id=144&cctvpasswd=null&cctvport=null",
            "cctvName": "청담대교북단",
            "XCoord": 37.53133,
            "YCoord": 127.06685
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010124&cctvName=동호대교남단&kind=Seoul&cctvip=null&cctvch=52&id=147&cctvpasswd=null&cctvport=null",
            "cctvName": "동호대교남단",
            "XCoord": 37.5315,
            "YCoord": 127.02372
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010125&cctvName=성수대교남단&kind=Seoul&cctvip=null&cctvch=52&id=148&cctvpasswd=null&cctvport=null",
            "cctvName": "성수대교남단",
            "XCoord": 37.53055,
            "YCoord": 127.03447
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010126&cctvName=도산공원&kind=Seoul&cctvip=null&cctvch=52&id=149&cctvpasswd=null&cctvport=null",
            "cctvName": "도산공원",
            "XCoord": 37.52178,
            "YCoord": 127.03397
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010128&cctvName=영동대교남단&kind=Seoul&cctvip=null&cctvch=52&id=151&cctvpasswd=null&cctvport=null",
            "cctvName": "영동대교남단",
            "XCoord": 37.52605,
            "YCoord": 127.05435
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010129&cctvName=청담교&kind=Seoul&cctvip=null&cctvch=52&id=152&cctvpasswd=null&cctvport=null",
            "cctvName": "청담교",
            "XCoord": 37.5182,
            "YCoord": 127.06543
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010130&cctvName=잠실대교북단&kind=Seoul&cctvip=null&cctvch=52&id=153&cctvpasswd=null&cctvport=null",
            "cctvName": "잠실대교북단",
            "XCoord": 37.52834,
            "YCoord": 127.08826
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010131&cctvName=테크노마트&kind=Seoul&cctvip=null&cctvch=52&id=154&cctvpasswd=null&cctvport=null",
            "cctvName": "테크노마트",
            "XCoord": 37.53527,
            "YCoord": 127.09592
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010142&cctvName=종합운동장&kind=Seoul&cctvip=null&cctvch=52&id=165&cctvpasswd=null&cctvport=null",
            "cctvName": "종합운동장",
            "XCoord": 37.51202,
            "YCoord": 127.07795
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010143&cctvName=잠실역&kind=Seoul&cctvip=null&cctvch=52&id=166&cctvpasswd=null&cctvport=null",
            "cctvName": "잠실역",
            "XCoord": 37.51424,
            "YCoord": 127.0988
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010144&cctvName=올림픽공원&kind=Seoul&cctvip=null&cctvch=52&id=167&cctvpasswd=null&cctvport=null",
            "cctvName": "올림픽공원",
            "XCoord": 37.5171,
            "YCoord": 127.11248
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010145&cctvName=둔촌사거리&kind=Seoul&cctvip=null&cctvch=52&id=168&cctvpasswd=null&cctvport=null",
            "cctvName": "둔촌사거리",
            "XCoord": 37.52096,
            "YCoord": 127.13402
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010147&cctvName=삼릉공원&kind=Seoul&cctvip=null&cctvch=52&id=170&cctvpasswd=null&cctvport=null",
            "cctvName": "삼릉공원",
            "XCoord": 37.50984,
            "YCoord": 127.04185
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010148&cctvName=봉은사삼거리&kind=Seoul&cctvip=null&cctvch=52&id=171&cctvpasswd=null&cctvport=null",
            "cctvName": "봉은사삼거리",
            "XCoord": 37.51372,
            "YCoord": 127.05633
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010149&cctvName=코엑스&kind=Seoul&cctvip=null&cctvch=52&id=172&cctvpasswd=null&cctvport=null",
            "cctvName": "코엑스",
            "XCoord": 37.5141,
            "YCoord": 127.06079
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010150&cctvName=삼성역&kind=Seoul&cctvip=null&cctvch=52&id=173&cctvpasswd=null&cctvport=null",
            "cctvName": "삼성역",
            "XCoord": 37.5088,
            "YCoord": 127.06362
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010163&cctvName=청담사거리&kind=Seoul&cctvip=null&cctvch=52&id=186&cctvpasswd=null&cctvport=null",
            "cctvName": "청담사거리",
            "XCoord": 37.52448,
            "YCoord": 127.04751
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010166&cctvName=서울세관사거리&kind=Seoul&cctvip=null&cctvch=52&id=189&cctvpasswd=null&cctvport=null",
            "cctvName": "서울세관사거리",
            "XCoord": 37.51507,
            "YCoord": 127.03501
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010190&cctvName=어린이대공원역&kind=Seoul&cctvip=null&cctvch=51&id=246&cctvpasswd=null&cctvport=null",
            "cctvName": "어린이대공원역",
            "XCoord": 37.54717,
            "YCoord": 127.07383
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010191&cctvName=천호사거리&kind=Seoul&cctvip=null&cctvch=51&id=247&cctvpasswd=null&cctvport=null",
            "cctvName": "천호사거리",
            "XCoord": 37.53849,
            "YCoord": 127.12317
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010192&cctvName=길동사거리&kind=Seoul&cctvip=null&cctvch=51&id=248&cctvpasswd=null&cctvport=null",
            "cctvName": "길동사거리",
            "XCoord": 37.5338,
            "YCoord": 127.13829
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010211&cctvName=성수대교&kind=Seoul&cctvip=null&cctvch=52&id=267&cctvpasswd=null&cctvport=null",
            "cctvName": "성수대교",
            "XCoord": 37.53263,
            "YCoord": 127.03455
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010214&cctvName=올림픽대교남단&kind=Seoul&cctvip=null&cctvch=52&id=270&cctvpasswd=null&cctvport=null",
            "cctvName": "올림픽대교남단",
            "XCoord": 37.52829,
            "YCoord": 127.11897
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010225&cctvName=을지병원R&kind=Seoul&cctvip=null&cctvch=53&id=287&cctvpasswd=null&cctvport=null",
            "cctvName": "을지병원R",
            "XCoord": 37.51993,
            "YCoord": 127.02792
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010251&cctvName=선사사거리&kind=Seoul&cctvip=null&cctvch=52&id=502&cctvpasswd=null&cctvport=null",
            "cctvName": "선사사거리",
            "XCoord": 37.55494,
            "YCoord": 127.12947
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010252&cctvName=굽은다리역&kind=Seoul&cctvip=null&cctvch=52&id=503&cctvpasswd=null&cctvport=null",
            "cctvName": "굽은다리역",
            "XCoord": 37.54653,
            "YCoord": 127.1435
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010253&cctvName=생태공원&kind=Seoul&cctvip=null&cctvch=52&id=504&cctvpasswd=null&cctvport=null",
            "cctvName": "생태공원",
            "XCoord": 37.5386,
            "YCoord": 127.15271
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010260&cctvName=경기고&kind=Seoul&cctvip=null&cctvch=52&id=511&cctvpasswd=null&cctvport=null",
            "cctvName": "경기고",
            "XCoord": 37.52034,
            "YCoord": 127.0573
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010272&cctvName=광장사거리&kind=Seoul&cctvip=null&cctvch=52&id=523&cctvpasswd=null&cctvport=null",
            "cctvName": "광장사거리",
            "XCoord": 37.54531,
            "YCoord": 127.10477
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010285&cctvName=구의사거리&kind=Seoul&cctvip=null&cctvch=53&id=536&cctvpasswd=null&cctvport=null",
            "cctvName": "구의사거리",
            "XCoord": 37.54525,
            "YCoord": 127.08527
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010286&cctvName=영동대교북단&kind=Seoul&cctvip=null&cctvch=53&id=537&cctvpasswd=null&cctvport=null",
            "cctvName": "영동대교북단",
            "XCoord": 37.53383,
            "YCoord": 127.05949
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010287&cctvName=성동교남단&kind=Seoul&cctvip=null&cctvch=53&id=538&cctvpasswd=null&cctvport=null",
            "cctvName": "성동교남단",
            "XCoord": 37.55177,
            "YCoord": 127.04384
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010290&cctvName=압구정R&kind=Seoul&cctvip=null&cctvch=53&id=541&cctvpasswd=null&cctvport=null",
            "cctvName": "압구정R",
            "XCoord": 37.52724,
            "YCoord": 127.02778
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010300&cctvName=청담공원&kind=Seoul&cctvip=null&cctvch=53&id=560&cctvpasswd=null&cctvport=null",
            "cctvName": "청담공원",
            "XCoord": 37.51867,
            "YCoord": 127.05061
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010302&cctvName=워커힐&kind=Seoul&cctvip=null&cctvch=53&id=562&cctvpasswd=null&cctvport=null",
            "cctvName": "워커힐",
            "XCoord": 37.55151,
            "YCoord": 127.10929
        },
        {
            "cctv_Url": "http://www.utic.go.kr/view/map/cctvStream.jsp?cctvid=L010305&cctvName=봉은교서단&kind=Seoul&cctvip=null&cctvch=53&id=565&cctvpasswd=null&cctvport=null",
            "cctvName": "봉은교서단",
            "XCoord": 37.51611,
            "YCoord": 127.06625
        }
    ]
}
```

