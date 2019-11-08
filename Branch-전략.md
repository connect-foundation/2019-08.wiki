1. 브랜치 전략
	-  master
		-  hotfix
		-  develop
			- feature/기능이름
			- fix/기능이름
			- refactor/기능이름
	1. Master 브랜치
마스터 브랜치는 배포용 브랜치이고 마일스톤에 따라 tag를 단다
	2. Hot fix 브랜치
핫픽스 브랜치는 배포 및 테스트시 발생된 버그들을 빠르게 고치는 브랜치이다.
	3. Develop 브랜치
실제 개발이 쌓이는 브랜치 기능개발 수정 리팩토링은 feature, fix, refactor 등과 같은 하위브랜치를 사용해서 개발한다. 목요일 7시에 master로 PR을 날린다.
