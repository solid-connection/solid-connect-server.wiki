# 개요

우리 팀에서 사용하고 있는 브랜치 전략에 대해서 설명합니다. <br>
브랜치 전략 변경 히스토리는 아래 글에서 볼 수 있습니다.

- [Git Flow로 변경](https://github.com/solid-connection/solid-connect-server/wiki/브랜치-전략-변경기-1\)-%E2%80%90-Git-Flow로-변경)
- [우리 팀만의 전략으로!](https://github.com/solid-connection/solid-connect-server/wiki/브랜치-전략-변경기-2\)-%E2%80%90-우리-팀만의-전략으로!)


---


# 1. feature

- 통칭하여 'feature' 브랜치라고 하지만, 작업의 내용으로 따지자면 feature, refactor, chore 등 코드 변경이 발생하는 모든 브랜치를 포함한다.
- 작업 방식
  - 원본(메인) 레포지토리를 fork한 개인 레포지토리에서 develop 브랜치를 기반으로 feature 브랜치를 생성한다.
  - 기능 개발 또는 코드 변경을 진행한다.
  - develop 브랜치를 대상으로 PR을 생성하고, 리뷰 후 Squash Merge 한다.
- 브랜치 네이밍 컨벤션
  - 커밋 prefix에 사용되는 prefix를 적용한다.
  - 이슈 번호를 포함하여, 어떤 이슈를 해결하기 위함인지 나타낸다.
  - 예시: feature/230-user-auth, refactor/50-db-connection

# 2. develop

- 개발의 중심이 되는 브랜치로, 모든 기능 개발의 기준점이 된다. 항상 최신 개발 상태를 반영한다.
- default branch 이다. (PR 머지의 기본 타겟이 되는 브랜치)
- develop에 병합되면 CD가 트리거되어 dev 서버에 자동 배포된다.
- 작업 방식
  - dev 서버에서 정상 작동을 확인한 후, master 브랜치로 머지하여 운영 환경에 배포한다.
  - master 브랜치에 머지할 때는 Merge Commit으로 머지한다.
- 브랜치 네이밍: develop (고정)

# 3. master
- develop 브랜치에서 충분히 테스트된 코드만 머지된다.
- 이 브랜치에 병합되면 CD가 트리거되어 운영 서버에 자동 배포된다.
- 버전 관리를 위해 Git Tag와 Release 기능을 활용하여 배포 버전을 관리한다.
- tag는 master 브랜치의 develop에서 머지되는 머지 커밋을 기준으로 한다.
- 브랜치 네이밍: master (고정)
