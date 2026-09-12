# API 빠른 참조

웹 콘솔, MCP, 자동화 채널은 같은 서비스 코어를 사용합니다. 이 페이지는 자주 쓰는 REST 진입점만 요약하며, 요청·응답 모델의 기준은 각 모듈의 컨트롤러와 공개 record입니다.

## 인증

- 사람: 폼 로그인 세션과 CSRF 쿠키
- 자동화: `Authorization: Bearer $DBTOWER_API_TOKEN`
- 현재 주체와 화면 능력: `GET /api/me`

Bearer 서비스 토큰은 관리자 권한이므로 운영에서는 충분히 긴 임의 값으로 만들고 비밀 저장소에서 주입합니다.

## 인스턴스

| 메서드와 경로 | 용도 |
|---|---|
| `GET /api/instances` | 접근 가능한 인스턴스 목록 |
| `POST /api/instances` | 인스턴스 등록 |
| `PUT /api/instances` | IaC용 멱등 등록 |
| `GET /api/instances/{id}/health` | 상태, 버전, 응답 시간 |
| `GET /api/instances/{id}/overview` | 헬스·복제·백업 운영 종합 |
| `GET /api/instances/{id}/query-stats` | 쿼리 통계 |
| `GET /api/instances/{id}/sessions` | 활성 세션과 블로킹 |
| `GET /api/instances/{id}/schema` | 스키마와 테이블 구조 |

등록 예시:

```bash
curl -X POST http://localhost:8080/api/instances \
  -H "Authorization: Bearer $DBTOWER_API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "local-postgres",
    "type": "POSTGRESQL",
    "host": "127.0.0.1",
    "port": 5432,
    "dbName": "sample",
    "username": "dbtower_monitor",
    "password": "..."
  }'
```

지원 타입: `MYSQL`, `POSTGRESQL`, `MSSQL`, `ORACLE`, `MONGODB`

## 분석

| 메서드와 경로 | 용도 |
|---|---|
| `POST /api/instances/{id}/explain` | 실행계획과 규칙 기반 분석 |
| `POST /api/instances/{id}/ai-analysis` | AI 1차 분석 |
| `POST /api/instances/{id}/diagnose` | 자연어 진단 |
| `POST /api/instances/{id}/deep-diagnose` | 실제 실행계획 기반 심층 진단 |
| `GET /api/instances/{id}/anomalies` | 동적 베이스라인 이상 신호 |
| `GET /api/health-score` | 전체 헬스 스코어 |

기종에 능력이나 원자료가 없으면 값을 만들지 않고 `UNSUPPORTED` 또는 미확보 사유를 반환합니다.

## 워크벤치와 변경

| 메서드와 경로 | 용도 |
|---|---|
| `POST /api/workbench/instances/{id}/query` | 읽기 전용 조회 |
| `POST /api/workbench/instances/{id}/classify` | SQL 분류 |
| `POST /api/workbench/tickets/{id}/dry-run` | 실행 후 롤백하는 사전 검증 |
| `POST /api/workbench/tickets/{id}/execute` | 승인 티켓 실행 |
| `POST /api/workbench/tickets/{id}/revert` | 행 사본 기반 되돌리기 |
| `POST /api/reviews/{id}/decision` | 승인 또는 반려 |

역할 경계는 [[역할과 권한|Roles-and-Permissions]], 전체 경로는 [API.md](https://github.com/dj258255/dbtower/blob/main/docs/API.md)를 참고합니다.
