# Solid-Connection 설정 관리 구조 개선  
## Secret 서브모듈 기반 `application.yml` 관리 → AWS Parameter Store 전환

---

## 1. 도입 배경

Solid-Connection에서는 OCI -> AWS 마이그레이션 과정에서 평소 비용 절감을 위해 DB를 **EC2 내부 Docker 환경에서 운영**하고,  
부하 테스트(loadtest) 시에는 **외부 RDS를 생성하여 prod와 유사한 환경으로 전환**하는 방식으로 운영하고자 하였습니다.

이 과정에서 가장 우려되는 문제는 다음과 같았습니다.

> **환경 전환을 위해 매번 `application.yml`을 직접 수정해야 한다는 점**

기존에는 secret 서브모듈 내부에 `application.yml`을 두고 관리했기 때문에
loadtest를 수행할 때마다 다음 작업이 필요했습니다.

- DB endpoint 변경 (EC2 내부 → RDS)  
- 계정 및 비밀번호 변경  
- 기타 환경값 조정  

---

### 1.1 기존 방식의 문제

이 방식은 단순히 번거로운 수준을 넘어 다음과 같은 문제를 발생시킬 우려가 있었습니다.

#### 1) 설정 변경이 Git 이력에 남음
- 부하 테스트를 위한 임시 변경도 commit 이력에 포함됨  
- 운영 설정과 테스트 설정이 섞이는 문제 발생  

#### 2) 환경 전환 비용 증가
- 테스트 전: yml 수정  
- 테스트 후: 다시 원복  
- 반복 작업 및 실수 가능성 증가  

#### 3) 환경 전환이 코드 변경에 종속됨
- DB 변경 같은 인프라 작업이 코드 변경으로 처리됨  

#### 4) loadtest 환경의 독립성 부족
- prod와 유사한 환경을 구성하려면 매번 설정 파일 수정 필요  

---

### 1.2 결론

> **환경 전환(loadtest)을 위해 애플리케이션 설정 파일을 직접 수정해야 하고 그 변경이 Git에 남는 구조**

이 문제를 해결하기 위해 Parameter Store를 도입하게 되었습니다.

---

## 2. 해결 방향

이번 구조 개선의 목표는 다음과 같습니다.

### 2.1 환경 전환을 코드 변경 없이 수행
- DB, Redis, 외부 API 설정을 yml 수정 없이 변경  

### 2.2 loadtest 환경을 독립된 설정으로 분리
- `prod`, `dev`, `loadtest` 각각 별도의 설정 공간으로 관리  

### 2.3 설정 변경을 Git과 분리
- 테스트용 변경이 commit으로 남지 않도록 구조 개선  

---

## 3. 현재 구조

### 3.1 Parameter Store 경로 구조

- `/solid-connection/common/`  
- `/solid-connection/prod/`  
- `/solid-connection/dev/`  
- `/solid-connection/local/`  
- `/solid-connection/loadtest/`  

---

### 3.2 Spring 설정 구조

Spring Boot는 `spring.config.import`를 통해 Parameter Store를 설정 소스로 직접 가져옵니다.

공통 설정은 항상 로드됩니다.

- `aws-parameterstore:/solid-connection/common/`

그리고 profile에 따라 다음 경로가 추가됩니다.

- prod → `/solid-connection/prod/`  
- dev → `/solid-connection/dev/`  
- local → `/solid-connection/local/`  
- loadtest → `/solid-connection/loadtest/`  

---

## 4. Parameter Store가 Spring Boot에 적용되는 원리

현재 구조의 핵심은 **Parameter Store가 Spring Boot 설정 로딩 과정에 직접 포함된다는 점**입니다.

---

### 4.1 `spring.config.import`가 외부 설정 소스를 등록합니다

Spring Boot는 시작 시 `application.yml`을 읽으면서  
`spring.config.import`에 정의된 설정 소스를 함께 로드합니다.

이때 Parameter Store 경로가 지정되어 있으면:

- Spring Cloud AWS가 Parameter Store를 조회하고  
- 해당 경로의 key-value를 읽어  
- Spring Environment에 Property Source로 등록합니다  

즉, `application.yml`은 실제 값을 담는 파일이 아니라  
**외부 설정을 어디서 가져올지 정의하는 진입점 역할**을 합니다.

---

### 4.2 Parameter Store 값이 Spring Property로 변환됩니다

예를 들어 다음 값이 있다고 가정합니다.

- `/solid-connection/common/spring.data.redis.port = 6379`

Spring은 이를 다음과 같이 인식합니다.

- `spring.data.redis.port = 6379`

즉,

> **Parameter Store key → Spring property key로 그대로 매핑됩니다**

이 방식 덕분에 기존처럼 `db.url` 같은 alias를 둘 필요 없이  
**실제 사용하는 property 이름 그대로 관리할 수 있습니다.**

---

### 4.3 Spring은 여러 설정 소스를 병합합니다

Spring Boot는 여러 설정을 합쳐 최종 Environment를 구성합니다.

현재 구조에서는 다음 순서로 적용됩니다.

1. 기본 `application.yml`  
2. `/solid-connection/common/`  
3. `/solid-connection/{profile}/`  

결과적으로:

> **공통 설정 + 환경별 설정이 하나의 설정으로 병합됩니다**

---

### 4.4 Profile에 따라 설정이 자동으로 전환됩니다

#### prod 실행 시
- `/solid-connection/common/`  
- `/solid-connection/prod/`  

#### loadtest 실행 시
- `/solid-connection/common/`  
- `/solid-connection/loadtest/`  

즉,

> **환경 전환 = profile 변경**

---

### 4.5 SecureString 지원

- Parameter Store는 `SecureString`으로 암호화 저장 가능  
- KMS를 통해 복호화 후 애플리케이션에 전달  

---

## 5. loadtest 전환 방식 비교

### 기존 방식

1. `application.yml` 수정  
2. DB endpoint 변경  
3. commit 또는 임시 변경  
4. 테스트 수행  
5. 원복  

문제:
- Git 이력 오염  
- 반복 작업  
- 실수 위험  

---

### 현재 방식

1. `/solid-connection/loadtest/`에 RDS 설정 저장  
2. profile 변경  

`--spring.profiles.active=loadtest`

결과:
- 코드 변경 없음  
- yml 수정 없음  
- Git 영향 없음  
- 즉시 전환 가능  

---

## 6. 핵심 개선 포인트

### 6.1 환경 전환 단순화
- 기존: yml 수정  
- 현재: profile 변경  

### 6.2 설정과 Git 분리
- 테스트용 변경이 commit으로 남지 않음  

### 6.3 공통/환경 설정 분리
- `/common`  
- `/prod`, `/dev`, `/loadtest`  

### 6.4 property 기반 관리

- `spring.data.redis.port`  
→ 그대로 Parameter Store key로 사용  

---

## 7. 장점

- 환경 전환이 매우 간단함  
- Git 히스토리 오염 방지  
- 공통 설정 재사용 가능  
- 설정 추적 및 디버깅 용이  
- 시크릿 외부화 가능  

---

## 8. 고려사항

- IAM 권한 필요  
- Parameter Store 접근 실패 시 부팅 실패 가능  
- 네이밍 규칙 중요  
- local 환경 전략 별도 고려 필요  

---

## 9. 정리

기존에는 secret 서브모듈의 `application.yml`을 수정해 환경을 전환했지만,  
현재는 AWS Parameter Store와 Spring Config Import를 통해  
**외부 설정 기반으로 환경을 선택하는 구조로 개선했습니다.**

---

## 10. local 환경에서 Parameter Store 접근 방식

현재 local 환경에서는 별도의 설정 파일 없이도 Parameter Store를 사용할 수 있으며,  
이는 AWS CLI 로그인 상태를 기반으로 동작합니다.

### 10.1 동작 방식

로컬에서 애플리케이션을 실행할 때 다음 조건이 만족되면 Parameter Store 값을 정상적으로 가져올 수 있습니다.

- AWS CLI로 로그인되어 있음 (`aws configure` 또는 SSO 로그인)
- 해당 계정이 Parameter Store 조회 권한을 가지고 있음

Spring Cloud AWS는 내부적으로 AWS SDK의 **Default Credential Provider Chain**을 사용합니다.  
따라서 다음 순서로 자격 증명을 탐색합니다.

1. 환경 변수 (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
2. AWS CLI 설정 (`~/.aws/credentials`)
3. SSO 로그인 세션
4. 기타 인증 방식

이 때문에 로컬에서 별도의 키 설정 없이도 CLI 로그인만 되어 있으면  
Parameter Store에 접근할 수 있습니다.

---

## 11. 한 줄 요약

> **loadtest 시 DB 환경 전환을 위해 `application.yml`을 수정해야 하고 Git 이력이 오염되는 문제를 해결하기 위해, Parameter Store를 도입하여 profile 기반으로 설정을 전환하는 구조로 개선했습니다.**