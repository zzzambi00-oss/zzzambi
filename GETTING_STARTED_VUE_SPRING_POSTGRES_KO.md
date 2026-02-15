# Vue.js + Spring Boot + PostgreSQL 시작 가이드 (실행 중심)

이 문서는 **지금 바로 개발을 시작**하기 위한 최소 순서를 제공합니다.
(비개발 창업자 + 본업 병행 개발 동업자 기준)

---

## 0) 목표를 먼저 고정하세요 (MVP 범위)

첫 6~8주 목표는 아래 4개만 구현합니다.

1. 회원가입/로그인
2. 서비스(상품) 등록/조회
3. 주문 + 결제 상태 저장
4. 리뷰 작성/조회

> 범위를 지키는 것이 기술 선택보다 더 중요합니다.

---

## 1) 저장소 구조를 먼저 고정

```text
platform/
  frontend/    # Vue 3 + Vite + Pinia
  backend/     # Spring Boot
  infra/       # docker-compose, SQL, env 샘플
```

모놀리식 1개 백엔드 + 1개 프론트 구조로 시작하세요.

### 현재 상태가 "백엔드/프론트 빈 폴더"일 때 우선순위

질문하신 현재 상태(백엔드/DB 뼈대만 있고, 컨트롤러/서비스/엔터티/프론트 없음)에서는 아래 순서가 가장 빠릅니다.

1. **백엔드 최소 동작 먼저**
   - 목표: `GET /api/ping` 1개 응답 확인
   - 이유: 서버/실행환경/포트/프로필 문제가 없는지 가장 빨리 검증 가능

2. **DB 연동 최소 1기능**
   - 목표: `users` 테이블 + `signup`/`login` API만 구현
   - 이유: 엔터티/리포지토리/서비스/컨트롤러 골격을 한 번에 검증 가능

3. **프론트 최소 화면 1개 연결**
   - 목표: 로그인 화면 1개에서 `POST /api/auth/login` 호출
   - 이유: "백엔드 단품 성공"이 아니라 "사용자 흐름 성공"으로 전환

4. **그 다음 확장**
   - `services` → `orders` → `reviews` 순으로 엔터티/API/화면을 1개씩 확장

> 핵심: 처음부터 전체 구조를 완성하려고 하지 말고, **로그인 1개 흐름을 끝까지 연결**하세요.

### 7일 실행 플랜 (빈 폴더 기준)

- Day 1: backend Spring Boot 실행 + `/actuator/health` + `/api/ping`
- Day 2: `users` 테이블(Flyway) + User 엔터티/리포지토리
- Day 3: `signup` API + Postman 성공
- Day 4: `login` API + 성공/실패 케이스 확인
- Day 5: frontend(Vue) 생성 + 로그인 화면 1개
- Day 6: 프론트에서 `login` API 호출 연결
- Day 7: 에러 문구/로딩 처리 + Git 커밋 정리

이 7일 플랜이 완료되면 그 다음부터 `services` 기능으로 넘어가면 됩니다.

---

## 2) 인프라: PostgreSQL부터 띄우기

`infra/` 폴더에서 `docker compose up -d`로 DB만 먼저 실행하고,
백엔드는 로컬 실행(`./gradlew bootRun`)으로 시작하면 디버깅이 쉽습니다.

기본 DB 환경변수는 아래처럼 맞춥니다.

- `POSTGRES_DB=aiArt`
- `POSTGRES_USER=aiArt_user`
- `POSTGRES_PASSWORD=aiArt_pass`

### 필수 체크
- DB 접속 확인
- 타임존(Asia/Seoul)
- UTF-8 인코딩

---

## 3) 백엔드(Spring Boot) 첫 주 세팅 순서

`infra` 단계를 끝냈다면, 다음은 **백엔드 연결 테스트 1회**입니다.

### 먼저 답: Maven vs Gradle 뭐가 좋을까?

- **추천: Gradle (Groovy DSL)**
  - 이유 1) 현재 문서/명령어가 `./gradlew bootRun` 기준이라 그대로 따라가기 쉽습니다.
  - 이유 2) 팀원이 Spring 경험이 있다면 Gradle 사용 사례가 많아 자료가 풍부합니다.
  - 이유 3) 나중에 빌드/의존성 수정 시 속도가 빠른 편입니다.
- **Maven도 충분히 좋은 선택**입니다.
  - 회사/팀이 Maven에 더 익숙하면 Maven으로 시작해도 문제 없습니다.

> 결론: **비개발자 + 최소 혼선** 기준으로는 문서와 맞춘 `Gradle`이 가장 안전합니다.

### `backend/src/main/resources` 구조는 어떻게 생기나요?

직접 폴더를 손으로 다 만들기보다, **IntelliJ의 Spring Initializr 생성**을 쓰면 자동으로 만들어집니다.

1. IntelliJ 상단 메뉴에서 `File > New > Module...` 클릭
2. 왼쪽에서 `Spring Initializr` 선택
3. SDK는 `JDK 17`(또는 21) 선택
4. Build system 선택
   - 권장: `Gradle - Groovy`
   - 대안: `Maven`
5. Group/Artifact 입력
   - Group: `com.aiart`
   - Artifact: `backend`
6. Dependencies 선택
   - `Spring Web`
   - `Spring Data JPA`
   - `PostgreSQL Driver`
   - `Spring Boot Actuator`
   - `Validation`
7. `Create` 클릭
8. 생성 위치를 **현재 저장소의 `backend/` 폴더**로 맞춤

> 중요: 생성 화면에서 `이름(Name)`을 `aiArt`로 두면 `backend/aiArt`처럼 **한 단계 더 들어간 폴더**가 생길 수 있습니다.
> 이 경우 `gradlew`도 `backend/aiArt` 안에 있으므로, 실행 전에 해당 폴더로 이동해야 합니다.

생성이 끝나면 아래 구조가 자동으로 생깁니다.

```text
backend/
  src/
    main/
      java/
      resources/
    test/
  build.gradle (또는 pom.xml)
```

### 완전 초보용: 정말 순서대로 따라하기

아래는 IntelliJ 기준입니다.

1. IntelliJ에서 프로젝트 열기
   - `File > Open` 클릭
   - `platform`(또는 현재 저장소 루트) 폴더 선택

2. `backend`가 Spring Boot 프로젝트인지 확인
   - `build.gradle` 또는 `pom.xml`이 있으면 정상
   - 없다면 위의 `Spring Initializr` 단계부터 먼저 진행

3. 설정 파일 위치로 이동
   - `backend/src/main/resources` 폴더를 찾습니다.
   - `resources` 폴더 우클릭 → `New` → `File`
   - 파일 이름을 `application-local.yml`로 입력하고 생성

4. 아래 내용을 그대로 붙여넣기 후 저장
   ```yaml
   spring:
     datasource:
       url: jdbc:postgresql://localhost:5432/aiArt
       username: aiArt_user
       password: aiArt_pass
   ```

5. 백엔드 실행
   - IntelliJ 아래 `Terminal` 탭 클릭
   - 아래 명령 실행 (Gradle 기준, macOS/Linux/Git Bash)
   ```bash
   cd backend
   ./gradlew bootRun --args='--spring.profiles.active=local'
   ```
   - **Windows PowerShell**이라면 `./gradlew`가 아니라 아래처럼 실행
   ```powershell
   cd backend
   .\gradlew.bat bootRun --args="--spring.profiles.active=local"
   ```
   - 만약 `backend` 안에 `aiArt` 폴더가 한 번 더 생겼다면 아래처럼 실행
   ```powershell
   cd backend\aiArt
   .\gradlew.bat bootRun --args="--spring.profiles.active=local"
   ```
   - Maven이라면 아래 명령 사용
   ```bash
   cd backend
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=local
   ```
   - Windows PowerShell + Maven
   ```powershell
   cd backend
   .\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=local
   ```

6. 실행 성공 확인
   - 터미널에 `Started ...` 같은 문구가 보이면 정상 실행
   - 브라우저에서 `http://localhost:8080/actuator/health` 접속
   - `{"status":"UP"}`가 보이면 성공

7. 문제가 있으면 먼저 이것부터 확인
   - Docker DB가 켜져 있는지 (`docker compose ps`)
   - 파일 이름이 정확히 `application-local.yml`인지
   - 계정/비밀번호가 `aiArt_user` / `aiArt_pass`로 맞는지
   - 현재 폴더에 `gradlew.bat` 파일이 실제로 있는지 (`dir` 또는 `Get-ChildItem`)
   - PowerShell에서는 `./gradlew` 대신 `.\gradlew.bat`를 썼는지

### Windows 오류 대응: `JAVA_HOME is not set`

아래 오류는 **JDK 경로를 Windows가 아직 모르는 상태**라는 뜻입니다.

```text
ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.
```

1. IntelliJ에서 JDK 설치 경로 확인
   - `File > Project Structure > SDKs` 이동
   - 예시 경로: `C:\Program Files\Microsoft\jdk-21.0.10.7-hotspot`

2. PowerShell에서 현재 세션에 임시 적용(테스트용)
   ```powershell
   $env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-21.0.10.7-hotspot"
   $env:Path = "$env:JAVA_HOME\\bin;$env:Path"
   java -version
   ```
   - `java -version`이 나오면 성공

3. 같은 터미널에서 앱 실행
   ```powershell
   cd backend
   .\gradlew.bat bootRun --args="--spring.profiles.active=local"
   ```

4. 매번 설정하기 귀찮으면 시스템 환경변수에 영구 등록
   - `시작 메뉴 > 환경 변수 편집 > 시스템 환경 변수 > 환경 변수`
   - 새로 만들기: 변수 이름 `JAVA_HOME`, 변수 값은 JDK 설치 경로
   - `Path` 편집에서 `%JAVA_HOME%\bin` 추가
   - 적용 후 IntelliJ를 완전히 종료했다가 다시 실행

5. 다시 확인
   ```powershell
   java -version
   echo $env:JAVA_HOME
   ```

> 위 1~7단계까지 끝나면 "DB + 백엔드" 기본 골격은 완성입니다.

### 백엔드가 `UP`이면, 이제 바로 할 일 (다음 1~2일)

지금 상태는 **엔진 시동 성공**입니다. 이제는 "기능 1개"를 끝까지 연결하면 됩니다.

#### 우선순위 한 줄 답변

- **1순위:** 백엔드 `ping` + 백엔드 API 동작 확인
- **2순위:** 프론트에서 API 호출 연결
- **3순위(후순위):** 본격 엔터티 확장(`services`, `orders`, `reviews`)

즉, 질문하신 것처럼 **초기에는 엔터티 대량 설계보다 `ping`과 최소 API 연결이 우선**입니다.
단, `signup/login`을 만들려면 `users` 엔터티(또는 users 테이블 최소 구조) 1개는 먼저 필요합니다.

1. `헬스체크` 다음으로 `샘플 API 1개` 만들기
   - 목표: 브라우저에서 JSON 한 줄이라도 직접 받기
   - 예시: `GET /api/ping` → `{"message":"pong"}`

2. DB 테이블 1개만 먼저 만들기 (`users`)
   - 처음부터 4개 테이블/엔터티를 한 번에 하지 말고, `users`만 먼저 생성
   - 컬럼 최소: `id`, `email`, `password_hash`, `role`, `created_at`

3. 회원가입 API 1개 만들기
   - `POST /api/auth/signup`
   - 입력: 이메일/비밀번호
   - 출력: 성공 여부 + 생성된 사용자 ID

4. 로그인 API 1개 만들기
   - `POST /api/auth/login`
   - 처음에는 JWT 없이 "로그인 성공/실패"만 확인해도 충분

5. Postman(또는 IntelliJ HTTP Client)로 직접 호출 테스트
   - "서버가 뜬다"에서 끝내지 말고, 실제 요청/응답 1회 확인

6. 프론트와 첫 연결
   - Vue에서 로그인 화면 1개 생성
   - 로그인 버튼 클릭 시 `POST /api/auth/login` 호출
   - 응답 메시지 화면 표시까지 확인

7. 오늘 완료 기준(Definition of Done)
   - 브라우저에서 `/actuator/health`는 `UP`
   - API 테스트 도구에서 `signup`, `login` 각각 1회 성공
   - 프론트 로그인 버튼 → 백엔드 응답 표시까지 동작

### 초보자용 체크 순서 (실수 방지)

아래 순서만 지키면 됩니다.

1. 백엔드 켜기
2. `users` 테이블 만들기
3. `signup` API 만들고 테스트
4. `login` API 만들고 테스트
5. 프론트 로그인 화면 연결

> 핵심: 한 번에 많이 하지 말고, **작게 하나씩 성공**시키세요.

### 지금 바로 따라하기 (백엔드 기동 다음 단계)

아래는 **지금 시점(백엔드 UP 확인 완료)** 기준으로 바로 실행할 순서입니다.

#### Step 2) `users` 테이블 만들기 (Flyway)

1. `backend/src/main/resources/db/migration` 폴더 생성
2. 파일 생성: `V1__create_users_table.sql`
3. 아래 SQL 붙여넣기

```sql
CREATE TABLE IF NOT EXISTS users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(30) NOT NULL DEFAULT 'USER',
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

4. 백엔드 재실행 후, 테이블 생성 확인
   - IntelliJ DB 툴 또는 `SELECT * FROM users;` 실행

#### Step 3) `signup` API 만들고 테스트

1. `AuthController`에 `POST /api/auth/signup` 추가
2. 요청값: `email`, `password`
3. 처리 로직(최소)
   - 이메일 중복 체크
   - 비밀번호는 BCrypt로 해시 후 저장
4. 응답 예시

```json
{ "success": true, "data": { "userId": 1 } }
```

5. Postman 테스트
   - `POST http://localhost:8080/api/auth/signup`
   - Body(JSON): `{"email":"test@aiart.com","password":"1234"}`

#### Step 4) `login` API 만들고 테스트

1. `POST /api/auth/login` 추가
2. 입력 이메일로 사용자 조회
3. BCrypt로 비밀번호 비교
4. 성공/실패만 먼저 반환 (JWT는 다음 단계)

응답 예시(성공):

```json
{ "success": true, "data": { "message": "login_ok" } }
```

응답 예시(실패):

```json
{ "success": false, "error": { "code": "INVALID_CREDENTIALS" } }
```

#### Step 5) 프론트 로그인 화면 연결

1. 로그인 버튼 클릭 시 `POST /api/auth/login` 호출
2. 성공이면 "로그인 성공" 토스트 표시
3. 실패면 "이메일 또는 비밀번호 확인" 표시

#### 오늘 완료 체크

- `users` 테이블 존재 확인
- `signup` 성공 1회
- `login` 성공 1회 / 실패 1회
- 프론트에서 로그인 API 호출 성공

### 의존성 권장
- Spring Web
- Spring Data JPA
- Validation
- Spring Security
- PostgreSQL Driver
- Flyway
- Actuator

### 첫 엔티티(최소)
- `users`
- `services`
- `orders`
- `reviews`

### 규칙
- DB 스키마 변경은 Flyway 마이그레이션으로만 반영
- API 응답 포맷 통일 (`success`, `data`, `error`)
- 예외 핸들러 전역 처리

---

## 4) 프론트(Vue + Pinia) 첫 주 세팅 순서

### 기본 라이브러리
- Vue 3 + Vite
- Pinia
- Vue Router
- Axios
- i18n (ko/en/zh)

### 첫 화면(최소)
- 홈
- 서비스 목록
- 서비스 상세
- 로그인/회원가입
- 마이페이지(내 주문)

### 상태 관리 분리
- `authStore`
- `serviceStore`
- `orderStore`
- `uiStore` (로딩/토스트/언어)

---

## 5) 다국어(한국어 기본 + 영어/중국어)

처음부터 i18n 구조를 넣으세요.

- `ko.json`, `en.json`, `zh.json`
- 상단 토글: `한국어 | English | 中文`
- 정책/결제/약관 문구는 수동 번역 유지
- 사용자 생성 콘텐츠는 필요시 자동 번역 보조

---

## 6) 2주차까지 반드시 끝낼 기술 작업

1. 로그인 + JWT 발급/검증
2. 서비스 CRUD API
3. 주문 생성 API + 상태값(`REQUESTED`, `PAID`, `DONE`, `CANCELED`)
4. 프론트에서 주문 플로우 연결
5. 기본 관리자 페이지(신고 목록/주문 상태 변경)

---

## 7) 운영 안정성 최소 세트(본업 병행 팀 필수)

- 에러 모니터링: Sentry
- 애플리케이션 헬스체크: `/actuator/health`
- DB 백업 스케줄(일 1회)
- 배포 주기 고정(주 1회)

---

## 8) 기술 스택 결론

현 상황에서는 `Vue.js + Spring Boot + PostgreSQL`이 매우 현실적인 선택입니다.

- 이유 1: 동업자 숙련 스택 → 개발/유지보수 속도 유리
- 이유 2: 거래/정산 도메인에서 Spring + PostgreSQL 안정성
- 이유 3: 본업 병행 시 새 스택 학습 비용을 줄일 수 있음

---

## 9) 내일 바로 할 일 (Day 1 체크리스트)

- [ ] GitHub 저장소를 `frontend / backend / infra` 3폴더로 분리
- [ ] Docker PostgreSQL 실행 및 접속 확인
- [ ] Spring Boot 프로젝트 생성 + `/health` API 확인
- [ ] Vue 프로젝트 생성 + 라우터/Pinia/i18n 연결
- [ ] 로그인 화면 1개, 서비스 목록 화면 1개 우선 구현

이 5개만 끝나도 "개발 시작" 단계는 성공입니다.
