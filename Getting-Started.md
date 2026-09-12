# 시작하기

가장 빠른 실행 방법은 DBTower 앱과 전용 메타 DB만 Docker Compose로 올린 뒤, 관리할 DB를 웹 콘솔에서 등록하는 것입니다.

## 준비물

- Docker와 Docker Compose
- 사용 가능한 8080 포트
- 관리 대상 DB의 접속 정보

소스에서 개발하려면 JDK 21도 필요합니다.

## 1. 환경변수 준비

```bash
git clone https://github.com/dj258255/dbtower.git
cd dbtower
cp .env.example .env
```

`.env`에서 최소 두 값을 설정합니다.

```dotenv
DBTOWER_DB_PASSWORD=충분히-긴-메타DB-비밀번호
DBTOWER_ENCRYPTION_KEY=<openssl rand -base64 32 결과>
```

`DBTOWER_ADMIN_PASSWORD`를 비워 두면 최초 관리자 비밀번호가 앱 로그에 한 번 표시됩니다.

## 2. 실행

```bash
docker compose -f docker-compose.app.yml up -d
```

상태와 초기 비밀번호를 확인합니다.

```bash
docker compose -f docker-compose.app.yml ps
docker compose -f docker-compose.app.yml logs dbtower
```

웹 콘솔: <http://localhost:8080>

## 3. 첫 대상 등록

1. `admin`으로 로그인합니다.
2. 인스턴스 등록 화면을 엽니다.
3. DBMS, 호스트, 포트, DB 이름, 모니터링 계정을 입력합니다.
4. 헬스체크와 쿼리 통계가 표시되는지 확인합니다.
5. 워크벤치를 쓸 경우 별도의 `READ` 계정을 등록합니다.
6. 승인 티켓 실행까지 시험할 경우 별도의 `WRITE` 계정을 등록합니다.

대상 DB에는 필요한 기능만 허용한 전용 계정을 권장합니다. 기종별 권한 전문은 [최소 권한 문서](https://github.com/dj258255/dbtower/blob/main/docs/least-privilege.md)에 있습니다.

## 로컬 개발

개발용 대상 DB 5종과 모니터링 스택을 실행합니다.

```bash
docker compose up -d
DEV_ADMIN_PASSWORD=$(openssl rand -base64 24)
DBTOWER_WEBHOOK_URL="" \
DBTOWER_ADMIN_PASSWORD="$DEV_ADMIN_PASSWORD" \
DBTOWER_ENCRYPTION_KEY=$(openssl rand -base64 32) \
./gradlew bootRun
```

로그인할 때는 같은 터미널의 `DEV_ADMIN_PASSWORD` 값을 사용합니다.

변경 전 기본 검증은 다음 세 명령입니다.

```bash
./gradlew compileJava
./scripts/check-conventions.sh
./gradlew test
```

다음 읽을 문서: [[역할과 권한|Roles-and-Permissions]] · [[수동 테스트|Manual-Test]] · [[운영 가이드|Operations]]
