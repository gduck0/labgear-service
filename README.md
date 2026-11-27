# LabGear

학생이 학과 기자재를 예약하고 관리자가 대여와 반납을 처리하는 웹 서비스입니다. Java와 Spring Boot로 만든 개인 프로젝트이며, 공개 배포는 하지 않았습니다.

[![LabGear CI](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml/badge.svg)](https://github.com/gduck0/labgear-service/actions/workflows/ci.yml)

## 같은 기자재에 요청이 겹치면

| 상황 | 선택한 방법 | 확인한 결과 |
| --- | --- | --- |
| 같은 기자재를 겹치는 기간에 동시 예약 | 기자재 행을 `PESSIMISTIC_WRITE`로 잠그고 `READ_COMMITTED` 트랜잭션에서 조회와 저장을 처리 | MySQL에서 30회 반복. 매번 `201`과 `409`가 한 건씩 반환됐고 예약은 한 건만 남음 |
| 두 관리자가 같은 ID로 기자재를 등록 | `persist()`로 신규 저장을 요청하고 DB 기본키 충돌은 `409`로 처리 | 수정 후 60회 모두 한 요청만 성공. 성공한 요청의 데이터만 DB에 유지 |
| 예약 기간이 달라도 실물 기자재를 동시에 대여할 수 없음 | 기자재 행을 잠근 뒤 대여 중인 예약이 있는지 조회 | 순차·동시 이중 대여 차단과 반납 후 다음 대여 성공 확인 |

예약은 이미 저장된 여러 행의 **기간이 겹치는지** 확인해야 해서, 두 요청이 공유하는 기자재 행을 잠갔습니다. 같은 기자재라면 날짜가 겹치지 않아도 예약 생성은 순서대로 처리됩니다. 반면 기자재 ID는 DB 기본키가 유일성을 보장하므로 별도 잠금을 추가하지 않았습니다.

[재현 과정과 설계 대안](docs/concurrency-scenarios.md) / [동시 예약 테스트](src/test/java/com/gduck0/labgear/ReservationConcurrentApiIntegrationTest.java) / [동시 등록 테스트](src/test/java/com/gduck0/labgear/EquipmentConcurrentRegistrationIntegrationTest.java)

## 서비스 화면

학생은 기자재를 찾아 기간을 예약하고 취소할 수 있습니다. 관리자는 기자재를 등록하고 대여와 반납을 기록합니다.

<table>
  <thead>
    <tr><th>학생 — 예약 기간 선택</th><th>관리자 — 대여·반납 관리</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top"><img src="docs/images/student-reservation-calendar.png" alt="학생이 기자재 예약 시작일과 종료일을 달력에서 선택하는 화면" width="300"></td>
      <td align="center" valign="top"><img src="docs/images/admin-rental-management.png" alt="관리자 화면에서 대여 중 및 반납 완료 예약을 확인하는 모습" width="650"></td>
    </tr>
  </tbody>
</table>

<sub>테스트 데이터로 촬영했으며 계정 정보는 가렸습니다.</sub>

저장된 예약은 취소하거나 반납한 뒤에도 이력에 남습니다. 취소된 기간은 다시 예약할 수 있고, 반납 완료 이력은 기간 중복 검사에 남습니다.

## 기술과 검증

- **구성:** Java 21, Spring Boot, Spring Data JPA, Spring Security, MySQL 8.4, React
- **테스트:** JUnit 5와 MockMvc에서 실제 MySQL을 연결해 API 응답과 저장 결과를 함께 검사합니다.
- **CI:** [GitHub Actions](.github/workflows/ci.yml)에서 백엔드 테스트와 프론트엔드 빌드를 실행합니다. 동시 요청 테스트는 모든 요청의 실행 순서를 강제하지 않습니다. 운영 부하와 실제 사용자 환경은 검증하지 않았습니다.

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
