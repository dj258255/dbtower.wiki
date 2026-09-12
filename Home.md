# DBTower | AI Platform & Cloud Infrastructure Portfolio

**반복되는 DB 운영 문의를 셀프서비스 플랫폼 문제로 재정의하고, AI가 안전하게 진단에 참여하되 권한과 실행은 플랫폼이 통제하도록 설계했습니다.**

MySQL, PostgreSQL, SQL Server, Oracle, MongoDB를 하나의 운영 모델로 묶고 관제부터 자연어 진단, 변경 요청, 승인, 실행, 전후 비교까지 연결한 셀프호스트 플랫폼입니다.

![DBTower 통합 관제 화면](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/96-glass-dashboard.jpg)

## 30초 요약

| 질문 | 답 |
|---|---|
| 어떤 문제인가 | 개발팀의 반복 DB 문의, 기종마다 흩어진 진단 도구, 승인과 실제 실행 사이의 증거 단절 |
| 어떻게 풀었나 | 5개 DBMS의 차이를 Operator 뒤에 숨기고, 사람과 Agent가 같은 서비스 코어를 역할 범위 안에서 사용하도록 구성 |
| 무엇을 만들었나 | Java 21·Spring Boot 4 백엔드, 정적 SPA, AI 도구 호출 루프, MCP·OAuth, CI/CD, Docker·Kubernetes·IaC 자동화 |
| 어디까지 맡았나 | 문제 정의, 제품 흐름, 아키텍처, 백엔드·프론트엔드·Agent Runtime, 데이터 모델, 인프라, 실DB 검증과 문서화 |
| 무엇으로 증명하나 | 재현 명령과 원문 로그를 보존한 160개 이상의 검증 절, 실제 5기종 테스트, 브라우저 E2E, before/after 측정 |

## 이 프로젝트에서 보여주는 역량

### 문제를 플랫폼으로 바꾸기

`이 쿼리가 왜 느린가`, `이 데이터를 확인해 달라`, `이 변경을 적용해 달라`는 반복 요청을 개별 대응하지 않고 공통 흐름으로 구조화했습니다.

```text
관제 -> 문제 구간 비교 -> Agent 진단 -> 변경 요청 -> 승인 -> 실행 -> 전후 비교
```

### AI를 기능이 아니라 시스템으로 다루기

- 모델이 MCP 읽기 도구를 선택하는 Agentic Workflow를 구현했습니다.
- 프롬프트가 아니라 코드가 대상 인스턴스, 호출자 권한, 데이터 반출 범위를 강제합니다.
- NL2SQL 품질을 느낌이 아닌 실행 결과로 채점하는 평가 스크립트와 데이터셋을 만들었습니다.
- 긴 AI 응답은 SSE로 흘려 보여주고, 완료본만 저장·분류합니다.

자세히: [[AI Platform Engineering|AI-Platform-Engineering]]

### 경계를 넘나들며 끝까지 만들기

16개 Spring Modulith 모듈, 의존성 없는 웹 콘솔, MCP와 ChatOps, PostgreSQL 메타 저장소, Docker Compose와 Kubernetes·Terraform·Ansible까지 한 제품 흐름으로 연결했습니다.

자세히: [[Builder Workflow|Builder-Workflow]]

### 배포 이후까지 운영 가능한 형태로 만들기

PR 검증부터 멀티아키텍처 이미지 게시, 컨테이너 헬스체크, Kubernetes 생성·Secret·자동 등록, 메트릭과 장애 격리, 자격증명 수명주기까지 연결했습니다.

자세히: [[Cloud & Container Engineering|Cloud-Container-Engineering]]

## 대표 결과

| 문제 | Before | After | 판단과 근거 |
|---|---:|---:|---|
| AI 분석 전까지 사용자가 빈 화면을 기다림 | 실행계획도 38~39초 뒤 표시 | 실행계획 0.02~0.05초, AI는 스트리밍 | AI보다 결정론적 근거를 먼저 제공 |
| AI 대기 중 플랫폼 DB 커넥션 점유 | 동시 요청 4건에서 active 4 | active 0 | 외부 호출을 트랜잭션 밖으로 분리 |
| 세션 화면 10명이 대상 DB를 각각 폴링 | 30초간 150회 | 서버 허브 14회 | 실시간 UX가 관측 부하를 키우지 않게 |
| 응답 없는 대상 하나가 전체 폴러를 막음 | 25초 초과 | 약 2초 | 로그인 단계만 제한하고 장기 작업은 보존 |
| 인덱스 변경 전후 평균 지연 | 46.378 ms | 0.521 ms | 승인 티켓과 동일 부하로 전후 측정 |
| 200만 행 스냅샷 보존 정리 | DELETE 1,879.9 ms | 파티션 DROP 12.8 ms | 데이터 수명주기를 테이블 구조로 이동 |

측정 환경과 원문: [[검증 안내|Verification]]

## 대표 사례

1. **Agent 권한 경계**: 프롬프트 인젝션이 다른 팀 인스턴스로 도구를 돌리지 못하도록 호출 정책을 순수 함수로 분리하고 대상 ID를 고정했습니다.
2. **요청자 신원 보존**: MCP가 서비스 토큰으로 위임해 자기 승인이 가능했던 결함을 재현하고, 호출자 토큰 위임으로 `200 -> 409`를 확인했습니다.
3. **승인 변경의 실행 불변식**: SQL 파싱이 틀려도 행 사본 수와 영향 행 수가 다르면 커밋하지 않도록 실행 계층에서 보장했습니다.
4. **실DB가 찾은 결함**: H2에서 통과하던 Oracle 읽기 전용과 Data Guard 쿼리 문제를 실제 DB에서 발견하고 기종별 경계로 수정했습니다.
5. **관측 가능한 기다림**: AI 진행 상황은 스트리밍하되 저장과 판정은 완성본으로 유지하고, 멈춘 자식 프로세스까지 제한 시간 안에 종료했습니다.

상황, 선택지, 검증, 배운 점: [[Engineering Case Studies|Engineering-Case-Studies]]

## 직무별 5분 읽기

| 관심 직무 | 권장 순서 |
|---|---|
| AI Platform | Home -> [[AI Platform Engineering|AI-Platform-Engineering]] -> [[Engineering Case Studies|Engineering-Case-Studies]] |
| Cloud·Container | Home -> [[Cloud & Container Engineering|Cloud-Container-Engineering]] -> [[검증 안내|Verification]] |
| Backend·Platform | Home -> [[아키텍처|Architecture]] -> [[Builder Workflow|Builder-Workflow]] |
| 제품 구현 | Home -> [[제품 둘러보기|Product-Tour]] -> [[수동 테스트|Manual-Test]] |

직접 실행하려면 [[시작하기|Getting-Started]], 역할을 바꿔 확인하려면 [[수동 테스트|Manual-Test]]를 따라가면 됩니다.

## 기술과 범위

`Java 21` · `Spring Boot 4` · `Spring Security` · `Spring Modulith` · `PostgreSQL` · `Vanilla JavaScript` · `SSE` · `MCP` · `OAuth 2.1 / PKCE` · `Anthropic` · `GitHub Actions` · `Docker` · `Kubernetes` · `Terraform` · `Ansible` · `Prometheus` · `Grafana` · `Vault`

이 프로젝트는 통제된 로컬·CI 환경과 실제 DB 5종에서 검증한 포트폴리오 프로젝트입니다. 실제 사내 사용자 규모나 프로덕션 트래픽을 경험한 것처럼 표현하지 않습니다.

[소스 코드](https://github.com/dj258255/dbtower) · [한 장 요약](https://github.com/dj258255/dbtower/blob/main/docs/PORTFOLIO-ONEPAGER.md) · [검증 원문](https://github.com/dj258255/dbtower/blob/main/docs/VERIFICATION.md)
