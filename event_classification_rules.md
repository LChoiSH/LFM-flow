# Event Classification Rules (매크로 이벤트 분류 규칙)

> 실제 LoL 매치 데이터에서 매크로 이벤트를 분류하는 규칙 정의.
> 소스: `backend/services/event_labeler.py`의 `_classify_event()` 메서드

---

## Game Phase (게임 페이즈)

| Phase | 시간 범위 | 특성 |
|-------|----------|------|
| EARLY | 0:00 ~ 14:00 | 라인전, 갱킹, 첫 오브젝트 |
| MID | 14:00 ~ 25:00 | 로테이션, 오브젝트 교전, 스플릿 |
| LATE | 25:00+ | 바론 견제, 대규모 교전, 넥서스 공방 |

---

## Event Types (14종)

### 사망 처리

- **사망한 플레이어는 이벤트를 생성하지 않는다** (`is_alive == false` → skip)

### 1. RECALL (우선순위 1)

- **정의**: 생존 상태에서 베이스(샘물) 안에 위치
- **조건**: `is_alive == true` AND `zone ∈ {BASE_BLUE, BASE_RED}`
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `true`

### 2. TEAMFIGHT (우선순위 2)

- **정의**: 일정 시간/공간 내에 다수 챔피언 킬이 발생하는 집단 교전에 참여
- **조건**:
  - 팀파이트 윈도우 내: 15초 이내, 4000 유닛 범위 내 2건 이상 킬, 3명 이상 참가
  - 플레이어가 팀파이트 중심에서 3000 유닛 이내
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 3. TURRET_DESTROY (우선순위 3)

- **정의**: 포탑 파괴에 관여했거나, 파괴 시점에 근처에 있던 아군
- **조건** (하나라도 해당):
  - `BUILDING_KILL` 이벤트에서 `killerId == pid` 또는 `pid ∈ assistingParticipantIds`
  - 파괴된 포탑 위치에서 **3000 유닛 이내**에 있는 공격 팀 아군
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 3-1. PLATE_DESTROY (우선순위 3)

- **정의**: 포탑 플레이트 파괴에 관여했거나, 파괴 시점에 근처에 있던 아군
- **조건**: 파괴된 플레이트의 포탑 위치에서 **3000 유닛 이내**에 있는 공격 팀 아군
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`
- **참고**: 2026 시즌부터 넥서스 제외 모든 포탑에 플레이트 존재, 14분에 만료되지 않음

### 4. LANE_SWAP (우선순위 4)

- **정의**: 리콜/사망 후 자신의 원래 라인이 아닌 다른 라인으로 복귀하는 행위
- **조건**:
  - 현재 존이 라인 존(TOP/MID/BOT) AND 자신의 담당 라인이 아님
  - 이전 프레임에서 베이스 존에 있었거나 사망 상태였음
  - 정글러가 아님
- **페이즈 제한**: EARLY
- **is_status_only**: 항상 `true`

### 5. COUNTER_GANK (우선순위 5)

- **정의**: 초반 단계에서 정글러가 상대 정글러의 갱킹을 카운터하는 행위
- **조건**:
  - 게임 페이즈가 **EARLY**
  - 플레이어의 역할이 **JUNGLE**
  - 현재 존이 라인 존(TOP/MID/BOT)
  - 상대 정글러가 4000 유닛 이내에 생존 상태로 존재
  - 킬/어시 관여가 있음
- **페이즈 제한**: EARLY만
- **is_status_only**: 항상 `false`

### 6. EFFECTIVE_GANK (우선순위 6)

- **정의**: 정글러가 라이너와 협력하여 킬이 발생한 갱킹
- **역할 제한**: 정글러만
- **조건**:
  - 킬 이벤트에서 킬/어시 관여
  - 최소 1명의 상대 라이너가 함께 데스
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 7. SOLO_FIGHT (우선순위 6)

- **정의**: 어시스트 없는 1v1 킬 또는 데스
- **조건**: 킬 이벤트에서 `assistingParticipantIds`가 비어있음
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 8. SMALL_SCALE_FIGHT (우선순위 6)

- **정의**: TEAMFIGHT와 SOLO_FIGHT가 아닌 소규모 교전 (어시스트가 있는 킬)
- **조건**: 킬 이벤트에서 `assistingParticipantIds`가 비어있지 않음
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 9. SIMPLE_GANK (우선순위 6)

- **정의**: 정글러가 갱크를 시도했으나 킬 없이 체력만 감소한 경우
- **역할 제한**: 정글러만
- **조건**: 킬 미발생, 본인 또는 상대 체력 20%↑ 감소
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 10. TRADE_DAMAGE (우선순위 6)

- **정의**: 킬 없이 상대 또는 본인 체력이 20% 이상 변화한 딜교환
- **조건**: 킬 미발생, 본인 또는 상대 체력 20%↑ 감소
- **페이즈 제한**: 없음
- **is_status_only**: 항상 `false`

### 11. SPLIT_PUSH (우선순위 7)

- **정의**: 혼자 사이드 라인을 밀어 압박하는 행위
- **조건**:
  - 게임 페이즈가 **MID 또는 LATE**
  - 탑 또는 봇 라인에 위치 (미드 라인은 해당 없음)
  - 4000 유닛 이내에 아군이 0명
  - 4000 유닛 이내에 적이 1명 이하
- **페이즈 제한**: MID, LATE만

### 11-1. SPLIT_PUSH_SUCCESS (우선순위 8)

- **정의**: 혼자 사이드 라인을 밀어 포탑 또는 플레이트를 파괴한 행위
- **조건**: 포탑/플레이트 파괴 관여 + 4000 유닛 이내 아군 0명
- **페이즈 제한**: MID, LATE만
- **is_status_only**: 항상 `false`

### 12. ROAM (우선순위 6)

- **정의**: 초반 단계에 자신의 주 라인이 아닌 다른 라인에 이동하여 킬/데스 또는 HP 20%+ 감소에 관여
- **조건**:
  - 게임 페이즈가 **EARLY**
  - 정글러가 아님
  - 현재 존이 자신의 주 라인이 아닌 라인 존
  - 킬/데스 관여가 있거나, 본인 또는 근처 적 HP 20%+ 감소
- **페이즈 제한**: EARLY만
- **is_status_only**: 항상 `false`

### (기본값)

- 위 이벤트 어디에도 해당하지 않으면 **이벤트를 생성하지 않는다**

---

## Classification Priority Table

```
우선순위  이벤트               핵심 조건                               페이즈 제한
──────────────────────────────────────────────────────────────────────────
 -       (DEAD)               사망 → 이벤트 생성 안 함                  -
 1       RECALL               베이스 존 (생존)                          -
 2       TEAMFIGHT            팀파이트 윈도우 + 중심 3000 이내          -
 3       TURRET_DESTROY       포탑 파괴 관여 + 3000유닛 내 아군         -
 3       PLATE_DESTROY        플레이트 파괴 관여 + 3000유닛 내 아군     -
 4       LANE_SWAP            베이스 복귀 후 타 라인 이동                EARLY
 5       COUNTER_GANK         정글러 + 적 정글러 근처                   EARLY
 6       ROAM                 라이너 + 타 라인 + 킬/HP 관여             EARLY
 7       EFFECTIVE_GANK       정글러 + 라이너 킬 관여                    -
 7       SOLO_FIGHT           1v1 킬 (어시스트 없음)                    -
 7       SMALL_SCALE_FIGHT    소규모 교전 (어시스트 있는 킬)              -
 7       SIMPLE_GANK          정글러 갱크 + HP 20%↓ + 킬 없음           -
 7       TRADE_DAMAGE         HP 20%↓ + 킬 없음                        -
 8       SPLIT_PUSH           사이드 라인 + 혼자 + 적 ≤1명              MID/LATE
 8       SPLIT_PUSH_SUCCESS   포탑/플레이트 파괴 + 혼자                 MID/LATE
 (없음)                       해당 사항 없으면 이벤트 미생성              -
```

---

## Teamfight Window Detection

1. 모든 `CHAMPION_KILL` 이벤트를 수집
2. 15초 이내 + 4000 유닛 이내의 킬을 클러스터링
3. **2건 이상의 킬** + **3명 이상 참가자**면 팀파이트로 판정
4. 윈도우: `min(timestamps) - 5초 ~ max(timestamps) + 5초`
5. 중심: 킬 위치의 평균 좌표

---

## is_status_only 판정 기준

- **항상 false**: TEAMFIGHT, TURRET_DESTROY, PLATE_DESTROY, COUNTER_GANK, EFFECTIVE_GANK, SOLO_FIGHT, SMALL_SCALE_FIGHT, SIMPLE_GANK, TRADE_DAMAGE, ROAM, SPLIT_PUSH_SUCCESS
- **항상 true**: RECALL, LANE_SWAP
- **조건부**: 킬/어시 관여가 있으면 `false`, 없으면 `true` (SPLIT_PUSH)

---

## Threshold Constants

| 상수명 | 값 | 설명 |
|--------|-----|------|
| NEARBY_RANGE | 4000 | 근처 챔피언 판정 범위 (유닛) |
| TEAMFIGHT_RANGE | 3000 | 팀파이트 참여 / 포탑 파괴 근처 판정 범위 |
| PHASE_EARLY_MS | 840,000ms | 초반 종료 (14:00) |
| PHASE_MID_MS | 1,500,000ms | 중반 종료 (25:00) |
| GANK_HP_DROP_THRESHOLD | 20.0% | 갱크/딜교환 HP 감소 임계값 |
| TRADE_HP_THRESHOLD | 20.0% | 딜교환 HP 변동 임계값 |
| TERM_DURATION_MS | 15,000ms | term 분할 단위 (15초) |

---

## Zone Map Reference

```
Zone                 역할 매핑        좌표 범위
──────────────────────────────────────────────
BASE_BLUE            -               (0,0)-(2000,2000)
BASE_RED             -               (12800,12800)-(14820,14881)
TOP_LANE             TOP             좌측벽+상단벽
MID_LANE             MIDDLE          대각선 (2000,2000)-(12800,12800)
BOT_LANE             BOTTOM/UTILITY  하단벽+우측벽
DRAGON_PIT           -               중심 (9866,4414) 반경 1300
BARON_PIT            -               중심 (4950,10400) 반경 1300
RIVER_TOP            -               (2800,8500)-(7800,12000)
RIVER_BOT            -               (7000,2800)-(12000,5700)
TOP_JUNGLE_BLUE      JUNGLE (아군)    (2200,5700)-(5500,10400)
BOT_JUNGLE_BLUE      JUNGLE (아군)    (2200,2000)-(7000,5700)
TOP_JUNGLE_RED       JUNGLE (적진)    (7800,8500)-(12800,12000)
BOT_JUNGLE_RED       JUNGLE (적진)    (7000,5700)-(12000,8500)
```

---

## Role-Event Availability Matrix

| Event | TOP | JUNGLE | MID | ADC | SUPPORT |
|-------|-----|--------|-----|-----|---------|
| RECALL | O | O | O | O | O |
| TEAMFIGHT | O | O | O | O | O |
| TURRET_DESTROY | O | O | O | O | O |
| PLATE_DESTROY | O | O | O | O | O |
| LANE_SWAP | O | - | O | O | O |
| COUNTER_GANK | - | **EARLY만** | - | - | - |
| EFFECTIVE_GANK | - | **전용** | - | - | - |
| SOLO_FIGHT | **주요** | O | **주요** | O | 드묾 |
| SMALL_SCALE_FIGHT | O | O | O | **주요** | **주요** |
| SIMPLE_GANK | - | **전용** | - | - | - |
| TRADE_DAMAGE | **주요** | 드묾 | **주요** | **주요** | O |
| SPLIT_PUSH | **주요** | 드묾 | 드묾 | - | - |
| ROAM | EARLY | - | EARLY | EARLY(드묾) | EARLY |

---

## Term Splitting (15초 단위 분할)

각 60초 프레임은 최대 4개의 15초 "term"으로 분할된다.

### 분할 로직

1. 프레임 구간을 15,000ms 단위로 나눈다.
2. 각 이벤트를 timestamp 기준으로 해당 term에 배치한다.
3. 주요 이벤트 직전 term은 `is_pre_event = true`로 표시된다.

### Pre-Event Mapping

```
이벤트 타입          →  직전 term 이벤트    설명
──────────────────────────────────────────────────
TURRET_DESTROY      →  SPLIT_PUSH         포탑 파괴를 위한 푸시
```

위 맵에 없는 이벤트의 직전 term은 프레임 이벤트를 그대로 유지한다.

---

## Outcome Computation (별도 단계)

이벤트 분류와 독립적으로, 각 프레임의 결과(outcome)는 결정론적으로 계산된다:

- **delta_kills/deaths/assists**: 다음 프레임과의 KDA 차이
- **delta_cs/gold**: 다음 프레임과의 CS/골드 차이
- **health_pct_before/after**: 현재/다음 프레임 HP%
- **followed_by_death**: 다음 프레임에서 death 증가
- **followed_by_recall**: 다음 프레임 이벤트가 RECALL
- **flash_burned**: 해당 프레임에서 Flash 사용
- **trigger_type**: "kda" / "hp_change" / "summoner_spell" / "positional"
