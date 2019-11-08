### [Ground Rule](https://github.com/connect-foundation/2019-08/wiki/Ground-Rule)

---
### GitHub 사용규칙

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

---
### 코딩 컨벤션

	- Es Lint를 사용한다.
	- Typescript를 사용한다.
	- client는 함수형 react 컴포넌트를 사용한다.
	- 그 외의 기능 부분은 class를 사용한다.
	- 파일명은 소문자로 한다.
	- 대부분의 변수명은 카멜케이스로한다.
	- 설정값은 대문자 언더스코어
	- 함수는 동사 혹은 전치사형으로 한다.
	- 이 문서에 필요를 느낄시 원하는 코딩 컴벤션을 추가하고 

---
### 서비스 wiki

---
### 기능 목록
- [기능목록 버전 1.0](https://docs.google.com/spreadsheets/d/1FOm_c8hu4UsQ0PBivHLGJ0RDph8gZalLxWsoeGy2uz8/edit?usp=sharing)


---
### 데일리 스크럼
- [11월 5일](https://github.com/connect-foundation/2019-08/wiki/%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC#11%EC%9B%94-5%EC%9D%BC-%EC%8A%A4%ED%81%AC%EB%9F%BC)
- [11월 6일](https://github.com/connect-foundation/2019-08/wiki/%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC#11%EC%9B%94-6%EC%9D%BC-%EC%8A%A4%ED%81%AC%EB%9F%BC)
- [11월 7일](https://github.com/connect-foundation/2019-08/wiki/%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC#11%EC%9B%94-7%EC%9D%BC-%EC%8A%A4%ED%81%AC%EB%9F%BC)
- [11월 8일](https://github.com/connect-foundation/2019-08/wiki/%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC#11%EC%9B%94-8%EC%9D%BC-%EC%8A%A4%ED%81%AC%EB%9F%BC)

---
### 토의 & 토론

- [테스트 툴](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%88%B4%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%A0%EB%A1%A0)

- [채팅화면 기록 데이터 불러오기에 대한 토의](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B8%B0%EB%8A%A5%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%A0%EC%9D%98)

- [면담진행시 할 질문리스트 뽑기는 언제](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EB%A9%B4%EB%8B%B4-%EC%A7%84%ED%96%89%EC%8B%9C-%ED%95%A0-%EC%A7%88%EB%AC%B8%EB%93%A4%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%A0%EC%9D%98)

- [다중동시접속과 웹소켓에 대해서](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EB%8F%99%EC%8B%9C%EC%A0%91%EC%86%8D%EA%B3%BC-%EC%9B%B9%EC%86%8C%EC%BC%93)

- [매일아침 일정에 대한 토의](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EB%A9%94%EC%8B%9C%EC%A7%95-%EC%84%9C%EB%B2%84%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%A0%EC%9D%98)

- [슬랙에 가입시킬 것인가 그룹에 가입시킬 것인가.](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EC%8A%AC%EB%9E%99%EC%97%90-%EA%B0%80%EC%9E%85%EC%9D%84-%EC%8B%9C%ED%82%AC-%EA%B2%83%EC%9D%B8%EA%B0%80-%EA%B7%B8%EB%A3%B9%EC%97%90-%EA%B0%80%EC%9E%85%EC%9D%84-%EC%8B%9C%ED%82%AC%EA%B2%83%EC%9D%B8%EB%8B%A4)

- [DNS url에 대하여](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#dns-url%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC)

- [인증방식 결정](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EC%9D%B8%EC%A6%9D%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%98%EB%8A%94-%EA%B2%8C-%EC%A2%8B%EC%9D%84%EA%B9%8C)

- [기능기획과 화면기획중 무엇을 먼저 시도해야할지](https://github.com/connect-foundation/2019-08/wiki/%ED%86%A0%EC%9D%98%EC%99%80-%ED%86%A0%EB%A1%A0%EA%B3%BC-%ED%9D%AC%EC%9D%98#%EA%B8%B0%EB%8A%A5-%EA%B8%B0%ED%9A%8D%EC%84%9C-%ED%99%94%EB%A9%B4%EA%B8%B0%ED%9A%8D%EC%84%9C-%EB%AC%B4%EC%97%87%EC%9D%84-%EB%A8%BC%EC%A0%80%ED%95%B4%EC%95%BC%ED%95%A0%EA%B9%8C)

---
### 학습이 필요한 부분