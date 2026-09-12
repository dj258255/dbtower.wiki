# 제품 둘러보기

DBTower의 핵심은 기능을 따로 보여주는 것이 아니라, 문제 발견부터 안전한 변경과 결과 확인까지 한 흐름으로 이어지는 데 있습니다.

## 1. 한곳에서 이상을 찾는다

5개 DBMS의 쿼리 통계, 상태, 복제, 백업을 같은 용어로 봅니다. 평소 구간과 문제 구간을 비교해 새로 나타난 쿼리와 호출량·지연 변화를 찾습니다.

![시점 비교 화면](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/112-glass-compare.jpg)

## 2. 결정론적 근거를 먼저 본다

쿼리를 선택하면 실제 실행계획과 사람이 정의한 규칙 분석을 먼저 보여줍니다. AI 분석은 같은 근거 위에서 도착하는 대로 스트리밍하며, 모델이 없어도 기본 진단은 동작합니다.

![실행계획과 AI 1차 분석](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/108-glass-query-ai.jpg)

## 3. Agent에게 추가 진단을 맡긴다

자연어 질문을 받은 Agent가 헬스, 활동, 세션, 비교, 실행계획 같은 읽기 도구를 선택합니다. 진행 단계와 사용한 근거를 화면에 남기며, 변경 실행 도구는 갖지 않습니다.

![자연어 심층 진단](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/113-glass-deep-diagnose.jpg)

## 4. 워크벤치에서 확인하고 요청한다

스키마 트리와 테이블 상세를 보며 읽기 전용 계정으로 조회합니다. 결과는 정책에 따라 마스킹되고, 변경 SQL은 즉시 실행되지 않고 요청 티켓으로 전환됩니다.

![마스킹된 워크벤치 조회](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/111-glass-workbench-masked.jpg)

## 5. 승인과 실행을 분리한다

요청자는 요청만, 승인자는 드라이런과 승인만, 운영자는 승인된 티켓의 실행과 되돌리기만 합니다. 실행 기록에는 요청자·승인자·실행자가 각각 남습니다.

| 승인자 화면 | 운영자 화면 |
|---|---|
| ![승인자](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/118-glass-persona-approver-approved.jpg) | ![운영자](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/119-glass-persona-operator-approved.jpg) |

## 6. 결과를 다시 관제로 연결한다

행·구조·실행계획·동일 부하의 지연과 변경 시각 전후 워크로드를 함께 비교합니다. 변경 화면에서 끝내지 않고 관제의 원래 문제 구간으로 돌아가 효과를 확인합니다.

![티켓 실행 전후 워크로드](https://raw.githubusercontent.com/dj258255/dbtower/main/docs/images/webui/116-glass-ticket-workload.jpg)

## 직접 확인하기

- 5분 발표 흐름: [DEMO-5MIN.md](https://github.com/dj258255/dbtower/blob/main/docs/DEMO-5MIN.md)
- 로컬 실행: [[시작하기|Getting-Started]]
- 다섯 역할 테스트: [[역할별 수동 테스트|Manual-Test]]
- 권한 모델: [[역할과 권한|Roles-and-Permissions]]
