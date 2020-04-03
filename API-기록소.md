###### [편집기록]
|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
|2020-04-1|swagger 추가 |1.0|lynn|

[스웨거](http://ec2-15-165-109-219.ap-northeast-2.compute.amazonaws.com:8080/swagger-ui.html)

### Server Spec

<hr/>
##### Request URL
> GET /api/air/quality

| Name | Type | Description |
|:-:|:-:|:-:|
| latitude | double |  위도 |
| longitude | double | 경도 |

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

<hr/>