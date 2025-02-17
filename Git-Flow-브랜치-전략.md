# 개요

우리 팀에서 사용하고 있는 브랜치 전략인 Git Flow에 대해서 설명합니다. <br>
GitHub Flow에서 Git Flow로 브랜치 전략을 변경하게 된 계기는 [이 글](https://github.com/solid-connection/solid-connect-server/wiki/Git-Flow로-브랜치-전략-변경하기)에서 볼 수 있습니다.


---

<image src="https://velog.velcdn.com/images/gmlstjq123/post/04588f97-e776-4829-a519-58f7c93b6c4a/image.png" width="700"> </image>


# 1. Feature 브랜치

- Git Flow에서는 'feature' 브랜치라고 하지만, 실질적으로 feature, refactor, chore 등 코드 변경이 발생하는 모든 브랜치를 포함한다.
- 브랜치 네이밍 컨벤션
  - 커밋 prefix에 사용되는 prefix를 적용한다.
  - 예시: feature/user-auth, refactor/db-connection
- 작업 방식
  - 원본(메인) 레포지토리를 fork한 개인 레포지토리에서 feature 브랜치를 생성한다.
  - 기능 개발 또는 코드 변경을 진행한다.
  - develop 브랜치를 대상으로 PR을 생성하고, 리뷰 후 스쿼시 머지한다.


# 2. develop 브랜치

- 개발의 중심이 되는 브랜치로, 모든 기능 개발의 기준점이 된다.
- 항상 최신 개발 상태를 반영한다.
- PR 머지의 타겟이 되는 기본(default) 브랜치다.
- 브랜치 네이밍: develop (고정)
- 작업 방식
  - 주기적으로 release 브랜치로 머지하여 배포를 준비한다.
  - release 브랜치에 머지할 때는 merge commit으로 머지한다.
  - release 브랜치에 머지되면 CD가 트리거되어 stage 서버가 배포된다.

# 3. release 브랜치
- 새로운 배포를 준비하는 브랜치다.
- 브랜치 네이밍: release (고정)
- 작업 방식
  - develop → release 머지로 배포된 stage 서버에서 QA 및 테스트를 진행한다.
  - 사소한 버그 수정은 release 브랜치에서 직접 진행한다.
  - 검증 완료 후 master와 develop 브랜치에 머지한다. 
  develop에도 머지하는 이유는, release에서 직접 해소한 버그를 동기화하기 위함이다.

# 4. master 브랜치
- Release 브랜치에서 충분히 테스트된 코드만 머지된다.
- 이 브랜치에 병합되면 CD가 트리거되어 운영 서버에 자동 배포된다.
- 버전 관리를 위해 Git Tag와 Release 기능을 활용하여 배포 버전을 관리한다.
- tag는 master 브랜치의 release에서 머지되는 머지 커밋을 기준으로 한다.
- 브랜치 네이밍: master (고정)
