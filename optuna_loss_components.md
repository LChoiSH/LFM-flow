# Optuna Loss 컴포넌트 정리

> Optuna 튜닝 파이프라인의 loss 함수 구조.
> 소스: `optimizer/xlsx_loss.py`, `optimizer/objective.py`

---

## 개요

XLSX 4-Sheet 데이터를 기반으로 **5개 독립 loss 컴포넌트**를 계산하여 가중합으로 최종 loss를 산출한다.

```
최종 loss = (S1 + S2 + S3 + S4 + Exec) / (W1 + W2 + W3 + W4 + W_exec)
```

| # | 컴포넌트 | 가중치 | 입력 시트 | 파일 |
|---|----------|--------|----------|------|
| 1 | 액션 분포 + 포지션 메트릭 | variable | Sheet 1 | `optimizer/xlsx_loss.py` |
| 2 | 포지션별 CS/골드/XP | 3.0 | Sheet 2 | `optimizer/xlsx_loss.py` |
| 3 | 골드격차 버킷별 승률 | 2.0 | Sheet 3 | `optimizer/xlsx_loss.py` |
| 4 | 포탑 파괴시간 | 2.5 | Sheet 4 | `optimizer/xlsx_loss.py` |
| 5 | 처형 페널티 | 5.0 | 시뮬레이션 | `optimizer/objective.py` |

오케스트레이터: `objective_xlsx()` (`optimizer/objective.py`)

---

## 1. Sheet 1 Loss: 액션 분포 + 포지션 메트릭

**함수**: `compute_sheet1_loss(sim_stats, targets)`

### 액션 분포 (Primary)

| 항목 | 값 |
|------|-----|
| 키 | `(5min_interval, action_type, zone)` 3-tuple |
| 공식 | `((sim_avg - target_avg) / max(target_avg, 0.5))²` |
| 개별 가중치 | `max(target.avg_per_game, 0.1)` |
| TURRET_DESTROY | 가중치 ×0.3 |
| 희소 필터 | `avg_per_game < 0.3`인 조합 스킵 |

### 포지션 메트릭 (Secondary)

각 액션 분포 항목에 대해 blue/red × 4포지션(UTILITY 제외) × 7메트릭을 비교.

**좌표 메트릭 (avg_x, avg_y):**
- 공식: `((s_x - t_x)² + (s_y - t_y)²) / MAP_SIZE²`
- 가중치: 0.5 per pair

**비좌표 메트릭 (avgK, avgD, avgA, avgHP, avgGold):**
- 공식: `((sim - target) / max(|target|, 1.0))²`
- 가중치: 0.2 per metric

---

## 2. Sheet 2 Loss: 포지션별 CS/골드/경험치

**함수**: `compute_sheet2_loss(sim_stats, targets)`
**가중치**: `3.0`

5분 구간별 포지션 경제 지표의 **delta(증가분)** MSE.

| 메트릭 | 정규화 바닥값 | 공식 |
|--------|-------------|------|
| delta CS | 5.0 | `((sim - target) / max(\|target\|, 5))²` |
| delta Gold | 200.0 | `((sim - target) / max(\|target\|, 200))²` |
| delta XP | 100.0 | `((sim - target) / max(\|target\|, 100))²` |

- **구간**: 0-5, 5-10, 10-15, 15-20, 20-25, 25-30, 30+ (7개)
- **포지션**: TOP, JUNGLE, MIDDLE, BOTTOM (4개, UTILITY 제외)
- **집계**: 모든 (포지션 × 구간 × 메트릭) 평균 MSE × 3.0
- **delta 계산**: 현재 구간 누적값 - 이전 구간 누적값

---

## 3. Sheet 3 Loss: 골드격차 버킷별 승률

**함수**: `compute_sheet3_loss(per_game_gold_data, targets)`
**가중치**: `2.0`

### 처리 흐름

```
각 게임 × 각 5분 체크포인트
  → gold_diff = blue_gold - red_gold (blue 관점)
  → gold_diff = red_gold - blue_gold (red 관점, 2x 샘플)
  → 1000G 버킷 할당 (클램핑: -5000 ~ +6000)
  → 버킷별 (승리 수 / 총 수) = sim 승률
  → target 승률과 비교
```

| 항목 | 값 |
|------|-----|
| 버킷 크기 | 1000G |
| 범위 | -5000 ~ +6000 (11개 버킷) |
| 승률 MSE | `(sim_wr - target_wr)²` |
| 버킷 가중치 | `log(target_sample_count + 1)` |
| 최소 샘플 | sim/target 모두 `min_samples=3` 미만이면 스킵 |
| 양팀 관점 | 각 게임에서 blue/red 양쪽 데이터 생성 (2x) |
| 시간 포인트 | 5min, 10min, 15min, 20min, 25min, 30min |

---

## 4. Sheet 4 Loss: 포탑 파괴시간

**함수**: `compute_sheet4_loss(sim_stats, targets)`
**가중치**: `2.5`

| 항목 | 값 |
|------|-----|
| 대상 포탑 | 개별 포탑만 (집계행 BOT_, MID_, TOP_ 제외) |
| 시간 MSE | `((sim_tick - target_sec) / MAX_GAME_TICKS)²` |
| 미파괴 페널티 | sim에서 파괴되지 않은 포탑 → `sim_tick = MAX_GAME_TICKS` (3600) |
| 포탑 가중치 | `log(target_sample_count + 1)` |
| 틱 = 초 | 1 tick = 1 second (`TICK_DURATION = 1.0`) |

### 포탑 매핑

| XLSX 포탑위치 | 시뮬레이터 타워 |
|--------------|---------------|
| TOP_OUTER | blue_top_t1, red_top_t1 |
| TOP_INNER | blue_top_t2, red_top_t2 |
| TOP_BASE | blue_top_t3, red_top_t3 |
| MID_OUTER | blue_mid_t1, red_mid_t1 |
| MID_INNER | blue_mid_t2, red_mid_t2 |
| MID_BASE | blue_mid_t3, red_mid_t3 |
| MID_NEXUS | blue/red_nexus_tower_1/2 |
| BOT_OUTER | blue_bot_t1, red_bot_t1 |
| BOT_INNER | blue_bot_t2, red_bot_t2 |
| BOT_BASE | blue_bot_t3, red_bot_t3 |

---

## 5. 처형 페널티 (Execution Penalty)

**위치**: `objective_xlsx()` 내부
**가중치**: `5.0`

| 항목 | 값 |
|------|-----|
| 정의 | 총 데스 - 총 킬 (킬 없이 발생한 사망) |
| 타겟 | 0건 |
| 공식 | `5.0 × avg_execution_count²` |
| 목적 | 시뮬레이터에서 비정상 사망(처형) 억제 |

---

## 제거/축소된 Legacy Loss

| 항목 | 변경 | 이유 |
|------|------|------|
| `blue_win_rate` (w=3.0) | **제거** | Sheet 3 골드격차 승률이 대체 |
| `avg_cspm` per position (w=3.0) | **제거** | Sheet 2 CS delta가 대체 |
| `avg_game_duration_min` | w=8.0 → **3.0** | Sheet 3/4가 간접적으로 제약 |
| TURRET_DESTROY action dist | 가중치 **×0.3** | Sheet 4 포탑 파괴시간이 대체 |
| 좌표 메트릭 (w=1.5) | **통합** | Sheet 1 포지션 메트릭으로 대체 |
| 비좌표 메트릭 (w=0.3) | **통합** | Sheet 1 포지션 메트릭으로 대체 |

---

## 시뮬레이션 데이터 수집 시점

| 수집 시점 | 데이터 | 용도 |
|----------|--------|------|
| 매 틱 | 포탑 alive→dead 전환 | Sheet 4: TowerDestroyEvent |
| 60틱 (1분) 마다 | 액션 분류 + before/after 스냅샷 | Sheet 1: action_counts, position_snapshots |
| 300틱 (5분) 마다 | CS/Gold/XP per position | Sheet 2: position_interval_snapshots |
| 300틱 (5분) 마다 | blue/red 팀 총 골드 | Sheet 3: gold_checkpoints |
| 게임 종료 후 | winner, game_duration_ticks | Sheet 3: 승패 판정 |

---

## per-component 로깅

```python
trial.set_user_attr("sheet1_loss", ...)
trial.set_user_attr("sheet2_loss", ...)
trial.set_user_attr("sheet3_loss", ...)
trial.set_user_attr("sheet4_loss", ...)
trial.set_user_attr("exec_loss", ...)
```

Optuna dashboard 또는 `study.trials_dataframe()`으로 컴포넌트별 loss 추이 확인 가능.
