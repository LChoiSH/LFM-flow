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

## 현재 정의된 Combat Effect 목록

| 효과 타입 | 설명 | 상태 |
|-----------|------|------|
| Damage | 기본 공격에 추가하여 상대방에게 강한 피해를 가하는 효과 | 확정 |
| CC | 상대방을 일정 시간 동안 Action 불능 상태로 만드는 효과 | 확정 |
| ~~Multi CC~~ | ~~동시에 여러 상대방을 일정 시간 동안 Action 불능 상태로 만드는 효과~~ | **폐기** — spreadDecay로 대체 (→ `discussion_teamfight.md` 참조) |
| Heal | 같은 팀 Champion의 체력을 회복시키는 효과 | 미확정 |
| Recovery | 자신의 체력을 회복시키는 효과 | 미확정 |
| ~~Protect~~ | ~~같은 팀 Champion이 공격받을 때, 해당 피해를 대신 나누어 받는 효과~~ | **폐기** — Shield로 개념 변경 검토 중 |
| Shield | 같은 팀 Champion에게 임시 HP를 부여하는 효과. 지속 시간은 고정값. | **미정** |

---

## 미결 사항

- [ ] 각 Combat Effect의 구체적 발동 조건 (확률만? 상황 조건 + 확률?)
- [ ] Heal/Recovery 통합 여부
- [ ] 데미지 모델과의 연동 방식 (→ `discussion_damage_model.md` 참조)
- [ ] Combat Effect 총량 제한의 구체적 수치
- [ ] Combat 정의 확장에 따른 "Combat Effect" 용어 적절성 (→ `discussion_teamfight.md` 참조)
