# 개요

브랜치 전략을 정하게 된 배경과, git flow 선정 이유를 정리합니다.

# 기존 브랜치 전략 : GitHubFlow

이전까지 우리 팀은 브랜치 전략으로 GitHub Flow을 사용했다. <br>
우리 서비스는 "교환학생 지원 시기"에만 활성화되는 서비스였다. <br>
지원 시기가 아닐 때 사이트에 들어가면 "이용 가능한 시기가 아닙니다"하는 문구가 뜨기도 했다. <br>
**해당 시기가 아닐 때는 미완성 코드가 main 브랜치에 머지되어도 괜찮았다.** <br>
그렇기에 간단한 브랜치 전략인 GitHubFlow를 유용하게 사용했다. <br>

<image src="https://velog.velcdn.com/images/gmlstjq123/post/04588f97-e776-4829-a519-58f7c93b6c4a/image.png" width="700"> </image>

# 바뀐 요구사항

하지만 서비스가 커뮤니티 기능을 제공하게 되어, 우리 서비스는 시즌제 서비스가 아니라 항시 사용 가능한 서비스가 되어야 했다. <br>
'**동작 가능한 코드만 배포되어야 한다**'는 요구사항이 추가된 것이다. <br>
그리고 기능 요구사항도 복잡해짐에 따라, 한가지 기능이 여러 PR로 점진적으로 적용되는 일들이 잦아져서 <br>운영/개발 서버 분리의 필요성도 느꼈다. <br>

개발자들이 원하는 사항들은 다음과 같았다. <br>
- 동작이 100% 보장되는 브랜치가 필요하다.
  - 이 브랜치의 코드를 토대로 배포되는 서버가 운영 서버이다.
  - 이 브랜치에 깃허브의 tag 를 달아 버전을 표시해야 한다.
  - (추후 앱으로 배포될 시) 이 브랜치의 버전을 토대로 api 버전 관리를 한다.
- 기능을 추가할 때 시작할/merge할 브랜치가 필요하다.
- 새로 배포하기 전, QA할 브랜치가 필요하다.
  - QA가 된 이후에야 100% 동작하는 브랜치에 머지한다.
  - 이 브랜치의 코드를 토대로 배포되는 서버가 스테이지 서버이다.

# 채택한 전략 : Git Flow

<image src="https://github.com/user-attachments/assets/e0d0e73f-c231-4f36-bea1-2fa3783cc2b8" width="500"> </image>

GitHub Flow는 우리가 원하는 사항을 모두 만족한다 😇

- 동작이 100% 보장되는 브랜치 : master
- 기능을 시작/merge 할 브랜치 : develop (default)
- 스테이지 단계의 브랜치 : release

# Git Flow로 작업하기

우리 팀의 브랜치 전략은 git flow을 따른다. 

- feature 브랜치
  - git flow에서는 feature 브랜치라고 하지만, 실질적으로 feature, refactor, chore 등 코드 변경이 일어나는 각각의 브랜치를 칭한다.
  - fork한 레포지토리에서 생성해서 develop 브랜치에 머지한다. 
- develop 브랜치
  - 변경 사항이 있을 때, 새로운 브랜치를 생성하는 기반이 되는 브랜치
  - PR 머지의 타겟이 되는 default 브랜치
  - feature 브랜치는 develop 브랜치에 스쿼시 머지한다.
- release 브랜치
  - 새로운 배포를 준비하기 위한 브랜치
  - develop 브랜치에 머지된 커밋들을 주기적으로 머지한다.
  - release를 트리거해서 stage 서버가 배포된다.
- master 브랜치
  - 운영 서버 cd를 트리거하는 브랜치
  - release 브랜치에서 반드시 동작이 확인되는 것들만 머지한다.
  - tag와 release 기능을 사용해서 버전을 표시한다.
- hotfix 브랜치
  - master 브랜치의 버그를 수정하기 위한 브랜치
  - master 브랜치에 머지하고, 코드의 동기화를 위해서 develop에도 머지한다.


# 우려되는 점..?

회의 때 'PR이 너무 많아진다'는 단점이 이야기되었다. <br>
그래서 develop 이나 release가 없는 축약된 GitHubFlow 방식이 논의되기도 했다. <br>
하지만 필자의 과거 경험에 의하면, 문제가 없을 것이라 생각한 코드들에서 에러가 발생해서 급하게 hotfix를 하다가 꼬인 적이 있다🥲 <br>
develop과 release 브랜치를 둠으로써 우리의 운영 환경이 더 안전해질 것이라 생각한다.

<br>

ref. <br>
https://techblog.woowahan.com/2553/ <br>
https://nvie.com/posts/a-successful-git-branching-model/