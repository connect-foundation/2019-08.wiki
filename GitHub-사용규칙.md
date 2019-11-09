- #### [Branch 전략](https://github.com/connect-foundation/2019-08/wiki/Branch-%EC%A0%84%EB%9E%B5)

- #### PR 규칙
	- PR template을 이용한다.
	- 코드리뷰는 적어도 한 사람이 approve 했을 경우에만 merge 
		- 머지 커밋을 남긴다. ex) merged by @gg And reviewed by @raccoonback


- #### [Commit 규칙](https://github.com/connect-foundation/2019-08/wiki/Commit-%EA%B7%9C%EC%B9%99)

- #### 프로젝트 규칙
	- projects / milestone
		- 실제 개발해야할 피쳐들을 projects 에 이슈로 올린다.
		- 매주 Iteration 을 정해서 작업해야할 목표 작업량을 산출하여 개발한다.
		- 개발자 지정

	- 배포 전략
		- CI 도구 : Github Actions
		- master 브랜치 
			- 코드 스타일 분석, 테스트, 빌드 진행한다.
			- 브랜치에 merge 될 때마다, master server에 배포한다.
		- develop 브랜치  
			- 코드 스타일 분석, 테스트, 빌드 진행한다.
			- 12:00 자정에만 dev-server 에 배포한다.

- #### Issue Template document

	- [Bug Report](https://github.com/connect-foundation/2019-08/wiki/Bug-Report-template)
		- 버그발생시 사용하는 이슈 템플릿
	- [Feature Request](https://github.com/connect-foundation/2019-08/wiki/Feature-Request)
		- 백로그에 작성된 혹은 스프린트당시 작성된 피쳐를 제외하고 당장 추가해볼만한 혹은 추가해야하는 피쳐를 설명하는 이슈 템플릿
	- [Help](https://github.com/connect-foundation/2019-08/wiki/Help)
		- 도움이 필요하거나 질문이 있을 때 사용하는 이슈 템플릿
	- [Feature](https://github.com/connect-foundation/2019-08/wiki/Feature)
		- 백로그 피쳐를 이슈에 올릴때 사용하는 이슈 템플릿

