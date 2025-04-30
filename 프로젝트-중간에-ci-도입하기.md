# 개요
솔리드 커넥션은 초기 서비스 런칭 당시, 철저히 "기능 구현"에 집중한 프로젝트였다. <br>
빠르게 돌아가는 서비스를 목표로, 테스트 코드나 안정성보다는 실제 사용자에게 기능을 전달하는 것이 최우선이었다. <br>

하지만 프로젝트가 장기화되며 상황은 달라졌다. 단순히 잘 돌아가는 것만으로는 부족했다.  <br>
**이제는 지속 가능한 코드, 안정적인 운영이 새로운 요구사항으로 등장했다.** <br>
“일단 돌아가게 하고, 그다음 리팩터링하자”는 초반의 철학은 여전히 유효하지만, 그 ‘그다음’을 실현하는 작업이 필요한 시점이 된 것이다. <br>

테스트 코드도 마찬가지였다.  <br>
이전에는 **PR에 테스트가 통과된 스크린샷을 첨부**하며 확인하는 방식으로도 충분했다.  <br>

_↓ 기존에 테스트 코드 통과를 인증하던 방법 : 스크린샷 첨부_

<img src="https://github.com/user-attachments/assets/fa0d82b0-e915-403d-84a3-bedc585077f3" width="500">
  <br>

하지만 팀의 규모가 커지고, 기능이 복잡해지면서 자연스럽게 더 강한 안전장치가 필요해졌다. <br>
그렇게 “테스트가 통과하지 않으면 머지할 수 없다.” 라는 강제성을 지닌 CI 도입을 고려하게 되었다. <br>

중요한 점은, 프로젝트 초기에 도입하는것이 아니라 어느정도 진행되던 프로젝트에 도입한다는 점이다. <br>
이미 정립된 의사결정과 충돌하지 않도록 기존의 방식을 조금씩 수정하며 CI를 도입해야 했다. <br>
이 글을 통해 단순히 “어떻게 CI를 구축했는가”를 넘어, <br>
**장기 프로젝트에서 기존의 개발 방식을 지키면서, 어떻게 최종적인 ci 스크립트를 만들었는지를 공유하려 한다.** <br>

---

# 문제 상황
처음 작성한 ci 스크립트는 아래와 같다.
```yml
name: CI with Gradle  
  
on:  
  pull_request:  
    branches: [ "develop", "release", "master" ]  
  
jobs:  
  build:  
    runs-on: ubuntu-latest  
    permissions:  
      contents: read  
      checks: write  
  
    steps:  
      - name: Checkout the code  
        uses: actions/checkout@v4  
        with:  
          token: ${{ secrets.SUBMODULE_ACCESS_TOKEN }}  
          submodules: true  
  
      - name: Set up JDK 17  
        uses: actions/setup-java@v4  
        with:  
          java-version: '17'  
          distribution: 'temurin'  
  
      - name: Setup Gradle  
        uses: gradle/actions/setup-gradle@v4  
  
      - name: Make Gradle wrapper executable  
        run: chmod +x ./gradlew  
  
      - name: Build with Gradle Wrapper  
        run: ./gradlew build  
  
      - name: Publish test results  
        uses: EnricoMi/publish-unit-test-result-action@v2  
        if: always()  
        with:  
          files: "**/build/test-results/**/*.xml"
```

간단히 요약하자면 이렇다.
- 깃허브에서 제공하는 ubuntu 러너를 사용해서
- 머지의 결과 코드와 서브 모듈에 checkout 하여
- JDK 17과 Gradle을 사용해서 빌드 후
- 테스트 결과를 코멘트로 작성

정석적인 ci 과정이라 생각했으나, `./gradlew build`를 실행할 때 <br>
test containers를 사용하는 테스트들에서 ConfigDataResourceNotFoundException 예외가 발생했다.<br>
```
Caused by: org.springframework.boot.context.config.ConfigDataResourceNotFoundException at
ConfigDataResourceNotFoundException.java:97
```


---

# 문제 원인

위 ci 스크립트와 기존의 방식이 맞물리지 않아 테스트 컨테이너를 사용하는 테스트들이 동작하지 않았다. <br>

**기존 방식 1️⃣ - 브랜치 전략** <br>
우리 팀은 아래와 같은 브랜치 전략을 따르고 있다. <br>
1/ 팀 레포에는 develop/release/main 브랜치만 존재한다. <br>
2/ feature 는 'fork한 레포지토리'에서 새로 생성한다. <br>
3/ 새로운 PR을 만들 때는 fork 레포의 브랜치 → 팀 레포의 develop 브랜치로 만든다. <br>

**기존 방식 2️⃣ - 서브모듈을 사용한 test profile 환경변수 관리** <br>
우리 팀은 서브모듈을 활용해 application-xxx.yml과 같은 파일로 환경별 변수를 관리하고 있다. <br>
예를 들어, 테스트 환경에 대해서는 application-db.yml 파일에 Testcontainers 설정이 포함되어 있다. <br>
테스트 컨테이너를 사용하는 @ActiveProfiles("test")가 실행되기 위해서는, 이 내용이 읽혀야한다. <br>

**기존 방식 3️⃣ - 서브모듈에 체크아웃하기 위한 토큰 저장 방법** <br>
서브모듈에 체크아웃하기 위해서는 private repository 접근 권한이 있는 토큰이 필요하다.  <br>
우리 프로젝트에서는 이 토큰을 GitHub Actions의 secret에 저장하고 있다. <br>

**💣 이 모든 요소가 종합적으로 맞물려 발생한 결과** <br>
GitHub의 보안 정책상, fork된 레포지토리에서 발생한 PR에 대해서는 GitHub Action의 secret이 전달되지 않는다. <br> <br>
그 결과,
- 우리 브랜치 정책을 따르는 PR들은 fork 레포에서 발생한 PR인데 → 1️⃣
- 이 PR은 GitHub Action의 secret에 접근할 수 없으므로, 서브모듈에 체크아웃할 수 없기에 → 3️⃣
- 서브모듈을 사용해야만 작동하는 test containers와 관련된 테스트들을 실행할 수 없다. → 2️⃣

---

# 해결 방법 후보

기존의 방식을 바꿔야 ci를 도입할 수 있을 것이므로, [디스커션](https://github.com/solid-connection/solid-connect-server/discussions/257)을 열어 팀원들의 의견을 구했다.

내가 제시한 문제 해결 방법은 아래와 같다.

1. ci profile 을 만들고, 이때 사용할 변수들을 서브 모듈이 아니라 resources/ 하위에 두기
    - 장점: 가장 직관적이다.
    - 단점: 기존에 resources/에는 오직 application.yml만 있어 구조가 명확했는데, 여기에 application-ci.yml이 추가되면 어색하다.
    - 의문: “ci”가 prod, dev 와 같이 또 다른 profile이 될 수 있을까?
2. 테스트 관련 변수를 application-test.yml로 분리하고 test/resources/로 옮기기
    - 장점: dev·stage·prod 환경과 달리 ‘테스트 전용’이라는 예외적 위치가 명확해져, 설정 의도가 분명해진다.
    - 단점: 테스트 설정만 별도 디렉토리에 두면 다른 환경과 관리 방식이 달라져 한 번 더 구조를 인지해야 한다.
3. 브랜치 전략 변경: 포크 대신 팀 레포에서 feature 브랜치 생성
    - 변경 전: 포크한 레포의 feature → 팀 레포의 develop
    - 변경 후: 팀 레포의 feature → 팀 레포의 develop
    - 장점: ci 실행 시 서브모듈 체크아웃에 필요한 secret이 정상 전달되어, 스크립트나 환경 변수 파일을 건드릴 필요 없이 바로 해결된다.
    - 의문: ci를 위해서 서브모듈에 체크아웃하게 하는게 보안상 타당할까?

# 결론

위의 후보들에 대해 논의한 내용을 종합하자면,
- 테스트용 설정 파일은 서브모듈이 아닌 메인 레포지토리에 포함킨다.
  - ci 에서 서브모듈을 사용하는 것은, 불필요한 의존이다.
  - 설정 실수 시 민감한 데이터(예: dev, prod 환경 변수)를 노출할 위험이 있다.
- 파일 위치는 Maven 표준 디렉터리인 /src/test/resources로 한다.
  - 해당 경로는 테스트 전용 리소스를 위한 표준 위치이며, 테스트 실행 시 가장 높은 우선순위로 로드된다.
- 파일 이름은 application-test.yml이 아닌 application.yml로 한다.
  - 이미 경로(/src/test/resources)로 테스트 전용 설정임이 명확하므로, 접미사를 붙이지 않는다.
