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

정석적인 ci 과정이라 생각했으나, `./gradlew build` 명령어에서 계속해서 ConfigDataResourceNotFoundException 예외가 발생했다.
```
Caused by: org.springframework.boot.context.config.ConfigDataResourceNotFoundException at
ConfigDataResourceNotFoundException.java:97
```

---


## 후보 2 - 서브모듈 check out 실패
`./gradlew build` 명령어가 로컬에서는 정상 작동했다.
하지만 ci 에서는 문제가 있었으니,.. 서브모듈 check out이 실패했을수도 있겠다 생각했다.

결론적으로 이 부분이 문제가 되고 있는게 맞았다!
그런데 원인이 복합적으로 존재했다.
- 서브모듈 체크아웃에 사용되는 토큰은 깃허브 액션의 secret에 저장되어있다.
- 우리 팀의 브랜치 정책에 의해서, 팀 레포에는 develop/release/main 브랜치만 존재한다.
  feature 는 'fork한 레포지토리'에서 새로 생성한다.
  따라서 ci 는 'fork한 레포의 브랜치'로부터 '우리 팀 레포의 develop 브랜치'로의 병합을 대상으로 한다.
- 그런데 [깃허브 액션 secret](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#using-secrets-in-a-workflow)의 정책을 보면, 
  **fork한 레포로부터 트리거된 워크플로우에는 secret 이 전달되지 않는다**고 한다.

<img src="https://github.com/user-attachments/assets/78b0cd36-b447-4e2c-ac50-aee10d19cc6e" width="500">

---
# 해결 방법 고민 과정
글의 시작에서 언급했던, 'GitHub action에서 test containers를 사용하기 위해서는 별도의 설정을 하지 않아도 된다'라고 한 test containers의 공식문서는 결국 옳았다..! 😲

문제가 되었던 부분은, 
- 우리 팀의 브랜치 전략
- 우리 팀의 환경 변수 관리 방법
- 이들을 모두 지키며 ci 스크립트를 작성하는 것
이들이 공존할 수 없다는 사실이었다.

문제를 해결하기 위해 고민한 방법들은 다음과 같다.
- ci 용 프로파일을 만들고, 서브모듈(resources/secret)이 아니라 resources/의 하위에 위치시킨다.
	- 아주 직관적인 해결방법
	- 하지만 resources/ 하위에 application.yml 뿐 아니라 application-ci.yml 이 있게 된다는건 뭔가 거슬린다...
	- 그리고 ci를 위한 변수가 test를 위한 변수와 뭐가 다르지..?
	  그냥 application-test 로의 분리가 더 나을것 같기도 하다.
- application-test.yml 을 따로 분리하고, test/resources/ 하위에 위치시킨다.
	- 다른 환경들(dev, prod, stage)과는 다른 예외적인 설정 → 한 번 더 생각하게 한다.
- `fork한 레포의 feature → 팀 레포의 develop`으로 정해뒀던 브랜치 전략을
  `팀 레포의 feature → 팀 레포의 develop`으로 바꿔서, ci 시에 서브모듈에 체크아웃하게 한다.
	- ci 스크립트나 환경변수 파일을 변경하지 않아도 되므로 간편하다.
	- 팀원들에게 변경의 이유만 잘 전달하면 된다!
	- 하지만 ci 를 위해 시크릿 레포에 체크아웃하는것 자체가 맞는건가? 하는 의문이 든다.



