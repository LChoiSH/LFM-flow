# 논의: Cast 용어 폐기 및 Combat Effect 재정의

> 기존 Cast 개념을 어떻게 재정의할 것인가?

---

## 배경

초기 설계에서 Cast는 Damage, CC, Heal 등을 묶는 분류 용어로 사용되었다.
그러나 논의 과정에서 Cast라는 용어 자체에 문제가 있다는 의견이 나왔다.

---

## 문제점

### 1. Cast의 정체가 불분명했다

Cast가 문서 안에서 두 가지 레벨로 혼용되고 있었다.

- 효과 타입의 **분류 체계** 자체를 Cast라고 부르는 경우 (상위 개념)
- Damage, CC 등 **개별 효과 타입 하나하나**를 Cast라고 부르는 경우 (하위 항목)

이로 인해 "Cast가 행동인가? 효과인가? 카테고리인가?"가 불명확했다.

### 2. Action과의 관계가 모호했다

기존 정의에서 Cast는 Basic Action의 한 종류처럼 보였다.
그러나 공격을 Auto Action으로 분리한 이후, Cast가 Action 체계 어디에 위치하는지 애매해졌다.

### 3. 스킬 추상화 방향과 충돌

개별 스킬을 구현하지 않고 전투 효과 프로필로 추상화하기로 한 이상,
"Cast"라는 능동적 행위를 암시하는 용어는 적절하지 않다.

---

## 결론: Cast 폐기, Combat Effect로 대체

### 합의 사항

- **Cast라는 용어를 제거**한다.
- Damage, CC, Heal 등은 **Combat Effect (전투 부가 효과)**로 재정의한다.
- Combat Effect는 독립된 Action이 아니라, **Combat 중 특정 확률로 발생하는 부가 효과**이다.

### 핵심 정의

> **Combat Effect**: Champion이 Combat 상태에서 공격(Auto Action)을 수행할 때, 특정 확률로 함께 발생하는 부가 효과.

### 변경 전후 비교

| 항목 | 변경 전 (Cast) | 변경 후 (Combat Effect) |
|------|---------------|----------------------|
| 성격 | Action의 한 종류 또는 효과 카테고리 (모호) | Combat 중 확률적으로 발생하는 부가 효과 (명확) |
| 발동 방식 | 불명확 | 공격 시 확률 기반 자동 발동 |
| 챔피언과의 관계 | 스킬셋의 추상화 | 전투 효과 프로필의 구성 요소 |

---

## 효과 시스템 구조 (확정)

기존 Combat Effect를 **Combat Effect / Support Effect**로 분리한다.

| 부가 효과 시스템 | 발동 경로 | 효과 종류 | 발동 조건 |
|----------------|----------|----------|----------|
| Combat Effect | 공격 Auto Action | Damage, CC, Recovery(생명력 흡수) | 사정거리 내 적 챔피언 |
| Support Effect | 지원 Auto Action | Heal, Shield | 사정거리 내 아군 (**전투 밖에서도 발동**) |

- 두 시스템 모두 **체이닝(spreadDecay)**이 적용된다.
- 두 시스템 모두 **순수 확률**로 발동한다.

### Combat Effect 목록

| 효과 타입 | 설명 | 상태 |
|-----------|------|------|
| Damage | 기본 공격에 추가하여 상대방에게 강한 피해를 가하는 효과 | 확정 |
| CC | 상대방을 일정 시간 동안 Action 불능 상태로 만드는 효과 | 확정 |
| ~~Multi CC~~ | ~~동시에 여러 상대방을 일정 시간 동안 Action 불능 상태로 만드는 효과~~ | **폐기** — spreadDecay로 대체 (→ `discussion_teamfight.md` 참조) |
| Recovery | 자신의 체력을 회복시키는 효과 (생명력 흡수) | 확정 |

### Support Effect 목록

| 효과 타입 | 설명 | 상태 |
|-----------|------|------|
| Heal | 같은 팀 Champion의 체력을 회복시키는 효과 | 확정 |
| Shield | 같은 팀 Champion에게 임시 HP를 부여하는 효과. 지속 시간은 고정값. | 확정 |
| ~~Protect~~ | ~~같은 팀 Champion이 공격받을 때, 해당 피해를 대신 나누어 받는 효과~~ | **폐기** — Shield로 대체 |

---

## 구현 참조: 현재 구현 상태 (Notion 기준)

> 현재 구현에서 Combat Effect 시스템은 설계와 다르게 역할별 고정 배율로 처리되어 있다.
> 확률적 Combat Effect, spreadDecay 체인, CC/Heal/Shield 등은 미구현 상태이며, 설계 결정을 따라 구현이 필요하다.

---

## 미결 사항

- [x] ~~각 Combat Effect의 구체적 발동 조건~~ → **확정: 순수 확률로만 발동. 상황 조건 없음.**
- [x] ~~Heal/Recovery 통합 여부~~ → **확정: 분리 유지.** Heal=Support Effect(아군 대상), Recovery=Combat Effect(자기 회복, 생명력 흡수)
- [x] ~~Shield 도입 여부~~ → **확정: 도입.** Support Effect로 분류. Protect 폐기.
- [x] ~~지원 발동 조건~~ → **확정: 전투 밖에서도 발동.** 사정거리 내 아군이 있으면 발동. 체이닝(spreadDecay) 적용.
- [ ] Support 전투력 감쇠 모델 — 공격과 역방향(웜업) 적용 여부 등 논의 필요
- [ ] 데미지 모델과의 연동 방식 (→ `discussion_damage_model.md` 참조)
- [ ] Combat Effect 총량 제한의 구체적 수치
- [x] ~~Combat 정의 확장에 따른 "Combat Effect" 용어 적절성~~ → 확장하지 않기로 확정 (→ `discussion_teamfight.md` 참조)
- [ ] **구현에 Combat Effect / Support Effect 시스템 반영** — spreadDecay, 확률적 발동 등 설계 결정 사항 구현 필요
