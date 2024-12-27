작성중...

# 개요

이 문서는 Flyway를 사용해 JPA 엔티티 변경 사항을 데이터베이스에 반영하고, 이를 안전하게 배포하는 방법을 설명합니다.

## Flyway란?
Flyway는 데이터베이스 스키마를 버전 관리하고, 변경 사항을 자동으로 적용하는 도구입니다. JPA를 사용하는 환경에서도 Flyway를 통해 데이터베이스 변경 사항을 명시적으로 관리할 수 있습니다.

# Flyway 설정
Flyway는 properties.yml 파일에 설정합니다. 아래 예시를 참고해 Flyway 관련 설정이 제대로 되었는지 확인하세요.

```
flyway:
  url: jdbc:mysql://localhost:3306/your_database
  user: your_user
  password: your_password
  locations: classpath:db/migration
  baseline-on-migrate: true
  validate-on-migrate: true
```

| 설정  키| 설명 |
| -- | -- |
| flyway.url | 데이터베이스 연결 URL. JDBC 형식을 사용하며, 대상 데이터베이스를 지정합니다. |


# JPA 엔티티 변경과 Flyway 마이그레이션
## JPA 엔티티 변경
1. 엔티티 변경: JPA 엔티티를 수정하거나 새 필드를 추가합니다.
```
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email; // 새 필드 추가
}
```
Hibernate SQL 출력 활성화: Hibernate가 생성할 DDL을 확인합니다.
```
spring:
  jpa:
    show-sql: true
    format-sql: true
```

콘솔 출력 확인: 변경 사항에 대한 SQL을 Hibernate가 생성합니다.
```
ALTER TABLE user ADD COLUMN email VARCHAR(255);

```

## Flyway 마이그레이션 파일 작성
Flyway는 위에서 생성된 SQL을 기반으로 마이그레이션 파일을 작성합니다.

작성 규칙

파일 명명 규칙: V[버전번호]__[설명].sql
예: V2__add_email_to_user.sql
저장 위치: src/main/resources/db/migration

```
-- V2__add_email_to_user.sql
ALTER TABLE user ADD COLUMN email VARCHAR(255);
```






