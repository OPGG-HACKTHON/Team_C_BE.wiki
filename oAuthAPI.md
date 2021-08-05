`해당 문서 및 API는 이정표가 작성했으며 궁금하신 부분있으면 언제든 연락주세요!`

[kakaoAuthenticate](#kakaoAuthenticate)

## Passport.js 를 활용한 Oauth 인증 
### 유저 세션 생성에 이용되는 API들입니다.
## Base URL
`???`

## kakaoAuthenticate

### description
특정 기간(매일) 해당 메소드를 호출하여 qwer.gg에서 순위 기록을 크롤링해서 업데이트 해줍니다. (cron으로 매일 스케줄링할 api)

### method
`GET`

### url
`/auth/kakao`

### Res
```json
{
    "success": true,
    "status": 201,
    "data": "카카오 세션 생성 완료."
}
```
