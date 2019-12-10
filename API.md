### API 기록소

###### [편집기록]
|날짜|내용|버전|작성자|
|---|---|---|---|
|2019-11-25|기본 포맷 정리|0.5|이상원|
|2019-11-26|개발 예정 api 목록 추가|1.0|김경래|
|2019-12-09|API 목록 추가|1.1|이상원|
|2019-12-10|Invite API 목록 추가|1.2|고승빈|

### Server Spec

|url 주소|구분|설명|link| 
|---|---|---|---|
|/|GET| index.html 파일 조회(single page application) |-|
|/invite/:ticket| POST | Snug 초대 이메일 통해서 들어온 사용자를 해당 Snug에 가입한다. 가입완료 후, Snug Page 로 리다이렉트한다. | [link](https://github.com/connect-foundation/2019-08/pull/140)|

### API Server Spec 

|url 주소|구분|설명|link| 
|---|---|---|---|
|/api/channels/|POST| 채널 생성 | [link](https://github.com/connect-foundation/2019-08/issues/30) |
|/api/channels/:channelName| GET | 동일한 이름 채널 조회 | [link](https://github.com/connect-foundation/2019-08/issues/31)|
|/message/:snugId/:roomName| GET | 특정 채널 속 메시지 조회 | [link](https://github.com/connect-foundation/2019-08/issues/36)
|/api/posts/| POST | 메시지[포스트] 생성 | [link](https://github.com/connect-foundation/2019-08/issues/37)
|/api/auth/login|POST|로그인|[link]()|
|/api/users|POST|유저 생성|[link](https://github.com/connect-foundation/2019-08/issues/98)|
|/api/users/email/:email|GET|email 존재 여부 확인|[link](https://github.com/connect-foundation/2019-08/issues/99)|
|/api/users/:email/email|GET|user email 기반 초대된 snug 목록 조회|[link](https://github.com/connect-foundation/2019-08/issues/146)|
|/api/snug/:snugId/invite|POST| 입력받은 이메일 주소 리스트 기반으로 초대 이메일, 알림 전송 |[link](https://github.com/connect-foundation/2019-08/issues/104)|
|/api/invite/:ticket|POST|초대된 snug에 수락 혹은 거절 전송|[link](https://github.com/connect-foundation/2019-08/issues/147)|
|/api/auth/snugs/:snugId/profiles|GET|프로필 토큰 요청|[link](https://github.com/connect-foundation/2019-08/issues/142)|
|/api/channels/join|POST|채널에 참여|[link](https://github.com/connect-foundation/2019-08/issues/134)|

### 개발 예정 api 목록

| method | 주소 | body/query | code | 결과 |  설명 |
|:----------:|:-----:|:-------:|:------:|:------:|:-------:|
| get | /api/users/:id/snugs  | - |  200  | snug list | snug 리스트를 가져온다.|
| get | /api/users/:id/snugs   | - |  404  | error | 에러 코드와 메세지를 보낸다.  |
| - | - | - | - | - | - | 
| - | - | - | - | - | - | 
| post | /api/rooms | {room 정보} |  201 |   생성된 room  | body 입력 값을 통해 room을 생성한다. |
| post | /api/rooms | {room 정보} | 404 | error | 에러 코드와 메세지를 보낸다. |
| patch | /api/rooms/:id | {변경 정보} |  202  |   변경된 room  | 변경된 room 정보를 받는다. |
| patch | /api/rooms/:id | {변경 정보} |  404  | error | 에러 코드와 메세지를 보낸다. |
| delete | /api/rooms/:id | - | 202 | ? | 성공 코드와 메세지를 보낸다. | 
| delete | /api/rooms/:id | - | 404 | error | 에러 코드와 메세지를 보낸다. |
| get | api/profiles/:id/rooms | - | 200/204 | room list | profileId가 참여하고 있는 room 리스트를 가져온다. |
| get | /api/profiles/:id/rooms | - | 404 | error | 에러 코드와 메세지를 보낸다.  |
| get | /api/snugs/:id/rooms | - | 200/204  | room list | snug의 존재하는 룸 리스트를 보낸다. |
| get | /api/snugs/:id/rooms | - | 404 | error | 에러 코드와 메세지를 보낸다. |
| get | /api/snugs/:id/rooms/:name | - |  200/204  | room | snug의 존재하는 룸들의 이름 중복 검사 |
| get    |   /api/snugs/:id/rooms/:name | - | 404 | error | 에러 코드와 메세지를 보낸다. |
| - | - | - | - | - | - | 
| - | - | - | - | - | - | 
| post | /api/profiles/:Id/rooms/:id | {add} | 202 | ? | room에 참여하는 profile 추가 / 제거 |
| delete | /api/profiles/:Id/rooms/:id | {delete} | 202 | ? | room에 참여하는 profile 추가 / 제거 |
| - | - | - | - | - | - | 
| - | - | - | - | - | - | 
| get | /api/rooms/:id/posts | {offset, limit, content} | 200/204 | post list | room에 종속된 유저 정보가 포함된 post 리스트를 가져온다. |
| get | /api/rooms/:id/posts |{offset, limit, content}| 404 | error | 에러 코드와 메세지를 보낸다. |
| post | /api/posts |{post, roomId, userId}| 201 | 생성된 post | body 값으로 생성된 post 리턴 |
| post | /api/posts |{post, roomId, userId}| 404 | error | 에러 코드와 메세지를 보낸다.  |
| patch | /api/posts/:id | {변경 정보} |  202  | 변경된 room | 변경된 post를 보내준다. |
| patch | /api/posts/:id | {변경 정보} |  404  | error | 에러 코드와 메세지를 보낸다.  |
| delete | /api/posts/:id | - |  202  | ? | 성공 코드와 메세지를 보낸다. | 
| delete | /api/posts/:id | - |  404  | error | 에러 코드와 메세지를 보낸다.  |
| - | - | - | - | - | - | 
| - | - | - | - | - | - | 
| get | /api/rooms/:id/profiles | |  200  | profile list | 룸에 포함된 profile list |
| get | /api/rooms/:id/profiles | | 404  | error | 에러 코드와 메세지를 보낸다.  |
| get | /api/profiles/:id | |  200  | profile | profile 정보 |
| get | /api/profiles/:id | | 404  | error | 에러 코드와 메세지를 보낸다.  |
| post | /api/profiles | {profile} | 201 | profile | 생성된 profiles |
| post | /api/profiles | {profile} | 404 | error | 에러 코드와 메세지를 보낸다.  |
| patch | /api/profiles/:id | {수정할 profile} | 202 | profile | 변경된 profile |
| patch | /api/profiles/:id | {수정할 profile} | 404 | error | 에러 코드와 메세지를 보낸다.  |
| delete | /api/profiles/:id | | 202 | ? | 성공 코드와 메세지를 보낸다. | 
| delete | /api/profiles/:id | | 404 | error | 에러 코드와 메세지를 보낸다.  |
