# 검증 안내

DBTower의 성능·안정성 주장은 재현 명령, 원문 출력, 측정값과 함께 [docs/VERIFICATION.md](https://github.com/dj258255/dbtower/blob/main/docs/VERIFICATION.md)에 기록합니다. 이 문서는 실험 노트라서 의도적으로 길며, 처음부터 읽기보다 필요한 절 번호를 검색하는 편이 빠릅니다.

## 기본 검증

```bash
./gradlew compileJava
./scripts/check-conventions.sh
./gradlew test
```

대상 DB가 필요한 검증은 다음 환경을 기준으로 재현합니다.

```bash
docker compose up -d
```

## 대표 실측

| 검증 | Before | After | 근거 절 |
|---|---:|---:|---|
| 시점 비교 조회, 50만 행 | 21.269 ms | 0.062 ms | 9 |
| 동일 부하 인덱스 티켓 전후 평균 지연 | 46.378 ms | 0.521 ms | 132 |
| 무응답 대상이 폴러 전체를 막던 시간 | 25초 초과 | 약 2초 | 134 |
| 세션 화면 10명의 30초간 대상 조회 | 150회 | 14회 | 140 |

## 무엇을 어디서 찾나요?

| 확인 대상 | 문서 |
|---|---|
| 전체 실험 로그와 스크린샷 | [VERIFICATION.md](https://github.com/dj258255/dbtower/blob/main/docs/VERIFICATION.md) |
| 현재 아키텍처와 결정 | [DESIGN.md](https://github.com/dj258255/dbtower/blob/main/docs/DESIGN.md) |
| 완료 단계와 남은 범위 | [ROADMAP.md](https://github.com/dj258255/dbtower/blob/main/docs/ROADMAP.md) |
| 릴리스별 변경 | [CHANGELOG.md](https://github.com/dj258255/dbtower/blob/main/CHANGELOG.md) |
| 보안·수명주기 감사 | [HARDENING-ROADMAP.md](https://github.com/dj258255/dbtower/blob/main/docs/HARDENING-ROADMAP.md) |

## 인프라 검증 지도

| 주제 | VERIFICATION 절 |
|---|---:|
| Prometheus·Grafana와 exporter | 13 |
| Kubernetes CloudNativePG E2E | 43 |
| Ansible 멱등 실행·Terraform validate | 44~45 |
| 멀티스테이지 이미지·Compose·GHCR | 52 |
| 플랫폼 단일 노드 하드닝 | 64 |
| 공유 세션과 팀 스코프 | 77 |
| 디스크 포화 예측·호스트 신호 | 78~79 |
| 2노드 수집 샤딩·페일오버·분산 잠금 | 80 |
| 월 파티셔닝과 커넥션 온디맨드 | 81~82 |
| 백업 암호화·Vault 동적 계정·CloudWatch 소스 | 86·89~90 |
| 실시간 조회 허브와 노드 간 조율 | 140·144 |

인프라 관점의 요약과 구현하지 않은 범위는 [[Cloud & Container Engineering|Cloud-Container-Engineering]]에 있습니다.

새 성능 주장은 before/after를 같은 조건에서 직접 측정하고, 재현 명령과 함께 검증 문서에 추가합니다. 수치가 없는 개선 표현은 사용하지 않습니다.
