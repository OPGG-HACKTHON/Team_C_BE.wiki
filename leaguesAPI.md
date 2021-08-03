[updateTeamRank | PUT /leaguesApi/teamRank](#updateTeamRank-|-PUT-/leaguesApi/teamRank)

[init TeamInfo | POST /leaguesApi/teamInit](#init-TeamInfo|-POST-/leaguesApi/teamInit)

[init player Info| POST /leaguesApi/player](#init-player-Info|-POST-/leaguesApi/player)

[updateTeamRank | PUT /leaguesApi/team/Rank](#updateTeamRank-|-PUT-/leaguesApi/team/Rank)

## 외부 API, 크롤링을 통한 데이터 핸들링 파트

## Base URL
`http://3.37.194.249/`

## updateTeamRank | PUT /leaguesApi/teamRank

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "팀 테이블 업데이트를 완료했습니다."
}
```

## init TeamInfo| POST /leaguesApi/teamInit

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "팀 정보 생성을 완료했습니다."
}
```

## init player Info| POST /leaguesApi/player

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "플레이어 정보 생성을 완료했습니다."
}
```

## add API Keys| POST /leaguesApi/apiKeys

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "팀 테이블 업데이트를 완료했습니다."
}
```

## updateTeamRank | PUT /leaguesApi/team/Rank

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "API Key 세팅을 완료했습니다."
}
```