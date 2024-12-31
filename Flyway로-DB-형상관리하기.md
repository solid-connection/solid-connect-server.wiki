작성중...

# 개요

이 문서는 Flyway를 사용해 JPA 엔티티 변경 사항을 데이터베이스에 반영하고, 이를 안전하게 배포하는 방법을 설명합니다.

# Flyway

## Flyway란?
Flyway는 데이터베이스 스키마를 버전 관리하고, 변경 사항을 자동으로 적용하는 도구입니다. JPA를 사용하는 환경에서도 Flyway를 통해 데이터베이스 변경 사항을 명시적으로 관리할 수 있습니다.

Flyway를 사용함으로서 DB 스키마를 형상관리 할 수 있습니다.

## Flyway 설정
Flyway는 properties.yml 파일에 설정합니다. Flyway 설정은 다음과 같은 형식으로 구성됩니다.

```
flyway:
  enabled: true
  locations: classpath:db/migration
  user: db_user
  password: db_password
  baseline-on-migrate: true
```

| 설정  키| 설명 |
| -- | -- |
| flyway.enabled | Flyway 사용 설정 |
| flyway.locations | flyway 마이그레이션 파일을 저장할 파일 경로 |
| flyway.user | Flyway 마이그레이션을 실행할 DB 사용자(일반 DB 사용자와 별개로 구성하여 최소 권한 원칙을 적용하는 것이 좋습니다) |
| flyway.password | Flyway 마이그레이션을 실행할 DB 사용자 비밀번호 |
| flyway.baseline-on-migrate | 테이블이 이미 존재하는 DB(비어 있지 않은 스키마)에서 기준을 설정합니다 |

### baseline-on-migrate
- 작성 예정

## Flyway 마이그레이션 파일
- 작성 예정

파일 명명 규칙: V[버전번호]__[설명].sql
예: V2__add_email_to_user.sql

## flyway_schema_history 테이블과 마이그레이션 관리
- 작성 예정

# 실제 JPA 엔티티 변경에 따라 Flyway 마이그레이션 DDL 작성하기
## Hibernate 생성 쿼리를 이용하기
다음과 같이 새롭게 email 필드가 추가되는 상황이 있습니다.
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email; // 새 필드 추가
}
```

Hibernate SQL 출력을 활성화하고 Hibernate가 생성한 DDL을 확인합니다.
```yaml
spring:
  jpa:
    show-sql: true
    format-sql: true
```

- 콘솔 출력 예시
```sql
ALTER TABLE user ADD COLUMN email VARCHAR(255);
```

위에서 생성된 SQL을 기반으로 마이그레이션 파일을 작성합니다.
```sql
-- V2__add_email_to_user.sql
ALTER TABLE user ADD COLUMN email VARCHAR(255);
```

