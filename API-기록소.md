###### [편집기록]
|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
|2020-04-1|swagger 추가 |1.0|lynn|
|2020-04-3| api 버전 등록 |1.1|dingo|

[스웨거](http://ec2-15-165-109-219.ap-northeast-2.compute.amazonaws.com:8080/swagger-ui.html)

### Server Spec

<hr/>

##### Request URL

```
**method** GET 
**host** ec2-15-165-109-219.ap-northeast-2.compute.amazonaws.com  
**port** 8080  
**path** /api/air-quality  
```

| Name | Type | Description | required |
|:-:|:-:|:-:|:-:|
| latitude | double |  위도 | false |
| longitude | double | 경도 | false |

##### Sample Response

```json
{
    "station": {
        "stationName": "강남대로",
        "addr": "서울 서초구 강남대로 201서초구민회관 앞 중앙차로"
    },
    "airQualityInfos": [
        {
            "dataTime": "2020-04-03 14:00",
            "pm10Value": "63",
            "pm10Grade": "2",
            "stationName": ""
        },
        {
            "dataTime": "2020-04-03 13:00",
            "pm10Value": "64",
            "pm10Grade": "2",
            "stationName": ""
        },
        {
            "dataTime": "2020-04-03 12:00",
            "pm10Value": "74",
            "pm10Grade": "2",
            "stationName": ""
        },
        {
            "dataTime": "2020-04-03 11:00",
            "pm10Value": "78",
            "pm10Grade": "2",
            "stationName": ""
        },
        {
            "dataTime": "2020-04-03 10:00",
            "pm10Value": "85",
            "pm10Grade": "2",
            "stationName": ""
        },
        {
            "dataTime": "2020-04-03 09:00",
            "pm10Value": "79",
            "pm10Grade": "2",
            "stationName": ""
        }
    ]
}
```

### Server Spec

<hr/>

##### Request URL

```
method GET 
host ec2-15-165-109-219.ap-northeast-2.compute.amazonaws.com  
port 8080  
path /api/forecast  
```

| Name | Type | Description | required |
|:-:|:-:|:-:|:-:|
| - | - |  - | - |

##### Sample Response

```json
{
    "informOverall": "○ [미세먼지] 전 권역이 '보통'으로 예상됨. 다만, 경기남부는 이른 오후에, 수도권·충청권·광주·전북은 밤에 일시적으로 '나쁨' 수준일 것으로 예상됨.",
    "informGrade": "서울 : 보통,제주 : 보통,전남 : 보통,전북 : 보통,광주 : 보통,경남 : 보통,경북 : 보통,울산 : 보통,대구 : 보통,부산 : 보통,충남 : 보통,충북 : 보통,세종 : 보통,대전 : 보통,영동 : 보통,영서 : 보통,경기남부 : 보통,경기북부 : 보통,인천 : 보통",
    "images": [
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139053",
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139069",
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139054",
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139070",
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139055",
        "http://www.airkorea.or.kr/file/viewImage/?atch_id=139071"
    ]
}
```

<hr/>