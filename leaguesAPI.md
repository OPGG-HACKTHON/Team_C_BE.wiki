[updateTeamRank](#updateTeamRank)

[initTeamInfo](#initTeamInfo)

[initPlayerInfo](#initPlayerInfo)

[updateTeamRank](#updateTeamRank)

[initSchedule](#initSchedule)

## 외부 API, 크롤링을 통한 데이터 핸들링 파트

## Base URL
`http://3.37.194.249/`

## updateTeamRank

### description
특정 기간(매일) 해당 메소드를 호출하여 qwer.gg에서 순위 기록을 크롤링해서 업데이트 해줍니다.

### method
`PUT`

### url
`/leaguesApi/teamRank`

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "팀 테이블 업데이트를 완료했습니다."
}
```

## initTeamInfo

### description
팀 이름, 이미지 등의 팀 정보를 생성해줍니다. 

### method
`POST`

### url
`/leaguesApi/teamInit`

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "팀 정보 생성을 완료했습니다."
}
```

## initPlayerInfo

### description
플레이어의 이름, 라인, 프로필 이미지 등의 정보를 생성합니다.

### method
`POST`

### url
`/leaguesApi/player`


### Res
```json
{
    "success": true,
    "status": 201,
    "data": "플레이어 정보 생성을 완료했습니다."
}
```

## addAPIKeys

### description
팀과 선수에 타 API를 사용하기 위해 필요한 api key 값을 주입합니다.

### method
`POST`

### url
`/leaguesApi/apiKeys`

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "API Key 세팅을 완료했습니다."
}
```

## initSchedule

### description
테이블에 일정을 추가하는 api입니다.

### method
`POST`

### url
`/leaguesApi/schedule`

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "일정 생성을 완료했습니다."
}
```