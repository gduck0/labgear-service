# LabGear

학생이 학과 기자재를 기간 단위로 예약하고, 관리자가 대여와 반납을 처리하는 서비스입니다. Java와 Spring Boot로 만든 개인 프로젝트입니다. 백엔드를 직접 설계하고 구현했으며, MySQL 통합 테스트를 작성하고 CI를 구성했습니다.

[![LabGear CI](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml/badge.svg)](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml)

## 같은 기자재에 동시 요청이 들어오면

예약에서는 **여러 예약의 날짜가 겹치지 않아야** 하고, 등록에서는 **같은 기자재 ID가 중복되지 않아야** 합니다. 지켜야 할 규칙이 달라서 해결책도 다르게 골랐습니다.

| 문제 | 선택한 해결책 | MySQL 검증 결과 |
| --- | --- | --- |
| 겹치는 기간에 동시 예약 | 두 요청이 공유하는 **기자재 행**을 잠가 겹침 검사와 저장을 순서대로 처리 | 30회 모두 `201`과 `409`가 한 건씩 반환됐고 예약은 한 건만 남음 |
| 같은 ID로 동시 등록 | **DB 기본키**에 중복 차단을 맡기고 새 행을 `persist()`로 저장 | 수정 후 60회 모두 한 요청만 성공했고 성공한 요청의 이름이 DB에 남음 |

![학과 기자재를 찾아 예약할 수 있는 LabGear 메인 화면](docs/images/homepage-hero.png)

## 1. 겹치는 예약을 막기 위해 기자재 행을 잠금

기존에는 겹치는 예약이 없으면 바로 저장했습니다. 두 요청이 서로의 저장 결과를 보기 전에 조회하면 둘 다 같은 기간을 예약할 수 있었습니다.

새 예약 행은 아직 없지만 두 요청이 가리키는 **기자재 행은 이미 존재**합니다. 일반적인 `UNIQUE` 제약으로 임의의 날짜 범위가 겹치는지를 검사하기도 어렵습니다. 그래서 `createReservation()`은 `READ_COMMITTED` 트랜잭션 안에서 기자재 행에 비관적 쓰기 잠금(`PESSIMISTIC_WRITE`)을 건 뒤 기간을 검사하고 저장합니다. 첫 요청이 커밋하면 다음 요청이 잠금을 얻고, 먼저 저장된 예약을 확인합니다.

같은 기자재의 예약 요청은 기간이 겹치지 않아도 잠금을 순서대로 얻습니다. 같은 기자재의 중복 예약을 막기 위해 이 대기를 감수했습니다. 잠금 범위 테스트에서는 기간이 겹치지 않는 두 요청이 순서대로 처리된 뒤 모두 성공했고, 한 기자재의 잠금을 유지하는 동안에도 다른 기자재 예약과 잠긴 기자재의 일반 조회는 진행됐습니다.

[동시 예약 테스트](src/test/java/com/gduck0/labgear/ReservationConcurrentApiIntegrationTest.java) / [잠금 범위 테스트](src/test/java/com/gduck0/labgear/ReservationConcurrencyScopeIntegrationTest.java)

## 2. 같은 ID 등록은 기본키 제약으로 처리

관리자 두 명이 같은 ID로 다른 이름의 기자재를 등록하면, 둘 다 사전 중복 검사를 통과할 수 있었습니다. 등록할 때 ID를 미리 지정하는 구조라 Spring Data JPA의 `save()`가 `merge()` 경로를 타면서 기존 값을 덮어쓸 가능성도 있었습니다. 수정 전 60회 중 6회는 두 요청 모두 `201`을 받았고, 나머지 54회에서는 예외가 처리되지 않았습니다. [수정 전 재현 기록](https://github.com/gduck0/labgear-service/actions/runs/41377287168)

기자재 ID의 유일성은 기본키가 이미 보장하므로 별도 잠금은 두지 않았습니다. 신규 INSERT를 의도한다는 점을 명확히 하려고 `EntityManager.persist()`로 바꿨습니다. 그래도 테스트가 실패했습니다. DB는 중복을 거부했지만 애플리케이션이 그 예외를 HTTP 응답으로 처리하지 않았기 때문입니다. MySQL 중복 키 오류(`1062`)를 `409`로 변환해 해결했습니다.

최종 테스트에서는 `201`과 `409`가 한 건씩이고, DB에 한 행만 있으며, **저장된 이름이 실제로 `201`을 받은 요청의 이름과 같은지** 확인했습니다. 응답 코드가 맞더라도 DB 값이 덮였다면 실패합니다.

[동시 등록 테스트](src/test/java/com/gduck0/labgear/EquipmentConcurrentRegistrationIntegrationTest.java)

## 3. 이중 대여는 예약이 아니라 기자재 단위로 차단

기간이 다른 예약 두 건은 모두 유효하지만, 실물 기자재 하나를 동시에 두 사람에게 빌려줄 수는 없습니다. 대상 예약 행만 잠그던 초기 구현은 두 요청을 순서대로 처리해도 이중 대여를 막지 못했습니다. 대여 시에도 기자재 행을 먼저 잠그고 대여 중인 예약이 있는지 확인하도록 바꿨습니다. 순차 요청과 동시 요청에서 이중 대여가 거부되고, 반납 뒤에는 다음 대여가 성공하는지 검증했습니다.

[대여와 반납 테스트](src/test/java/com/gduck0/labgear/ReservationRentalReturnIntegrationTest.java) / [대안 비교, 삭제와 예약의 경쟁, 검증 조건](docs/concurrency-scenarios.md)

## 기능과 화면

### 학생: 예약된 날짜를 보고 기간 선택

학생은 기자재를 찾아 달력에서 이미 예약된 날짜를 확인한 뒤, 시작일과 종료일을 선택합니다. 예약 현황 API는 기간만 반환하며 예약자 정보는 노출하지 않습니다. 달력은 날짜 선택을 돕고, 예약이 겹치는지는 서버에서 다시 확인합니다. [예약 현황 API 테스트](src/test/java/com/gduck0/labgear/ReservedPeriodsIntegrationTest.java)

<img src="docs/images/student-reservation-calendar.png" alt="이미 예약된 날짜가 표시되며 시작일과 종료일을 선택하는 학생 화면" width="340">

### 관리자: 기자재를 등록하고 대여와 반납 기록

관리자는 기자재를 관리하고 예약 목록에서 대여와 반납을 처리합니다. 취소하거나 반납한 예약도 이력에 남습니다. 취소된 기간은 다시 예약할 수 있고, 반납을 일찍 해도 원래 예약 종료일까지는 다른 예약을 받지 않습니다.

![대여 중인 예약과 반납 완료 이력을 확인하는 관리자 화면](docs/images/admin-rental-management.png)

## 기술과 검증 범위

- **백엔드:** Java 21, Spring Boot 4.1.1, Spring Data JPA, Spring Security, MySQL 8.4. 세션 로그인과 학생·관리자 권한을 적용하고, 학생의 예약 조회와 취소는 본인 계정으로 제한합니다.
- **화면:** React 19, Vite 6
- **자동 검증:** [GitHub Actions](.github/workflows/ci.yml)에서 실제 MySQL 컨테이너를 사용하는 API 통합 테스트와 프론트엔드 빌드를 실행합니다. 동시 요청은 `CountDownLatch`로 출발 시점을 맞추며 HTTP 응답과 최종 DB 상태를 함께 확인합니다.

동시 출발이 DB에서 두 요청의 실행 구간이 반드시 겹친다는 뜻은 아닙니다. 현재 공개 배포 전이며, 운영 환경의 부하나 지연 시간은 측정하지 않았습니다.

## 로컬 실행

<details>
<summary>로컬 실행과 테스트 DB 설정</summary>

**필요 환경:** Java 21, MySQL 8.4, Node.js 22

### 개발 DB 준비

```sql
CREATE DATABASE IF NOT EXISTS labgear
  CHARACTER SET utf8mb4;
```

현재 개발 설정은 로컬 MySQL의 `root` 계정과 `DB_PASSWORD` 환경변수를 사용합니다.

### 백엔드 실행

```bash
export DB_PASSWORD='로컬 MySQL 비밀번호'
./gradlew bootRun
```

### 프론트엔드 실행

```bash
cd frontend
npm ci
npm run dev
```

- Backend: `http://localhost:8080`
- Frontend: `http://localhost:5173`

개발 환경에서는 Vite의 `/api` 프록시를 사용합니다.

### 테스트 실행

테스트는 개발 DB와 분리된 `labgear_test`를 사용합니다. 로컬 MySQL에 전용 DB와 계정을 구성해야 합니다.

```sql
CREATE DATABASE IF NOT EXISTS labgear_test
  CHARACTER SET utf8mb4;

CREATE USER IF NOT EXISTS 'labgear_test'@'localhost'
  IDENTIFIED BY '테스트용 비밀번호';

GRANT ALL PRIVILEGES ON labgear_test.*
  TO 'labgear_test'@'localhost';
```

```bash
export LABGEAR_TEST_DB_PASSWORD='테스트용 비밀번호'
./gradlew test
```

[테스트 DB 설정](src/test/resources/application.properties)

CI에서는 MySQL 테스트 컨테이너와 계정을 자동 구성합니다. 일반 회원가입 계정에는 `USER` 역할이 부여되므로, 관리자 기능을 수동 검증할 때는 별도의 `ADMIN` 계정이 필요합니다.

</details>
