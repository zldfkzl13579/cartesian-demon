# TUI MVP 기획서

## 1. 개요

### 1.1 목적

Flutter GUI 및 부가 기능 개발에 앞서, **Dart CLI/TUI + 로컬 SQLite** 환경에서 앱의 핵심 학습 흐름(체인식 학습 · 무한 모드), 화면 전환 구조, 키보드 조작성, FSRS-7 기억 스케줄링 및 로컬 데이터 저장 안정성을 빠르고 정밀하게 검증한다.

### 1.2 핵심 검증 항목 (기초 코어)

1. **학습 흐름 완결성**: `[체인식]` Stage Chain 연속 진행과 `Round 2+` 오답 반복 루프, `[무한 모드]` `Due:New` 비율 기반 스트리밍 출제 및 수동 종료 흐름이 매끄럽게 동작하는지 검증

2. **모드별 데이터 격리**: 동일 어휘에 대해 `recallMeaning`과 `recallVocab`의 학습 이력 및 FSRS-7 기억 상태가 서로 간섭 없이 독립 추적되는지 검증

3. **기본 화면 흐름 + 글로벌 오버레이 조작 체계**: 번호 입력 화면과 방향키 조작 화면의 역할 분리 및 글로벌 `[Esc]` 오버레이 복귀 흐름 검증

4. **로컬 저장 및 시간 추상화**: 매 문항 응답 직후 영구 저장과 추상 시계(`Clock`) 주입 구조 검증

5. **FSRS-7 스케줄링 및 게이트키퍼 동작**: `fsrs-rs` 기반 기억 상태(`S`, `Sf`, `D`)·`dueAt` 갱신, `Clock` 이동에 따른 소수점 경과 일수 반영, 기한 미도래 성공 무시 및 `Again` 사이클 상한(`3회`) 검증

## 2. 사용자 직접 경험 (학습 흐름 및 조작)

### 2.1 학습 모드 (2종, 4지선다 객관식) — `[공통]`

* **`recallMeaning` (뜻 인출)**: `[품사] 대상 어휘` 제시 → 4개의 기준 언어 의미 중 정답 선택

* **`recallVocab` (어휘 인출)**: `[품사] 기준 언어 의미` 제시 → 4개의 대상 어휘 중 정답 선택

* 수동 난이도 평가 버튼 없이, 유저는 **`1`~`4` + `Enter` 선택지 입력**과 **`0` + `Enter` 모름/포기**만 수행한다. *(FSRS-7 자동 등급 판정은 `3.3절` 참조)*

### 2.2 학습 코스 (2종)

#### `[체인식 전용]` 체인식 연속 학습 (`chain`)
* **Stage Chain**: 한 세션에서 추출된 **동일한 어휘 풀(`N`개)**을 대상으로, 유저가 설정한 순서대로 1개 이상의 Stage를 연속 수행한다. *(예: `recallMeaning` → `recallVocab`, 단일 모드, `recallVocab` → `recallVocab` 등 자유 조합)*
* **Round 오답 반복 루프**:
  * **Round 1**: 선정된 전체 어휘 풀을 셔플하여 1회 출제한다.
  * **Round 2+**: 직전 Round에서 오답 또는 포기한 어휘만 모아 재셔플 후 출제한다.
  * 오답이 0개가 될 때까지 횟수 제한 없이 반복 연습하며, 모든 오답을 해소하면 해당 Stage가 종료되고 다음 Stage로 넘어간다. 모든 Stage 완료 시 세션이 자동 종료된다.

#### `[무한 모드 전용]` 무한 스트리밍 학습 (`infinite`)
* 고정된 세션 어휘 수(`N`)나 `Round 2+` 오답 반복 루프 없이, 선택한 학습 모드(`recallMeaning`, `recallVocab`, 또는 두 모드를 한 큐에 통합 출제하는 `mixed`)로 필터링된 어휘를 **1문항씩 끝없이 스트리밍 출제**한다.
* 오답·포기 시에도 `2.3절`의 하이라이트·입력 잠금 확인 후 **즉시 다음 문항으로 진행**한다.
* 자동 종료 조건이 없으며, 학습 화면에서 **`9` + `Enter`** 입력 후 종료 확인(Y/N)을 거치면 `4. 세션 종료 요약`으로 이동한다.

### 2.3 정오답 직후 비대칭 화면 전환 — `[공통]`

* **정답 시 (Fast Path)**: 정답 판정 직후 상단 인라인 피드백만 갱신하고, 별도의 확인 키 입력 없이 **즉시 다음 문제로 자동 전환**한다.

* **오답·포기 시 (Protected Path)**: 문제 화면을 그대로 유지한 상태에서 **선택지 자체에 색상 하이라이트(선택한 오답 표시 vs 실제 정답 표시)를 입혀 정지**한다.

  * 습관성 키 입력으로 피드백을 보지 못하고 넘어가는 사고를 방지하기 위해 오답 직후 입력 잠금(`mistakeDelaySec`, `4.4절` 참조)을 적용하며, 잠금 해제 후 **`Enter`를 눌러야** 다음 문제로 넘어간다.

### 2.4 조작 방식 원칙 — `[공통]`

* 오입력 방지를 위해 즉시 실행 화면은 확정 입력(`숫자 + Enter`, 나가기·종료는 `9 + Enter` 통일), 탐색·설정 화면은 방향키 조작을 사용하며, 어느 주 화면에서든 `[Esc]`로 글로벌 시스템 메뉴를 호출한다. *(상세 키 매핑 및 Y/N 확인 창은 `5.2절` 참조)*

### 2.5 세션 중단 및 재도전 정책

* **`[공통]`**: 응답 완료된 문항은 즉시 보존되므로 학습 도중 강제 종료하거나 `로비로 이동`을 선택해도 직전 완료 문항까지 유실되지 않는다. *(저장 트랜잭션은 `3.5절` 참조)* 미완료 세션의 이어하기 상태는 별도 저장하지 않으며 앱 재실행 시 항상 로비로 복귀한다.
* **`[체인식 전용]`**: 세션 완료 후 요약 화면에서 **새 세션 바로 시작** 또는 **같은 어휘 풀 재도전**을 실행할 수 있다.
* **`[무한 모드 전용]`**: 종료 후 요약 화면에서 **다시 시작** 또는 **로비로 돌아가기**를 선택한다.

## 3. 시스템 내부 동작 (비노출 로직 및 엔진)

### 3.1 모드별 식별 단위 격리 — `[공통]`

* 모든 학습 이력(`ReviewLogs`)과 FSRS-7 기억 상태(`CardStates`)는 단일 단어 ID가 아니라 **`(wordId, learningMode)` 복합 키** 단위로 완전히 독립 저장·관리된다.

* `[체인식]` Stage Chain 진행 시 각 Stage는 자신의 `learningMode`에 해당하는 상태만 독립 참조·갱신하며, `[무한 모드]`의 `mixed` 선택 시에도 DB에는 `"mixed"`가 아닌 실제 출제된 모드(`'recallMeaning'` 또는 `'recallVocab'`)를 그대로 기록한다.

### 3.2 어휘 풀 추출 및 4지선다 오답 보기 생성

*모든 어휘 조회·추출·보기 생성은 `config.json`의 활성 언어 쌍(`activeLangGroup`) 범위 내에서 수행한다.*

#### `[체인식 전용]` 세션 어휘 풀 일괄 추출
* **빈 풀 및 부족 처리**:
  * 품사(`pos`) 필터 조건을 만족하는 대상 어휘 수(`N_max`)가 `0`개이면 즉시 `4. 세션 종료 요약`(0문항 완료)으로 이동한다.
  * `0 < N_max < N`이면 임의로 축소하지 않고 어휘 부족 안내 메시지(현재 `N_max`개 / 요청 `N`개)를 표시하며 세션 시작을 차단한다.
* **추출 우선순위** *(Stage 1의 `learningMode` 및 `pos` 필터 기준, 목표 개수 `N`개)*:
  1. **1순위 — 복습 필요 (`Due`)**: `phase = 'review'`이고 `dueAt <= nowMs`인 어휘를 기한이 오래 지난 순으로 우선 추출한다.
  2. **2순위 — 미학습 (`New`)**: `CardStates` 미등록 또는 `phase = 'new'`인 어휘에서 부족분을 무작위 추출한다.
  3. **3순위 — 대기 (`Scheduled`)**: 1·2순위로도 `N`개가 채워지지 않으면 `phase = 'review'`이고 기한 미도래(`dueAt > nowMs`)인 어휘 중 `dueAt`이 가장 임박한 순으로 보충한다.

#### `[무한 모드 전용]` 실시간 스트리밍 샘플러
* **빈 풀 처리**: `pos` 필터 조건을 만족하는 대상 어휘 수(`N_max`)가 `0`개이면 즉시 `4. 세션 종료 요약`(0문항 완료)으로 이동한다.
* **후보 카드 풀 구성**:
  * **단일 모드 (`recallMeaning` / `recallVocab`)**: 필터링된 어휘당 1장 `(wordId, 해당 모드)`로 후보 풀을 구성한다.
  * **혼합 모드 (`mixed`)**: 필터링된 어휘당 2장 `(wordId, recallMeaning)`과 `(wordId, recallVocab)`을 하나의 통합 후보 풀로 구성한다. 각 카드는 자신의 `(wordId, learningMode)` `CardStates`를 기준으로 `Due` / `New` / `Scheduled`가 독립 판정된다.
* **최근 출제 쿨다운 (`wordId` 기준)**: 방금 본 어휘가 연속 출제되거나 `mixed` 모드에서 반대 방향 모드가 직후에 나와 힌트가 되는 현상을 막기 위해, 최근 출제된 `C = min(5, N_max - 1)`개의 **`wordId`**를 현재 문항 후보군에서 제외한다. *(제외 후 후보가 비면 쿨다운을 해제)*
* **매 문항 추출 우선순위**:
  1. **1순위 — `Due` / `New` 가중 확률 추출**:
     * `Due`와 `New` 후보가 모두 존재하면 `dueRatio : (1.0 - dueRatio)` 확률로 풀을 선택한다. 한쪽 풀이 비어 있으면 남은 쪽에서 `100%` 추출한다.
     * **`Due` 선택 시**: `dueAt` 오름차순(오래 연체된 순) 상위 `10`개 중 무작위 1개 추출.
     * **`New` 선택 시**: `New` 후보 전체에서 무작위 1개 추출.
  2. **2순위 — `Scheduled` 폴백**:
     * `Due`와 `New` 후보가 모두 소진(`0`개)된 경우에만 `Scheduled` 풀에서 `dueAt` 오름차순(복습 임박 순) 상위 `10`개 중 무작위 1개를 추출한다.

#### `[공통]` 4지선다 오답 보기(3개) 생성
* 정답과 동일 품사(`pos`)인 다른 어휘에서 무작위 추출하되, 동일 품사 후보가 3개 미만일 경우 활성 `langGroup` 전체 어휘 풀에서 부족분을 보충한다.
* 정답 및 실제 보기 간 화면 표시 텍스트(`meaning` 또는 `word`)가 중복되지 않도록 `Set`으로 방어한다.
* **소량 DB 대응 (`1`~`3`개 어휘)**: 전체 풀이 적어 오답 보기 3개를 채우지 못하는 경우, 부족한 슬롯은 `[비어있음]`으로 채워 항상 4개 슬롯을 구성하며 정답과 `[비어있음]` 슬롯을 포함해 매 시도마다 무작위 셔플 배치한다. *(`[비어있음]` 슬롯을 선택하면 오답 처리한다.)*

### 3.3 FSRS-7 엔진, 자동 등급 판정 및 반영 게이트키퍼 — `[공통]`

* **FSRS-7 코어 (`fsrs-rs`)**:
  * 스케줄링 엔진으로 `fsrs-rs`의 FSRS-7 순정 연속 시간 모델을 사용하며(별도 단기 스텝 `learningSteps` 미사용), 모델 파라미터와 유지율·최대 간격은 `config.json`(`4.4절`) 설정을 따른다.
  * 각 어휘·모드의 기억 상태는 장기 안정성 `S` (`stability`), 단기 안정성 `Sf` (`fastStability`), 난이도 `D` (`difficulty`, `1.0 ~ 10.0`) 3요소로 추적한다.
  * 경과 일수(`deltaDays`)는 `Clock` 기준 소수점 일수로 계산해 전달한다.
    * `deltaDays = (nowMs - lastReviewedAt) / 86_400_000.0` *(미학습 첫 응답 시 `previous_state: None`, `deltaDays = 0.0`으로 호출)*

* **응답 시간(`responseTimeMs`) 측정 및 자동 등급 매핑**:
  * `responseTimeMs`는 문제 화면 표시 시 시작해 답안 제출 시 종료하며, **`[Esc]` 글로벌 오버레이 또는 확인(Y/N) 창이 열려 있는 동안은 타이머를 일시정지**한다.
  * 문항의 `Round` 회차와 `responseTimeMs`(기준 타이머 `easyThresholdSec`는 `4.4절` 참조)로 FSRS-7 등급을 자동 산출한다.
  * *`[무한 모드 전용]`*: `Round 2+`가 없으므로 모든 문항에 `Round 1` 규칙만 적용된다 (`Easy` / `Good` / `Again`만 발생, `Hard` 미발생).

  | 조건 | 적용 코스 | 자동 판정 등급 |
  | ----- | ----- | ----- |
  | `Round 1` 정답 & 응답 시간 `<=` `easyThresholdSec` | `[공통]` | **`Easy` (`4`)** |
  | `Round 1` 정답 & 응답 시간 `>` `easyThresholdSec` | `[공통]` | **`Good` (`3`)** |
  | `Round 2` 정답 *(타이머 미적용)* | `[체인식 전용]` | **`Good` (`3`)** |
  | `Round 3+` 정답 *(타이머 미적용)* | `[체인식 전용]` | **`Hard` (`2`)** |
  | 오답 또는 포기 *(`Round` 무관)* | `[공통]` | **`Again` (`1`)** |

* **FSRS 반영 게이트키퍼 (`cycleAgainCount` 최대 3회)**:
  `[체인식]`의 `Round 2+` 반복·동일 모드 체인·직후 재도전 및 `[무한 모드]`의 `Scheduled` 선복습 구간에서 발생하는 안정성 뻥튀기와 과도한 난이도 붕괴를 방지하기 위해, 두 코스 모두 동일한 규칙으로 `CardStates` 갱신 여부(`fsrsApplied`)를 결정한다.

  | 현재 상태 & 기한 조건 | `Easy(4)` / `Good(3)` / `Hard(2)` | `Again(1)` |
  | ----- | ----- | ----- |
  | **미학습** *(`CardStates` 미등록 또는 `phase == 'new'`)* | **FSRS 반영** (`fsrsApplied = 1`, `phase = 'review'`, `cycleAgainCount = 0`) | **FSRS 반영** (`fsrsApplied = 1`, `phase = 'review'`, `cycleAgainCount = 1`) |
  | **기한 도래** *(`phase == 'review'` & `nowMs >= dueAt`)* | **FSRS 반영** (`fsrsApplied = 1`, `cycleAgainCount = 0` 리셋) | **FSRS 반영** (`fsrsApplied = 1`, `cycleAgainCount = 1`로 리셋) |
  | **기한 미도래** *(`phase == 'review'` & `nowMs < dueAt`)* | **무시** (`fsrsApplied = 0`, `CardStates` 미변경) | **`cycleAgainCount < 3`이면 반영** (`fsrsApplied = 1`, `+1`)<br>**`>= 3`이면 무시** (`fsrsApplied = 0`) |

  * `fsrsApplied = 1`이면 `fsrs-rs` 계산 결과로 `CardStates`를 갱신하고, `fsrsApplied = 0`이면 `CardStates`는 변경하지 않고 시도 이력만 `ReviewLogs`에 기록한다.

### 3.4 가상 시계 (`Clock`) — `[공통]`

* 시스템 내 모든 시간 참조(`nowMs`)는 추상 시계 객체(`Clock`)를 통해 주입받아 실제 시스템 시계와 분리한다.

### 3.5 DB 저장 트랜잭션 정책 — `[공통]`

* 매 문항 응답 직후 `ReviewLogs` `INSERT`와 (`fsrsApplied = 1`일 때의) `CardStates` `UPSERT`를 **단일 SQLite 트랜잭션**으로 원자적 커밋한다.

## 4. 데이터 규격

로컬 SQLite 단일 DB 파일과 로컬 설정 파일(`config.json`)을 사용한다. DB 테이블 3종(`4.1`~`4.3절`)은 두 코스가 완전히 공통으로 사용한다.

### 4.1 `Words` (어휘 마스터) — `[공통]`

| 컬럼명 | 타입 | 제약 | 설명 |
| ----- | ----- | ----- | ----- |
| `id` | `INTEGER` | `PRIMARY KEY` | 어휘 고유 ID |
| `langGroup` | `TEXT` | `NOT NULL` | 언어 쌍/그룹 식별자 (예: `en-ko`, `ja-ko`) |
| `word` | `TEXT` | `NOT NULL` | 학습 대상 언어의 어휘 |
| `meaning` | `TEXT` | `NOT NULL` | 대상 어휘의 기준 언어(해석 언어) 대표 의미 |
| `pos` | `TEXT` | `NOT NULL` | 품사 (`verb`, `noun`, `adj`, `adv` 등) |

### 4.2 `CardStates` (어휘·모드별 FSRS-7 상태) — `[공통]`

| 컬럼명 | 타입 | 제약 | 설명 |
| ----- | ----- | ----- | ----- |
| `wordId` | `INTEGER` | `NOT NULL, FK(Words.id)` | 어휘 ID (`(wordId, learningMode)` 복합 PK) |
| `learningMode` | `TEXT` | `NOT NULL` | 학습 모드 (`'recallMeaning'` 또는 `'recallVocab'`, 복합 PK) |
| `phase` | `TEXT` | `NOT NULL DEFAULT 'new'` | 학습 진입 여부 (`'new'`: 미학습, `'review'`: FSRS 스케줄 진입) |
| `stability` | `REAL` | `NULL` | 장기 안정성 `S` (일 단위 실수, `'new'` 상태에서는 `NULL`) |
| `fastStability` | `REAL` | `NULL` | 단기(빠른) 안정성 `Sf` (일 단위 실수, `'new'` 상태에서는 `NULL`) |
| `difficulty` | `REAL` | `NULL` | 카드 난이도 `D` (`1.0` ~ `10.0` 범위 실수, `'new'` 상태에서는 `NULL`) |
| `lastReviewedAt` | `INTEGER` | `NULL` | 직전 FSRS 반영 시각 (ms UNIX Timestamp, `'new'` 상태에서는 `NULL`) |
| `dueAt` | `INTEGER` | `NULL` | 다음 복습 예정 시각 (ms UNIX Timestamp, `'new'` 상태에서는 `NULL`) |
| `scheduledDays` | `REAL` | `NULL` | 직전 계산된 다음 복습 간격 (일 단위 실수, `'new'` 상태에서는 `NULL`) |
| `reps` | `INTEGER` | `NOT NULL DEFAULT 0` | FSRS 반영 누적 복습 횟수 |
| `lapses` | `INTEGER` | `NOT NULL DEFAULT 0` | FSRS 반영 망각(`Again`) 누적 횟수 |
| `cycleAgainCount` | `INTEGER` | `NOT NULL DEFAULT 0` | 현재 기한 사이클 내 FSRS 반영 `Again` 횟수 (`0`~`3`) |

### 4.3 `ReviewLogs` (복습 이력 로그) — `[공통]`

| 컬럼명 | 타입 | 제약 | 설명 |
| ----- | ----- | ----- | ----- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | 로그 고유 ID |
| `wordId` | `INTEGER` | `NOT NULL, FK(Words.id)` | 어휘 ID |
| `learningMode` | `TEXT` | `NOT NULL` | 학습 모드 (`'recallMeaning'` 또는 `'recallVocab'`) |
| `isCorrect` | `INTEGER` | `NOT NULL` | 정오답 여부 (`1`: 정답, `0`: 오답 또는 포기) |
| `round` | `INTEGER` | `NOT NULL DEFAULT 1` | 세션 내 출제 Round 번호 (`[체인식]` `1, 2, ...` / `[무한 모드]` 항상 `1`) |
| `responseTimeMs` | `INTEGER` | `NOT NULL` | 문제 표시 → 답안 제출 경과 시간 (ms) |
| `rating` | `INTEGER` | `NOT NULL` | FSRS-7 자동 판정 등급 (`1`: Again, `2`: Hard, `3`: Good, `4`: Easy) |
| `fsrsApplied` | `INTEGER` | `NOT NULL` | 게이트키퍼 통과 여부 (`1`: `CardStates` 반영, `0`: 무시) |
| `deltaDays` | `REAL` | `NOT NULL` | 직전 `lastReviewedAt` 대비 경과 일수 (첫 시도는 `0.0`) |
| `reviewedAt` | `INTEGER` | `NOT NULL` | 응답 시각 (ms UNIX Timestamp) |

### 4.4 `config.json` (사용자 설정)

```json
{
  "uiLanguage": "en",
  "activeLangGroup": "en-ko",
  "developerMode": false,
  "mistakeDelaySec": 1.0,
  "easyThresholdSec": 8.0,
  "desiredRetention": 0.9,
  "maximumIntervalDays": 36500.0,
  "fsrsParameters": null,
  "session": {
    "courseType": "chain",
    "posFilter": null,
    "chain": {
      "wordCount": 10,
      "stageChain": ["recallMeaning", "recallVocab"]
    },
    "infinite": {
      "learningMode": "mixed",
      "dueRatio": 0.7
    }
  }
}
```

* **`[공통]` 전역 설정**:
  * `uiLanguage` (`STRING`, 기본값 `"en"`): UI 표시 언어 (`"en"`, `"ko"` 등 지원 로케일). `activeLangGroup`과 독립 동작하며, 누락되거나 미지원 값이면 `"en"`으로 보정한다. *(UI 문자열은 키 기반 번역 테이블로 분리)*
  * `activeLangGroup` (`STRING`, 기본값 `"en-ko"`): 현재 활성 언어 쌍. 앱 로드 시 DB `Words`를 먼저 조회해 해당 값이 DB에 없으면 DB의 첫 번째 `langGroup`으로 자동 보정한다. *(DB가 비어 있으면 설정값을 그대로 유지)* `activeLangGroup` 변경 시 `session.posFilter`는 새 언어 쌍의 품사 목록으로 재검증하며 유효 품사가 남지 않으면 `null`(전체 포함)로 리셋한다.
  * `developerMode` (`BOOLEAN`, 기본값 `false`): `false`(일반 뷰)에서는 일반 학습자용 핵심 정보만 표시하고, `true`(개발자 모드)에서는 FSRS-7 내부 수치, 가상 시각 오프셋, 게이트키퍼 상태 등 개발·검증용 정보와 도구를 추가 노출한다.
  * `mistakeDelaySec` (`REAL`, 기본값 `1.0`): 오답·포기 직후 다음 진행(`Enter`) 입력이 잠기는 대기 시간(초). 파일 직접 수정 시 상한 제한은 없으며, 로드 시 `0.0` 미만 값은 `0.0`으로 보정한다.
  * `easyThresholdSec` (`REAL`, 기본값 `8.0`): `Round 1` 정답 시 `Easy(4)` 판정 기준 응답 시간 상한(초). 파일 직접 수정 시 상한 제한은 없으며 `0.1` 미만 값은 `0.1`로 보정한다.
  * `desiredRetention` (`REAL`, 기본값 `0.9`): FSRS-7 목표 기억 유지율. 로드 시 `0.0` 이하 또는 `1.0` 이상이면 기본값 `0.9`로 보정한다.
  * `maximumIntervalDays` (`REAL`, 기본값 `36500.0`): 다음 복습 간격 상한(일).
  * `fsrsParameters` (`REAL[] | null`, 기본값 `null`): 사용자 복습 로그로 최적화한 34개 FSRS-7 가중치 배열. `null`이면 `fsrs-rs` 내장 FSRS-7 기본 34개 가중치를 사용한다.
* **`session` (마지막 세션 설정 영구 저장, `2. 세션 설정`에서 변경 시 즉시 반영)**:
  * **`[공통]`** `courseType` (`STRING`, 기본값 `"chain"`): 활성 학습 코스 (`"chain"` 또는 `"infinite"`, 유효하지 않은 값이면 `"chain"`으로 보정).
  * **`[공통]`** `posFilter` (`STRING[] | null`, 기본값 `null`): 활성 `langGroup` 내에서 포함할 품사 목록. `null`이면 전체 품사 포함이며, 로드 시 활성 `langGroup`에 존재하지 않는 품사를 제외한 뒤 빈 배열이 되면 `null`로 보정한다.
  * **`[체인식 전용]`** `chain`:
    * `wordCount` (`INTEGER`, 기본값 `10`): 목표 세션 어휘 수. 파일 직접 수정 시 상한 제한은 없으며(`3.2절` 고갈 방어로 검증), `1` 미만 값은 `1`로 보정한다. *(키 누락·`null`·파싱 실패 시 `10`)*
    * `stageChain` (`STRING[]`, 기본값 `["recallMeaning", "recallVocab"]`): 연속 수행할 Stage 순서. 비어 있거나 유효하지 않은 모드가 포함되면 기본값으로 보정한다.
  * **`[무한 모드 전용]`** `infinite`:
    * `learningMode` (`STRING`, 기본값 `"mixed"`): 스트리밍 학습 모드 (`"recallMeaning"`, `"recallVocab"`, `"mixed"` 중 선택, 유효하지 않으면 `"mixed"`로 보정).
    * `dueRatio` (`REAL`, 기본값 `0.7`): `Due : New` 가중 확률 비율 (`0.0` ~ `1.0`, `New` 비율은 `1.0 - dueRatio`). 로드 시 `[0.0, 1.0]` 범위로 클램핑한다.

## 5. 화면 규격

### 5.1 화면 전환 흐름도 (4+1 구조) — `[공통]`

```mermaid
flowchart TD
    subgraph Main["주 화면 (4 Screens)"]
        Lobby["1. 로비 (허브)"]
        Setup["2. 세션 설정"]
        Study["3. 학습 화면 (Chain / Infinite)<br/>직전 정답 1줄 요약 및 오답 선택지 하이라이트"]
        Summary["4. 세션 종료 요약 & 후속 분기"]

        Lobby -->|"세션 설정 변경"| Setup
        Lobby -->|"바로 학습 시작"| Study
        Setup -->|"학습 시작"| Study
        Setup -->|"로비로 돌아가기"| Lobby
        Study -->|"체인 완료 / 무한 9+Enter(Y/N) / 0문항"| Summary
        Summary -->|"새 세션 / 다시 시작"| Study
        Summary -->|"체인: 같은 어휘 풀 재도전"| Study
        Summary -->|"9: 로비로 돌아가기"| Lobby
    end

    subgraph Overlay["+1. 글로벌 시스템 메뉴 오버레이"]
        SysMenu["+1. 글로벌 시스템 메뉴"]
        Inspector["진도 · 로그 서브 뷰 (Inspector)"]
        Tools["설정 · 검증 도구 서브 뷰 (Tools & Settings)"]
        Exit(("앱 종료"))

        SysMenu -->|"진도 · 로그 확인"| Inspector
        Inspector -.->|"Esc"| SysMenu
        SysMenu -->|"설정 · 검증 도구"| Tools
        Tools -.->|"Esc"| SysMenu
        SysMenu -->|"앱 종료 (Y/N)"| Exit
    end

    Lobby -->|"9: 앱 종료 (Y/N)"| Exit
    Main -.->|"모든 주 화면에서 Esc"| SysMenu
    SysMenu -.->|"계속하기 / Esc"| Main
    SysMenu -->|"로비로 이동 (학습 중 Y/N)"| Lobby
```

### 5.2 조작 방식 구분 및 키 규격 — `[공통]`

* **번호 + `Enter` 화면 (`1. 로비`, `3. 학습 화면`, `4. 세션 종료 요약`)**:
  * 단일 키 즉답 없이 **숫자 입력 후 `Enter`로 확정**한다. (방향키 탐색 미사용)
  * **나가기·종료 번호 통일**: 입력식 화면의 나가기·종료 액션은 모두 **`9` + `Enter`**로 통일한다.
* **방향키 조작 화면 (`2. 세션 설정`, `+1. 글로벌 시스템 메뉴 오버레이` 및 서브 뷰)**:
  * **`↑` / `↓`**: 설정 항목, 메뉴, 목록 포커스 상하 이동
  * **`←` / `→`**: 설정 값 증감·즉시 전환, 서브 뷰 탭(`어휘·모드별 진도` / `최근 시도 로그`) 및 페이지 전환
  * **`Enter`**: 포커스된 항목 실행·상세 조작 진입·확정
  * **설정 타입별 공통 조작 규칙**:
    * **선택형 (`uiLanguage`, `activeLangGroup`, `courseType`, `infinite.learningMode`)**: `←`/`→`로 이전/다음 옵션 즉시 전환·적용, 또는 포커스 상태에서 `Enter` → 선택 가능 전체 목록 펼치기(`↑`/`↓` 이동) → `Enter` 적용(`Esc` 취소).
    * **숫자형 (`wordCount`, `dueRatio`, `mistakeDelaySec`, `desiredRetention`, `easyThresholdSec`)**:
      * `←`/`→` 단위 증감 + **부드러운 연속 가속(키 홀드)**: 동일 방향키가 `200ms` 이내로 연속 입력되면 홀드 지속 시간(`t`) 기반 연속 곡선(`rate(t) = min(maxRate, 1 + k * t^2)`)과 **소수 누적기(Fractional Accumulator)**로 증감 폭을 계단감 없이 점진 가속한다. 입력이 끊기거나 반대 방향키를 누르면 즉시 `1x`로 초기화한다.
      * 포커스 상태에서 `Enter` → 숫자 직접 입력 → `Enter` 확정(`Esc` 취소, 확정 시 항목별 유효 범위로 보정).
    * **불리언 (`developerMode`)**: `←`/`→` 또는 `Enter`로 `ON` / `OFF` 즉시 전환.
* **확인 창 (Y/N)**:
  * **적용 대상**: **앱 종료**(`1. 로비`의 `9` / 글로벌 메뉴의 `앱 종료`), **학습·세션 종료 및 중단**(`3. 학습 화면` 무한 모드의 `9` / 학습 중 글로벌 메뉴의 `로비로 이동`), **설정 초기화**(`Tools & Settings`), **학습 기록 DB 초기화**(`Tools & Settings`).
  * **조작**: `←`/`→`로 `예(Y)` / `아니오(N)` 선택 후 `Enter` 확정(또는 `y`/`n` + `Enter`). 기본 포커스는 안전하게 **`아니오(N)`**에 두며 `[Esc]`는 취소(`아니오(N)`)로 동작한다.
* **공통 글로벌 키 (`Esc`)**:
  * 모든 주 화면(`1~4`)에서 글로벌 시스템 메뉴 열기 / 오버레이 및 서브 뷰에서 한 단계 복귀 *(학습 중 호출·복귀 시 현재 문항 상태 유지 및 응답 타이머 일시정지, 선택 목록 팝업·숫자 직접 입력 모드·확인 창에서는 취소)*

### 5.3 주 화면 4단계 (`1~4`)

#### 1) 로비 (허브)
* **`[공통]` 표시 정보 (일반 뷰)**: 활성 `langGroup`, 현재 선택된 학습 코스(`체인식` 또는 `무한 모드`) 및 세부 설정 요약, 활성 `langGroup`의 등록 어휘 수 및 누적 시도 건수, 모드별(`recallMeaning` / `recallVocab`) 어휘 현황(`미학습` / `복습 필요(Due)` / `대기(Scheduled)`)
* **`[공통]` 개발자 모드 ON 시 추가**: 현재 가상 시각 및 `Clock` 오프셋
* **`[공통]` 번호 조작**: `1` 바로 학습 시작 *(현재 선택된 코스로 진입)*, `2` 세션 설정 변경, `9` 앱 종료 *(Y/N 확인)*

#### 2) 세션 설정 *(변경 시 `config.json`의 `session`에 즉시 저장)*
* **`[공통]` 설정 항목**:
  * **학습 코스 (`courseType`)**: `체인식 학습 (Chain)` / `무한 모드 (Infinite)` 전환
  * **품사(`pos`) 필터 (`posFilter`)**: 현재 `activeLangGroup`에 등록된 품사별 포함/제외 토글 (기본값: 전체 포함, 최소 1개 이상 선택 유지)
* **`[체인식 전용]` 설정 항목** *(`courseType == "chain"` 시 노출)*:
  * **세션 어휘 수 (`chain.wordCount`)**: 기본 `10`개 (`1`~필터링된 대상 어휘 수 `N_max`, `1` 단위). *(현재 저장값이 `N_max`를 초과한 상태라면 경고 표시를 띄우고, `←` 입력 시 즉시 `N_max`로 맞춘다.)*
  * **Stage 체인 구성 (`chain.stageChain`)**: 프리셋(예: `recallMeaning` → `recallVocab`, 단일 모드) 또는 사용자 직접 Stage 추가/제거
* **`[무한 모드 전용]` 설정 항목** *(`courseType == "infinite"` 시 노출)*:
  * **학습 모드 (`infinite.learningMode`)**: `recallMeaning` / `recallVocab` / `mixed` 선택
  * **Due : New 비율 (`infinite.dueRatio`)**: `0.00` ~ `1.00` (`0.05` 단위, 화면에 `Due 70% : New 30%` 형태로 병기)
* **`[공통]` 하단 액션**: `학습 시작` / `로비로 돌아가기`

#### 3) 학습 화면
* **상단 바**:
  * **`[체인식 전용]`**: 현재 Stage(`Stage 1/2: recallMeaning`), 현재 `Round N`, 잔여 문항 수
  * **`[무한 모드 전용]`**: 현재 모드(`무한 모드: recallMeaning` 또는 `무한 모드: mixed (뜻 인출)`/`(어휘 인출)`), 누적 풀이 수(`완료 N문항`), 현재 출제 출처(`Due` / `New` / `Scheduled` — 개발자 모드 ON 시 표시)
  * **`[공통]` 직전 정답 문항 1줄 요약**:
    * **일반 뷰**: `✔ [단어] 정답 · N일 뒤 복습` *(1일 미만일 경우 시간/분 단위 표기)*
    * **개발자 모드 ON 시 추가**: 현재 가상 시각 및 FSRS 상세 요약
      * 반영 시 예: `✔ [단어] 정답 (2.1s → Easy) | S: 4.20d, Sf: 1.85d, D: 4.92, next: +4.2d`
      * 무시 시 예: `✔ [단어] 정답 (3.4s → Good) | [FSRS 무시: 기한 미도래]`
* **`[공통]` 문제 영역**: `[품사] 제시어` + 4지선다 보기(`[1]`~`[4]`, 부족 시 `[비어있음]`) + `[0] 모름/포기` *(무한 모드에서는 하단에 `[9] 학습 종료` 함께 표시)*
* **`[공통]` 피드백 영역**: 정오답 직후 화면 전환·하이라이트 규칙은 `2.3절`을 따른다. 오답·포기 정지 상태에서는 잠금 해제 후 하단에 `Enter` 진행 안내를 표시하며, **개발자 모드 ON 시** FSRS 반영 결과(또는 `[FSRS 무시: Again 상한 3/3]`)를 함께 표시한다.
* **번호 조작**:
  * **`[공통]`**: `1`~`4` 선택지 제출, `0` 포기, 오답 정지 잠금 해제 후 `Enter` 다음 문항 진행
  * **`[무한 모드 전용]`**: `9` 학습 종료 *(Y/N 확인 후 `4. 세션 종료 요약` 이동)*

#### 4) 세션 종료 요약 & 후속 분기
* **표시 정보**:
  * **`[체인식 전용]`**: Stage별 소요 Round 수, `Round 1` 기준 첫 시도 정답률, 총 시도 대비 정오답 요약 *(0문항인 경우 출제 어휘 없음 안내 표시)*
  * **`[무한 모드 전용]`**: 총 풀이 문항 수, 전체 정답률 및 정오답 요약 *(0문항인 경우 출제 어휘 없음 안내 표시)*
  * **`[공통]` 개발자 모드 ON 시 추가**: 자동 판정 등급 분포(`Easy` / `Good` / `Hard` / `Again`), FSRS 반영 vs 무시 건수
* **번호 조작**:
  * **`[체인식 전용]`**: `1` 새 세션 바로 시작, `2` 같은 어휘 풀 재도전, `9` 로비로 돌아가기
  * **`[무한 모드 전용]`**: `1` 무한 모드 다시 시작, `9` 로비로 돌아가기

### 5.4 글로벌 시스템 메뉴 오버레이 (`+1`, `[Esc]`)

* **메뉴 항목**:
  * **`[공통]` 진도 · 로그 서브 뷰 (`Inspector`)**: 활성 `langGroup` 기준 `어휘·모드별 진도` / `최근 시도 로그` 2개 탭으로 구성
    * **일반 뷰**: 어휘·모드별 학습 상태(`미학습` / `복습 필요(Due)` / `대기(Scheduled)`), 다음 복습 예정(`오늘`, `3일 뒤`), 누적 정답률·복습 횟수 및 최근 시도 이력 표시
    * **개발자 모드 ON 시 추가**: `CardStates`의 `S`, `Sf`, `D`, 현재 `Clock` 기준 실시간 회상 확률 `R(t)`, `lapses`, `cycleAgainCount` 및 `ReviewLogs`의 `fsrsApplied`·`deltaDays` 상세 표시
  * **`[공통]` 설정 · 검증 도구 서브 뷰 (`Tools & Settings`)** *(설정 변경 시 `config.json` 즉시 반영)*:
    * **UI 언어 (`uiLanguage`)**: 지원 언어(`en`, `ko`) 선택 및 화면 텍스트 즉시 전환
    * **활성 언어 쌍 (`activeLangGroup`)**: DB에 등록된 `langGroup` 목록 선택 *(2종류 이상일 때 전환 가능, 보정 규칙은 `4.4절` 참조)*
    * **개발자 모드 (`developerMode`)**: 일반 뷰 / 개발자 모드 토글
    * **오답 입력 잠금 시간 (`mistakeDelaySec`)**: `0.0s` ~ `2.0s` (`0.1s` 단위) 조절
    * **목표 기억 유지율 (`desiredRetention`)**: `0.80` ~ `0.95` (`0.01` 단위) 조절
    * **설정 초기화**: *(Y/N 확인)* `config.json`의 모든 설정을 `4.4절` 기본값으로 복원 *(복원 후 `activeLangGroup`은 DB 보정 규칙 적용)*
    * **학습 기록 DB 초기화**: *(Y/N 확인)* `ReviewLogs` 및 `CardStates` 전체 삭제 초기화
    * *(개발자 모드 ON 시 노출)* **가상 시간 이동 (`Clock`)**: `+10분`, `+1시간`, `+1일`, `+7일`, 시간 오프셋 초기화
    * *(개발자 모드 ON 시 노출)* **Easy 판정 기준 시간 (`easyThresholdSec`)**: `0.5s` ~ `30.0s` (`0.1s` 단위) 조절
  * **`[공통]` 로비로 이동**: *(로비 외 화면일 때 활성화, 학습 중 실행 시 Y/N 확인)* 현재 세션을 중단하고 로비로 이동
  * **`[공통]` 앱 종료**: *(Y/N 확인)* 프로그램 종료

## 6. 초기 실행, 런타임 안전장치 및 검증 기준

* **로컬 오프라인 단독 구동**: 외부 네트워크 연결 없이 로컬 SQLite DB와 `config.json`만으로 독립 실행된다.
* **최초 실행 자동 초기화**: 실행 시 DB 파일이 없으면 빈 테이블 스키마만 자동 생성하며(시드 어휘 자동 생성 없음), `config.json`이 없으면 기본값으로 자동 생성한다.
* **터미널 상태 복원 안전장치**: raw mode(`echoMode`/`lineMode` 비활성 및 커서 숨김) 사용 시 정상 종료·`Ctrl+C`·예외 발생 모든 경로에서 `try / finally` 및 시그널 핸들러로 터미널 입력 상태와 커서를 반드시 복원한다.
* **필수 단위 테스트 대상**:
  1. `fsrs-rs` 연동 및 `Clock` 기반 소수점 경과 일수(`deltaDays`) 전달 검증
  2. 게이트키퍼 경계값 검증(`CardStates` 미등록/`phase == 'new'` 첫 응답, `nowMs == dueAt` 기한 도래 리셋, 기한 미도래 성공 무시, `Again` 3회 반영 후 4회차 무시)
  3. `(wordId, learningMode)` 복합 키 상태 격리 검증
  4. `[무한 모드]` 샘플러 검증(`dueRatio` `0.0`/`1.0`/중간값 분기, 한쪽 풀 소진 시 폴백, `Due`·`New` 소진 시 `Scheduled` 전환, `mixed` 통합 풀 및 `wordId` 기준 쿨다운 동작)
  5. 소량/빈 DB 대응 검증(`0`개 시 결과창 직행, `1`~`3`개 시 `[비어있음]` 슬롯 채움 및 셔플)
