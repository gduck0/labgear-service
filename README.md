# LabGear

![학과 기자재 예약 서비스 LabGear. 학생은 달력에서 예약 기간을 고르고 관리자는 대여와 반납을 기록합니다. 오른쪽에 실제 학생 예약 달력과 관리자 대여 화면이 있습니다.](docs/images/readme-overview.webp)

학생은 실습 기자재를 기간 단위로 예약하고, 관리자는 대여와 반납을 처리합니다. **개인 프로젝트**로 백엔드를 설계하고 구현했습니다.

**실행 환경** · 로컬에서 실행하며, [GitHub Actions](.github/workflows/ci.yml)에서 MySQL 통합 테스트와 화면 빌드를 검증합니다.

| 동시 요청 | 설계 선택 | 실제 MySQL에서 확인한 결과 |
| --- | --- | --- |
| 같은 기간의 예약 | 두 요청이 공유하는 **기자재 행을 잠금** | 30회 모두 `201`과 `409`가 한 건씩, 예약은 한 건 저장 |
| 같은 ID로 기자재 등록 | **DB 기본키**로 중복 차단, `persist()`로 신규 저장 | 수정 후 60회 모두 한 건만 성공하고, 성공한 요청의 이름이 DB에 남음 |

화면 크게 보기: [서비스 홈](docs/images/homepage-hero.png) / [학생 예약 달력](docs/images/student-reservation-calendar.png) / [관리자 대여 화면](docs/images/admin-rental-management.png)

## 1. 겹치는 예약은 기자재 행을 잠가 차단

- **문제:** 조회에서 겹치는 예약을 찾지 못하면 바로 저장하는 구조였습니다. 두 요청이 서로의 저장 결과를 보기 전에 조회하면 같은 기간의 예약이 두 건 생길 수 있었습니다.
- **선택:** 새 예약 행은 아직 없고, 일반적인 `UNIQUE` 제약으로 임의의 날짜 범위가 겹치는지 검사하기 어렵습니다. 그래서 두 요청이 공유하는 기자재 행을 잠금 기준으로 정했습니다. `createReservation()`은 `READ_COMMITTED` 트랜잭션에서 기자재 행에 `PESSIMISTIC_WRITE` 잠금을 건 뒤 겹침을 검사하고 저장합니다. 첫 요청이 커밋하면 다음 요청이 잠금을 얻고 먼저 저장된 예약을 확인합니다.
- **감수한 비용과 검증:** 같은 기자재라면 기간이 달라도 예약 생성 시 잠금을 순서대로 얻습니다. 테스트에서는 기간이 겹치지 않는 두 동시 요청이 모두 성공했고, 한 기자재를 잠근 동안에도 다른 기자재 예약과 잠긴 기자재의 일반 조회는 진행됐습니다.

[동시 예약 테스트](src/test/java/com/gduck0/labgear/ReservationConcurrentApiIntegrationTest.java) / [잠금 범위 테스트](src/test/java/com/gduck0/labgear/ReservationConcurrencyScopeIntegrationTest.java)

## 2. 같은 ID 등록은 기본키 제약으로 차단

- **수정 전:** 같은 ID와 서로 다른 이름으로 동시 등록하면 두 요청 모두 사전 중복 검사를 통과할 수 있었습니다. 60회 중 6회는 두 요청 모두 `201`을 받았고, 54회에서는 예외가 처리되지 않았습니다.
- **선택:** 기자재 ID는 등록 전에 지정하므로 `save()`가 `merge()` 경로를 탈 수 있었습니다. 신규 저장 의도를 명확히 하려고 `persist()`로 바꿨습니다. 중복 차단은 기본키에 맡겼고, 처음 수정 후에도 테스트에 남았던 중복 키 예외(MySQL `1062`)는 HTTP `409`로 변환했습니다.
- **검증:** `201`과 `409`가 한 건씩 나오는 것에 더해, DB에 한 행만 있고 **저장된 이름이 `201`을 받은 요청의 이름과 같은지** 확인했습니다.

[수정 전 재현 기록](https://github.com/gduck0/labgear-service/actions/runs/41377287168) / [동시 등록 테스트](src/test/java/com/gduck0/labgear/EquipmentConcurrentRegistrationIntegrationTest.java)

## 3. 이중 대여는 기자재 단위로 차단

기간이 다른 예약도 같은 실물 기자재를 동시에 대여할 수는 없습니다. 대상 예약 행만 잠그던 초기 구현은 순차 요청에서도 이중 대여를 막지 못했습니다. 대여할 때 기자재 행을 먼저 잠근 뒤 대여 중인 예약이 있는지 검사하도록 바꿨습니다. **순차·동시 이중 대여는 거부되고, 반납한 뒤에는 다음 대여가 성공**하는 것을 확인했습니다.

[대여와 반납 테스트](src/test/java/com/gduck0/labgear/ReservationRentalReturnIntegrationTest.java) / [대안 비교, 삭제와 예약의 경쟁, 검증 조건](docs/concurrency-scenarios.md)

## 기술과 검증 범위

[![LabGear CI](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml/badge.svg)](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml)

- **백엔드:** Java 21, Spring Boot 4.1.1, Spring Data JPA, Spring Security, MySQL 8.4. 세션 로그인과 학생·관리자 권한을 적용했고, 예약 현황 API는 [기간만 반환](src/test/java/com/gduck0/labgear/ReservedPeriodsIntegrationTest.java)합니다.
- **화면:** React 19, Vite 6. 학생은 달력에서 기간을 조회하고 예약합니다. 관리자는 기자재 등록, 대여와 반납을 처리합니다.

<details>
<summary>예약 정책, CI와 테스트 범위</summary>

- 학생의 예약 조회와 취소는 본인 계정으로 제한합니다. 취소된 기간은 다시 예약할 수 있고, 일찍 반납해도 원래 종료일까지는 다른 예약을 받지 않습니다.
- [GitHub Actions](.github/workflows/ci.yml)는 실제 MySQL 컨테이너를 사용해 API 통합 테스트와 프론트엔드 빌드를 실행합니다. 동시 요청은 `CountDownLatch`로 출발 시점을 맞추고 HTTP 응답과 최종 DB 상태를 함께 확인합니다.
- 출발 시점만 맞추므로 특정 DB 실행 구간의 겹침까지 강제하지는 않습니다. 공개 배포 전이며, 운영 환경의 부하와 지연은 측정하지 않았습니다.

</details>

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

대여와 반납만 확인하려면 테스트 DB 설정 후 아래 명령을 실행합니다. 테스트가 계정과 기자재, 예약을 준비하고 모의 관리자 권한으로 대여·반납 API를 호출합니다. 별도의 관리자 계정은 필요 없습니다.

```bash
./gradlew test --tests 'com.gduck0.labgear.ReservationRentalReturnIntegrationTest.adminCanRentAndReturnReservation'
```

CI에서는 MySQL 테스트 컨테이너와 계정을 자동 구성합니다. 일반 회원가입 계정에는 `USER` 역할이 부여되므로, 관리자 기능을 수동 검증할 때는 별도의 `ADMIN` 계정이 필요합니다.

</details>
