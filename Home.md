# DBTower Wiki

DBTower는 MySQL, PostgreSQL, SQL Server, Oracle, MongoDB를 한곳에서 관제하고 승인된 변경만 안전하게 실행하는 셀프호스트 DB 운영 플랫폼입니다.

```text
관제 -> 문제 구간 비교 -> 실행계획·원인 분석 -> 변경 요청 -> 승인 -> 실행 -> 전후 비교
```

## 어디서 시작할까요?

| 목적 | 문서 |
|---|---|
| 바로 실행하기 | [[시작하기|Getting-Started]] |
| 계정별 화면을 직접 시험하기 | [[역할과 권한|Roles-and-Permissions]] -> [[수동 테스트|Manual-Test]] |
| 설계 의도 파악하기 | [[아키텍처|Architecture]] |
| 배포와 운영 준비하기 | [[운영 가이드|Operations]] |
| 자동화 연동하기 | [[API 빠른 참조|API-Quick-Reference]] |
| 실측 근거 확인하기 | [[검증 안내|Verification]] |

## 핵심 기능

| 영역 | 제공 기능 |
|---|---|
| 관제 | 쿼리 통계, 활동 그래프, Wait Event, 세션·블로킹, 복제·백업 상태 |
| 진단 | 시점 비교, 실행계획 규칙 분석, AI 1차 분석, 심층 진단, 이상·플랜 변경 감지 |
| 운영 | 헬스 스코어, SLO·에러 버짓, Advisors, FinOps, 백업·복원 검증 |
| 변경 관리 | 읽기 전용 워크벤치, 마스킹, 변경 요청, 승인, 실행, 되돌리기 |
| 연동 | REST, MCP stdio·HTTP, 웹훅, Kubernetes, Terraform, Ansible |

## 안전 경계

- 조회는 읽기 전용 계정과 타임아웃을 사용합니다.
- 요청자, 승인자, 운영자의 역할을 분리합니다.
- 승인된 티켓만 변경 계정으로 실행합니다.
- 실행 직전 행 사본과 실제 영향 행 수가 다르면 커밋하지 않습니다.
- MCP와 AI에는 변경 실행 도구를 노출하지 않습니다.
- 접속 비밀번호는 암호화해 저장하고 API 응답에 포함하지 않습니다.

## 지원 환경

| 구분 | 지원 범위 |
|---|---|
| 애플리케이션 | Java 21, Spring Boot 4, 정적 SPA |
| 메타 DB | PostgreSQL 16 |
| 관리 대상 | MySQL 8.0+, PostgreSQL 13+, SQL Server 2019+, Oracle 19c/Free, MongoDB 6.0+ |
| 배포 | Docker Compose, Kubernetes, VM 자동화 |

[저장소](https://github.com/dj258255/dbtower) · [README](https://github.com/dj258255/dbtower/blob/main/README.md) · [문서 전체 안내](https://github.com/dj258255/dbtower/blob/main/docs/README.md)
