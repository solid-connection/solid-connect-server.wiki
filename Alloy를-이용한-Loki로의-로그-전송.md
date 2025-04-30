# 개요
Alloy의 도입 배경과 사용 원리를 정리합니다.

# 도입 배경
로그를 저장할 필요성이 대두되었고, ELK등을 사용하기 보다는 기존에 사용하던 Grafana에 Loki를 추가해 로그를 수집하기로 했습니다.

Logback에서 작성된 로그를 Promtail로 전송하는 것이 일반적이나, Promtail은 지원종료가 될 예정이기에 다른 방식을 이용했습니다.

처음에는 Logback에서 로그를 보내는 Appender중 Loki Logback Appender를 이용해서 Logback에서 바로 로그를 Loki로 보내는 구상을 했습니다. [PR #267](https://github.com/solid-connection/solid-connect-server/pull/267)
다만 이런 구현은 Durability 측면에서 아쉬운점이 있었는데, Loki 서버 장애시 로그 누실 가능성이 있었습니다.

그래서 최종적으로 Alloy를 이용해서 로그를 전송하기로 결정했습니다. [PR #284](https://github.com/solid-connection/solid-connect-server/pull/284)


# Alloy의 이해
Alloy는 Grafana에서 개발한 로그, 메트릭, 트레이스, 프로파일링 데이터를 수집 및 전달하는 경량화 도구입니다.

Spring에서는 Logback을 이용해 로그를 내보냅니다. 이때 Logback의 파일 appender를 이용해 파일로 내보냅니다.
Alloy는 여기서 파일로 내보낸 로그를 잡아 Loki 로그 저장 서버로 최종적으로 보내주는 역할을 하게 됩니다.


# 구성

## logback 설정
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="60 seconds">
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
    <include resource="org/springframework/boot/logging/logback/file-appender.xml"/>

    <springProperty scope="context" name="activeProfile" source="spring.profiles.active"/>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>/var/log/spring/wibaek.log</file>

        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- 매일 로그를 롤링 -->
            <fileNamePattern>/var/log/spring/wibaek.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory> <!-- 최근 30일 로그 보관 -->
        </rollingPolicy>

        <encoder>
            <!-- Loki에서 읽기 좋은 logfmt 형식 (간단한 key=value 스타일) -->
            <pattern>timestamp=%d{yyyy-MM-dd'T'HH:mm:ss.SSS} level=%-5level thread=%thread logger=%logger{36}
                message=%msg%n
            </pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

    <springProfile name="prod,dev">
        <root level="INFO">
            <appender-ref ref="FILE"/>
        </root>
    </springProfile>
</configuration>
```

`<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">` 로 파일 appender를 정의합니다.

그리고 `<springProfile name="prod,dev">` 를 통해 prod, dev(stage) 환경에서만 로그를 파일로 내보내게 합니다.

## Alloy 설정
alloy config 파일은 .alloy로 끝나는 것이 규칙인데요, `config.alloy`라는 이름으로 설정했습니다.

```
logging {
  level  = "info"
  format = "logfmt"
}

local.file_match "spring_logs" {
  path_targets = [{ __path__ = "/var/log/spring/*.log" }]  // 서비스 로그 파일 경로
}

loki.source.file "spring_source" {
  targets = local.file_match.spring_logs.targets  // 위에서 정의한 로그 파일 경로 사용
  forward_to = [loki.process.spring_labels.receiver]  // 읽은 로그를 처리 단계로 전달
}

loki.process "spring_labels" {
  forward_to = [loki.write.grafana_loki.receiver]  // 처리된 로그를 Loki로 전송

  stage.static_labels {
    values = {
      service = "backend",
      env = sys.env("ALLOY_ENV"),
    }
  }
}

loki.write "grafana_loki" {
  endpoint {
    url = "http://blog.wibaek.com:3100/loki/api/v1/push"
    tenant_id = "fake"  // Loki 테넌트 ID (싱글 테넌시이기에 fake로 설정)
    batch_wait = "1s"  // 로그 배치 전송 대기 시간
    batch_size = "1MB"  // 로그 배치 크기
  }
}
```

Alloy는 여러 컴포넌트가 연결되듯이 만들어져 동작합니다. 파일에서 로그를 수집하고, 로그를 처리한후, Loki 서버로 전송합니다.
이때, 환경변수는 `sys.env("ALLOY_ENV")`와 같이 사용할 수 있습니다.

### 로그의 구분
Loki에서는 로그를 라벨로 판단하는데요, 즉 적절히 라벨을 필터링해서 로그를 조회할 수 있습니다.
위에서는 service = "backend", env = "env명" 이라는 라벨이 존재하는데, 이를 통해 Loki에서 백엔드 로그를 필터링할 수 있고(백엔드 로그밖에 없긴 합니다 ^_^), dev환경의 로그인지 produciton 환경의 로그인지를 구분할 수 있습니다.
