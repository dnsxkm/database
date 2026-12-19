# RIFT DATA — LCK 경기 기록 및 선수 통계 관리 서비스

데이터베이스응용 7조 팀 프로젝트 (5명, 2026-10-29 ~ 2026-11-24)

- **팀 저장소 (코드)**: [lol-db/lol-db-backend](https://github.com/lol-db/lol-db-backend)
- 이 폴더에는 프로젝트 요약과 제가 맡은 부분만 정리했습니다. 코드는 팀 저장소에서 관리합니다.

## 무엇을 만들었나

공개 원천 CSV(Oracle's Elixir)를 정규화된 테이블로 옮기고, 웹에서 일정·순위·팀·선수·챔피언 통계를 조회하고 비교하는 서비스입니다. 모든 화면이 같은 계산 기준(세트 평점, POG, 포지션 내 백분위와 등급)을 씁니다.

| 항목 | 내용 |
|---|---|
| 데이터 범위 | 2026 LCK 정규 시즌과 플레이오프 (LCK Cup·CL·국제대회 제외) |
| 데이터베이스 | MySQL 8.0, InnoDB, utf8mb4 |
| 백엔드 | Spring Boot 4.1.2, Java 21, Spring Data JPA, 조회 API 21개 |
| 적재 | 사전 검증 → 적재 → 재계산을 한 트랜잭션으로 처리하는 배치 |
| 배포·CI | GCP VM + Docker Compose, GitHub Actions |

## 설계 절차와 수업 내용

| 단계 | 수업 | 산출물 |
|---|---|---|
| 업무 분석 | 5장 | 업무 기능도, 단위 업무 기술서, 업무 흐름도(DFD), 업무 문서 리스트 |
| 개념·논리 설계 | 6장~ | 개념·논리 ERD, 정규화, 용어 사전, 도메인 정의서 |
| 물리 설계·구축 | 후반부 | DDL, 제약조건·인덱스, 테이블 기술서, 응용프로그램 + DB 통합 |

## 내가 맡은 부분

### 1. 업무 분석 문서

업무 기능도, 단위 업무 기술서(2차 기능 28개), 업무 문서 리스트를 작성했고, 업무 흐름도는 팀원과 함께 만들었습니다.
2차 기능 28개 중 구현 19개, 부분 구현 1개, 미구현 8개입니다(회원 인증·관리자 웹 화면 등은 설계 범위).

<details>
<summary>업무 기능도 보기</summary>

![업무 기능도](업무기능도.png)

</details>

<details>
<summary>업무 흐름도 (DFD 0~3계층, 7장) 보기</summary>

![제0계층 배경도](업무흐름도/DFD_1_0계층_배경도.png)
![제1계층 공개 조회](업무흐름도/DFD_2_1계층_공개조회.png)
![제1계층 데이터 준비](업무흐름도/DFD_3_1계층_데이터준비.png)
![제2계층 경기·홈·순위·팀](업무흐름도/DFD_4_2계층_경기홈순위팀.png)
![제2계층 선수·챔피언·공통](업무흐름도/DFD_5_2계층_선수챔피언공통.png)
![제2계층 CSV 적재·재계산](업무흐름도/DFD_6_2계층_CSV적재재계산.png)
![제3계층 CSV 검증·적재](업무흐름도/DFD_7_3계층_CSV검증적재.png)

</details>

### 2. 백엔드

| PR | 내용 |
|---|---|
| [#1](https://github.com/lol-db/lol-db-backend/pull/1) | Spring Boot 초기 구성과 CI, 물리 설계서를 옮긴 테이블 10개의 DDL과 JPA 엔티티, 로컬용 Docker MySQL |
| [#15](https://github.com/lol-db/lol-db-backend/pull/15) | 팀 목록·정규 시즌 순위표·팀 상세 API |
| [#17](https://github.com/lol-db/lol-db-backend/pull/17) | 순위표 동률 시 승자승 반영 (세 팀 이상 동률, 순환 동률 포함) |
| [#19](https://github.com/lol-db/lol-db-backend/pull/19) | 팀 상세: 로스터 선수별 평점·KDA·대표 챔피언, 팀 지표의 리그 내 순위 |
| [#21](https://github.com/lol-db/lol-db-backend/pull/21) | API 명세에 맞춰 응답 형식 정리, 시즌 메타·통합 검색·지표 리더 API 추가 |
| [#53](https://github.com/lol-db/lol-db-backend/pull/53) | 지표 리더 DPM·VSPM 계산을 선수 API와 같은 세트별 평균으로 수정 (열려 있음) |

### 3. 응용프로그램 + DB 통합 파일

MySQL DB와 같은 테이블·제약·데이터를 담은 SQLite 단일 파일과, 설치 없이 실행할 수 있는 프로그램 묶음을 만들었습니다. 용량이 커서 저장소에는 넣지 않았습니다.

## 데이터베이스 구조

```
stage ─┐
       ├─< lck_match ─< match_set ─< team_set ─┬─< player_set >─ champion
team ──┤                                │      └─< ban >──────── champion
       ├─────────────────────────< (team_id)
       └─< player ─< player_season
                └──< player_set
```

| 테이블 | 논리명 | 행 수 | 내용 |
|---|---|---:|---|
| `team` | 팀 | 10 | 팀 코드 |
| `player` | 선수 | 65 | 닉네임, 소속 팀, 주포지션 |
| `champion` | 챔피언 | 120 | 이름 |
| `stage` | 스테이지 | 4 | 정규 라운드·플레이오프 구분 |
| `lck_match` | 경기 | 148 | 두 팀의 시리즈, 일시 |
| `match_set` | 세트 | 377 | 세트 번호, 패치, 경기 시간 |
| `team_set` | 팀세트기록 | 754 | 진영, 승패, 오브젝트 |
| `player_set` | 선수세트지표 | 3,770 | 선수별 세트 기록, 시간대별 지표 |
| `ban` | 밴 | 3,770 | 밴 순서와 챔피언 |
| `player_season` | 선수시즌지표 | 65 | 시즌 점수·등급·포지션 내 순위 |

컬럼 120개, 기본키 10, UNIQUE 13, 외래키 13, CHECK 5, 인덱스 35개. 전체 DDL은 [schema.sql](https://github.com/lol-db/lol-db-backend/blob/main/src/main/resources/db/schema.sql)에 있습니다.

## 수업 개념이 적용된 곳

| 개념 | 적용 |
|---|---|
| 대리키와 업무 식별자 | PK는 모두 `BIGINT` 대리키, 원래 식별 조합은 UNIQUE로 보장. 예: `match_set (match_id, set_number)` |
| 참조무결성 정책 | 경기를 지우면 세트·기록도 함께 삭제(`CASCADE`), 기록이 있는 팀·선수·챔피언은 삭제 제한(`RESTRICT`) |
| 업무규칙 → CHECK | 한 경기의 두 팀은 서로 다름, 세트 번호와 밴 순서는 1~5, 점수는 100 이하 |
| 유도속성 | 순위표는 저장하지 않고 조회할 때 계산. 세트 점수·시즌 지표는 적재 후 배치로 계산해 저장 |
| 반정규화 | 10·15·20·25분 지표 24개를 별도 테이블 대신 `player_set` 컬럼으로 합침 |
| 예약어 회피 | `MATCH`, `SET`, `ORDER` → `lck_match`, `match_set`, `stage_order` |
