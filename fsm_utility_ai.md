# FSM / Utility AI 시스템 (구현 참조)

> 시뮬레이터의 AI 의사결정과 행동 실행 시스템.
> 소스: `config.py`, `ai/`, `engine/`
>
> **주의**: 이 문서는 현재 구현 상태를 기록한 것이다. 설계 문서(`roll_simulation_outline.md`, `discussion_*.md`)의 결정 사항과 충돌하는 부분은 설계 문서가 우선한다.

---

## 시스템 아키텍처

```
[Context 수집] -> [Macro Action 평가 (Utility AI, 매 평가 주기)]
                          |
                   가장 높은 점수 선택
                          |
               [Macro -> Micro 변환 (translate_macro_to_fsm)]
                          |
               [FSM State Machine 실행]
                          |
            이동 / 공격 / 파밍 / 귀환 / 사망
```

- **Macro Layer (Utility AI)**: 고수준 전략 액션을 Context 기반으로 평가
- **Micro Layer (FSM)**: 선택된 Macro를 FSM 상태로 실행
- **Weights Layer**: 역할별 파라미터 튜닝 (Optuna로 최적화)
- **Context Layer**: 게임 상태 기반 피처 추출

---

## 1. 챔피언 스탯 (구현 기준)

> **설계와의 차이**: 설계 문서의 Status 체계(hp, moveSpeed, baseDamage, evasionRate, damagePower, ccChance, ccDuration, spreadDecay)와 구현의 스탯 체계가 다르다. 설계 문서의 Status 파라미터가 최종 설계이며, 아래는 현재 구현에서 사용 중인 스탯이다.

### 구현 스탯 필드

| Field | Type | Description |
|-------|------|-------------|
| `name` | str | 챔피언 이름 |
| `role` | Role | 역할군 (TANK, BRUISER, DEALER, ASSASSIN, SUPPORT_ROLE) |
| `base_hp` | float | 레벨 1 기본 체력 (580 ~ 665) |
| `growth_hp` | float | 레벨당 체력 성장치 (92 ~ 111) |
| `base_ad` | float | 레벨 1 기본 공격력 (47 ~ 69) |
| `growth_ad` | float | 레벨당 공격력 성장치 (2.2 ~ 4.15) |
| `attack_speed` | float | 초당 공격 횟수 (0.625 ~ 0.736) |
| `attack_range` | float | 사거리 (125 ~ 650) |
| `movement_speed` | float | 틱당 이동 속도 (325 ~ 350) |

### 레벨별 스탯 계산

```
hp_at_level(level) = base_hp + growth_hp * (level - 1)
ad_at_level(level) = base_ad + growth_ad * (level - 1)
```

### 등록된 챔피언 (13종)

| Champion | Role | Base HP | Growth HP | Base AD | Growth AD | AS | Range | MS |
|----------|------|---------|-----------|---------|-----------|----|-------|----|
| Ornn | TANK | 660 | 109 | 69 | 3.5 | 0.625 | 175 | 335 |
| Malphite | TANK | 665 | 104 | 62 | 4.0 | 0.736 | 125 | 335 |
| Renekton | BRUISER | 660 | 111 | 69 | 4.15 | 0.665 | 125 | 345 |
| LeeSin | BRUISER | 645 | 108 | 66 | 3.7 | 0.651 | 125 | 345 |
| Ashe | DEALER | 610 | 101 | 59 | 3.5 | 0.658 | 600 | 325 |
| Jinx | DEALER | 630 | 105 | 59 | 3.25 | 0.625 | 525 | 325 |
| Caitlyn | DEALER | 580 | 107 | 62 | 3.8 | 0.681 | 650 | 325 |
| Talon | ASSASSIN | 658 | 109 | 68 | 3.1 | 0.625 | 125 | 335 |
| Zed | ASSASSIN | 654 | 99 | 63 | 3.4 | 0.651 | 125 | 345 |
| KhaZix | ASSASSIN | 643 | 99 | 60 | 3.1 | 0.668 | 125 | 350 |
| Leona | SUPPORT | 646 | 109 | 60 | 3.0 | 0.625 | 125 | 335 |
| Thresh | SUPPORT | 600 | 106 | 56 | 2.2 | 0.625 | 450 | 330 |
| Lulu | SUPPORT | 595 | 92 | 47 | 2.6 | 0.625 | 550 | 330 |

### 포지션별 챔피언 풀

| 포지션 | 후보 |
|--------|------|
| TOP | Ornn, Malphite, Renekton |
| MID | Talon, Zed, Malphite |
| ADC | Ashe, Jinx, Caitlyn |
| JUNGLE | LeeSin, KhaZix, Renekton |
| SUPPORT | Leona, Thresh, Lulu |

> **설계와의 차이**: 설계 문서에서 Support는 5번째 챔피언으로서 직접 시뮬레이션에 참여하지만, 현재 구현에서는 ADC에 대한 보정값(DR 보너스, 반격 데미지)으로 추상화되어 있다. 설계 결정을 따른다.

---

## 2. Micro Action (FSM 기반 실행 레이어)

### FSM States (6개)

| State | Description | 전환 조건 |
|-------|-------------|----------|
| `IDLE` | 대기 상태, 다음 매크로 평가 대기 | 매크로 액션 결정 시 전환 |
| `MOVING` | 목표 좌표로 이동 중 | 도착 시 or 적 감지 시 전환 |
| `ATTACKING_MINION` | 미니언/정글몹 공격 (파밍) | 적 접근 시 ATTACKING_CHAMPION으로 |
| `ATTACKING_CHAMPION` | 적 챔피언과 교전 | 적 사망/HP 임계값 도달 시 전환 |
| `RECALLING` | 귀환 채널링 (8틱) | 완료 시 스폰 복귀, 피격 시 중단 |
| `DEAD` | 사망 상태, 부활 타이머 카운트다운 | 타이머 만료 시 IDLE로 부활 |

> **설계와의 차이**: 설계 문서에서는 Auto Action(공격, 파밍, 지원)이 동시에 발동하는 모델이지만, FSM 구현은 한 번에 하나의 상태만 가진다. 설계의 동시 발동 원칙이 우선이며, FSM은 이를 근사하는 구현이다.

### Macro → Micro 변환 테이블

| Macro Action | 초기 FSM State | 이동 로직 | 전투 로직 |
|-------------|---------------|----------|----------|
| FARM_SAFE | MOVING → ATTACKING_MINION | 전선 85% + 아군 타워 15% | 없음 |
| PUSH_LANE | MOVING → ATTACKING_MINION | 전선 40% + 적 타워 60% | 없음 |
| TRADE | MOVING → ATTACKING_CHAMPION | 라인 상대 위치로 이동 | 7틱 제한 교전 |
| ALL_IN | MOVING → ATTACKING_CHAMPION | 가장 가까운 적으로 이동 | HP 28.3% 이하 시 이탈, 16틱 쿨다운 |
| RETREAT | MOVING → IDLE | 가장 가까운 아군 타워로 이동 | 없음 |
| BASE | RECALLING | 없음 (채널링) | 8틱 채널, 완료 시 풀힐 |
| JUNGLE_CLEAR | MOVING → ATTACKING_MINION | 가장 가까운 아군 캠프 | DPS × 4.2배 |
| GANK_TOP/MID/BOT | MOVING → ATTACKING_CHAMPION | 적 라이너 위치 | 일반 전투 |
| TAKE_OBJECTIVE | MOVING → ATTACKING_MINION | 드래곤/바론 위치 | DPS × 4.2배 |
| ROAM | MOVING → ATTACKING_CHAMPION | 가장 가까운 다른 라인 적 | 일반 전투 |
| JOIN_TEAMFIGHT | MOVING → ATTACKING_CHAMPION | 팀파이트 중심 or 가장 가까운 적 | 일반 전투 |

---

## 3. Macro Action (Utility AI 전략 레이어)

Utility AI가 평가 주기마다 Context 기반으로 각 액션의 점수를 계산하며, 가장 높은 점수의 액션이 선택된다.

### Action Tags

| Tag | Description | 해당 액션 |
|-----|-------------|----------|
| `AGGRESSIVE` | 공격적 행동 | TRADE, ALL_IN, GANK, JOIN_TEAMFIGHT |
| `DEFENSIVE` | 방어적 행동 | FARM_SAFE, RETREAT, BASE |
| `TEAMPLAY` | 협력적 행동 | ROAM, JOIN_TEAMFIGHT, GANK, TAKE_OBJECTIVE |
| `FARMING` | 자원 수집 | FARM_SAFE, PUSH_LANE, JUNGLE_CLEAR |
| `ROAMING` | 맵 이동 | ROAM |

### Context (의사결정 입력)

| Field | Type | Description |
|-------|------|-------------|
| `hp_ratio` | float | 현재 HP / 최대 HP (0.0 ~ 1.0) |
| `nearest_enemy` | Agent? | 가장 가까운 시야 내 적 |
| `nearest_enemy_distance` | float | 가장 가까운 적과의 거리 |
| `enemies_in_vision` | int | 시야 내 적 수 |
| `allies_nearby` | int | 1500 유닛 내 아군 수 |
| `is_under_own_tower` | bool | 아군 타워 범위 내 여부 |
| `is_under_enemy_tower` | bool | 적 타워 범위 내 여부 |
| `level_difference` | int | 가장 가까운 적 대비 레벨 차이 |
| `teamfight_active` | bool | 팀파이트 감지 여부 |
| `game_time_minutes` | float | 경과 게임 시간 (분) |
| `jungle_camps_alive` | int | 남은 아군 정글 캠프 수 |
| `avg_ally_hp` | float | 아군 평균 HP 비율 |
| `avg_visible_enemy_hp` | float | 시야 내 적 평균 HP 비율 |
| `min_visible_enemy_hp` | float | 시야 내 가장 약한 적 HP 비율 |
| `enemy_dead_count` | int | 사망한 적 수 |

---

## 4. 역할별 가중치 구조

가중치는 `config.py`의 `WEIGHTS` 딕셔너리에 역할(Role)별로 정의된다.

### 역할별 `base` 점수 비교

| Action | TANK | BRUISER | DEALER | ASSASSIN |
|--------|------|---------|--------|----------|
| FARM_SAFE | 0.785 | 0.52 | 0.39 | 0.08 |
| PUSH_LANE | 0.10 | 0.45 | 0.61 | 0.33 |
| TRADE | 0.09 | 0.61 | 0.31 | 0.55 |
| ALL_IN | 0.24 | 0.51 | 0.30 | 0.51 |
| RETREAT | 0.69 | 0.39 | 0.56 | 0.29 |
| BASE | 0.53 | 0.47 | 0.50 | 0.47 |
| ROAM | 0.13 | 0.48 | 0.20 | 0.70 |
| JOIN_TEAMFIGHT | 0.75 | 0.67 | 0.52 | 0.21 |

### 개별 액션 점수 계산

각 액션별 상세 파라미터와 점수 계산 로직은 아래와 같다. 모든 점수는 `base + 보너스 - 패널티` 구조를 따른다.

#### FARM_SAFE (안전 파밍)

Tags: FARMING, DEFENSIVE

```
score = base
      + hp_ratio * ctx.hp_ratio
      + safety * (1 if under_own_tower)
      + no_enemies * (1 if enemies_in_vision == 0)
      + early_game * (1 if early phase)
      - enemy_nearby_penalty * (1 if enemies close)
      - enemy_jgl_proximity * (1 if enemy jungler nearby)
```

#### ALL_IN (올인)

Tags: AGGRESSIVE

특수 규칙:
- **Power Shift**: 레벨 우위 1당 적 유효 HP 10% 감소
- **쿨다운**: 올인 시도 후 16틱 쿨다운
- **HP 임계값**: HP 47.2% 미만 시 점수 × 0.2 배율

#### RETREAT (후퇴)

Tags: DEFENSIVE

특수 규칙:
- 2레벨 이상 뒤처지고 적 시야 내: 레벨당 +0.12

#### JOIN_TEAMFIGHT (팀파이트 합류)

Tags: TEAMPLAY, AGGRESSIVE

특수 규칙:
- 오브젝트(드래곤/바론) 생존 시 비초반 페이즈에서 +0.928 보너스

---

## 5. 전투 세부 메카닉 (구현 기준)

> **설계와의 차이**: 설계 문서는 B안(감쇠+회복) 데미지 모델을 채택했지만, 현재 구현은 DPS 기반 모델을 사용한다. 설계 결정이 우선이다.

| 메카닉 | 구현 설명 |
|--------|----------|
| **Auto-Attack DPS** | `champion.ad * champion.attack_speed * gold_power_multiplier()` |
| **데미지 감소** | 기본 감소 + 골드 스케일링 + 탱커 보너스 (최대 75%) |
| **스킬 데미지** | 역할별 배율: 2.35x ~ 3.13x |
| **미니언 어그로** | 적 챔피언 공격 시 28.62 DPS × 3틱 |
| **ADC+서포터 보복** | 공격자에게 25.29 데미지 반사 |
| **ADC 카이팅** | 근접 위협 접근 시 `apply_kiting()` 적용 |

### 포션 시스템

| 항목 | 값 |
|------|-----|
| 전투 중 사용 임계 | HP ≤ 50% |
| 파밍 중 사용 임계 | HP ≤ 60% |
| 지속 시간 | 15틱 |
| 총 회복량 | 155.35 HP |
| 최대 보유량 | 3개/게임 |

---

## 6. 정글러 전용 가중치

정글러는 별도 테이블로 JUNGLE_CLEAR, GANK, TAKE_OBJECTIVE 점수를 산출한다.

### JUNGLE_CLEAR

| Parameter | 값 |
|-----------|-----|
| base | 0.336 |
| camps_available | 0.7 |
| hp_ratio | 0.15 |
| early_game | 0.15 |

### GANK (TOP/MID/BOT 공통)

| Parameter | 값 |
|-----------|-----|
| base | 0.39 |
| enemy_low_hp | 0.4 |
| my_hp | 0.25 |
| distance_penalty | -0.25 (8000 유닛당) |
| mid_game | 0.15 |
| ally_laner_hp | 0.2 |

### TAKE_OBJECTIVE

| Parameter | 값 |
|-----------|-----|
| base | 0.055 |
| hp_high | 0.3 |
| allies_nearby | 0.3 |
| no_enemies_near | 0.3 |
| enemy_dead_count | 0.25 × count |
