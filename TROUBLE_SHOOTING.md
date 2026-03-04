# 트러블슈팅

`audit-log` 적용 후 로그가 보이지 않거나 ELK 전송이 되지 않을 때 확인할 항목입니다.

## 1) 로그 파일이 생성되지 않음

### 점검 항목

1. `auditlog.enabled=true` 인지 확인
2. `auditlog.file-path` 경로가 올바른지 확인
3. 애플리케이션 프로세스에 해당 경로 쓰기 권한이 있는지 확인
4. 실제로 `AuditLogger.log(...)` 호출이 발생하는지 확인

### 확인 예시

```bash
ls -la /var/log/app
touch /var/log/app/audit.log
```

`touch`가 실패하면 권한 또는 경로 문제입니다.

## 2) 파일은 있는데 로그가 비어 있음

### 점검 항목

1. 비즈니스 코드에서 `AuditLogger` 주입/호출 누락 여부
2. 예외 흐름에서 로그 호출이 건너뛰는지 여부
3. 조건 분기(`if`)로 인해 일부 케이스만 로깅되는지 여부

### 권장 점검 방식

- 핵심 액션(로그인/수정/삭제) 직후에 `log(...)`를 강제 호출해 샘플 이벤트 기록
- 테스트 환경에서 단일 요청 1건으로 파일 append 여부 확인

## 3) ELK 전송이 안 됨

### 점검 항목

1. `auditlog.elk-enabled=true` 인지 확인
2. `auditlog.elk-endpoint` 값이 비어 있지 않은지 확인
3. 애플리케이션 서버에서 ELK endpoint까지 네트워크 접근 가능한지 확인
4. `auditlog.elk-api-key` 형식이 올바른지 확인
5. ELK/게이트웨이 측에서 요청 차단(403/401/429) 여부 확인

### 확인 예시

```bash
curl -i -X POST "https://elk.example.com/audit" \
  -H "Content-Type: application/json" \
  -H "Authorization: ApiKey <KEY>" \
  -d '{"ping":"ok"}'
```

주의: 현재 `ElkHttpAuditSink`는 비동기 `sendAsync` + fail-open 동작이라, 전송 실패 예외가 애플리케이션 오류로 드러나지 않을 수 있습니다.

## 4) Spring에서 `AuditLogger` Bean이 없음

### 점검 항목

1. 의존성에 `audit-log-config`가 포함됐는지 확인
2. Spring Boot 자동 설정 로딩 환경인지 확인
3. `auditlog.enabled=false`로 비활성화되지 않았는지 확인
4. 컴포넌트 스캔/자동 설정 제외 설정에서 해당 auto-configuration을 제외하지 않았는지 확인

### 확인 방법

- 애플리케이션 시작 로그에서 `AuditLogAutoConfiguration` 적용 여부 확인
- `ApplicationContext`에서 `AuditLogger` Bean 존재 여부 검사

## 5) 로그 포맷이 기대와 다름

### 점검 항목

1. `details`에 null 값만 들어가 키가 누락되는지 확인
2. `traceId`, `actorId`, `resourceId`를 호출 시점에 전달했는지 확인
3. 이벤트 타입(`AuditEventType`)과 액션 문자열을 팀 규칙에 맞게 사용했는지 확인

## 6) 성능/운영 이슈

### 증상

- 트래픽이 높을 때 파일 I/O 지연
- ELK endpoint 지연 시 누락 추적 어려움

### 대응 가이드

1. 파일 경로를 로컬 SSD 기반 경로로 분리
2. 로그 수집 에이전트(Filebeat 등)로 비동기 수집
3. 필요 시 `AuditSink`를 확장해 큐/배치/재시도 전략 구현
4. 민감정보 필터링 규칙을 사전에 정의

## 7) 최소 점검 체크리스트

1. `enabled`, `file-path`, `elk-*` 설정 확인
2. 파일 쓰기 권한 확인
3. 애플리케이션 코드에서 실제 `log(...)` 호출 확인
4. ELK endpoint 수동 `curl` 점검
5. 운영 로그 수집 파이프라인(Filebeat/Fluent Bit) 상태 확인
