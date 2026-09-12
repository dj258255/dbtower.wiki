# 운영 가이드

운영에서는 비밀값, 메타 DB, 관리 대상 계정, 백업을 서로 분리하고 관측 기능이 대상 DB에 주는 부하를 함께 관리해야 합니다.

## 배포 전 필수 확인

- `DBTOWER_DB_PASSWORD`: 전용 메타 DB 비밀번호
- `DBTOWER_ENCRYPTION_KEY`: 등록 대상 자격증명을 암호화할 32바이트 Base64 키
- `DBTOWER_COOKIE_SECURE=true`: HTTPS 프록시 뒤에서 보안 쿠키 사용
- 영속 볼륨: 메타 DB와 백업 산출물
- 별도 계정: 모니터링, 워크벤치 `READ`, 변경 `WRITE`, 백업
- 외부 명령 비밀번호: argv가 아닌 환경변수로 전달

암호화 키가 없으면 운영 프로필은 기동을 거부합니다. 키를 잃으면 저장된 대상 비밀번호를 복호화할 수 없으므로 비밀번호와 별도로 안전하게 백업해야 합니다.

## 계정 분리

| 계정 | 용도 | 원칙 |
|---|---|---|
| 모니터링 | 통계·상태·스키마 조회 | 기종별 최소 권한 |
| `READ` | 워크벤치 조회 | 읽기 전용 트랜잭션과 시간·행 제한 |
| `WRITE` | 승인 티켓 실행 | 필요한 테이블과 변경 권한만 부여 |
| 백업 | 백업 도구 실행 | 모니터링 계정과 분리 |

기종별 SQL 전문: [대상 DB 최소 권한](https://github.com/dj258255/dbtower/blob/main/docs/least-privilege.md)

## 기동 확인

```bash
docker compose -f docker-compose.app.yml ps
docker compose -f docker-compose.app.yml logs dbtower
curl http://localhost:8080/actuator/health
```

`status`가 `UP`인지 확인한 뒤 인스턴스 헬스, 쿼리 통계, 백업 신선도 순서로 확인합니다.

## 운영 시 자주 놓치는 부분

- MySQL digest 테이블이 가득 차면 새 쿼리가 통계에서 사라질 수 있습니다.
- MongoDB `system.profile`은 capped collection이라 오래된 기록을 덮어씁니다.
- ASH 샘플러는 기본으로 꺼져 있으며, 활성화 전에 대상 커넥션 한도와 보존 용량을 계산해야 합니다.
- 실시간 화면은 서버 허브를 공유하며, 보이지 않는 화면은 구독을 닫아야 합니다.
- 백업 성공만으로 끝내지 말고 격리된 대상으로 복원 검증과 원격 보관을 확인합니다.
- 성능 개선 주장은 before/after 재현 수치와 함께 기록합니다.

상세 통계 소스·샘플러·백업 규칙: [operations.md](https://github.com/dj258255/dbtower/blob/main/docs/operations.md)

배포 자산: [Kubernetes](https://github.com/dj258255/dbtower/tree/main/infra/k8s) · [Terraform](https://github.com/dj258255/dbtower/tree/main/infra/terraform) · [Ansible](https://github.com/dj258255/dbtower/tree/main/infra/ansible)
