# 쉴드 (Shields) - 할루시네이션 방지 메커니즘

> 사실 기반 생성과 논리적 일관성을 강제하는 보호 장치

## 개념

하네스의 EMI 차폐(Shields)처럼, 외부 노이즈(할루시네이션, 추측, 모순)로부터 출력을 보호합니다.

---

## 쉴드 유형

### 1. 팩트 쉴드 (Fact Shield)

제공된 정보만 사용하도록 강제

```yaml
fact_shield:
  type: "knowledge_boundary"
  rules:
    - "제공된 정보만 사용"
    - "확실하지 않은 것은 '확인 필요'로 표시"
    - "외부 지식 추측 금지"
  validation:
    - "사실 주장에 근거 필요"
    - "수치 데이터 출처 명시"
```

**프롬프트 적용:**
```markdown
## 지식 경계 (Knowledge Boundary)
- 다음에 제공된 정보만 사용하여 답변하세요
- 추가 정보나 추측은 `[추측]`으로 표시
- 확실하지 않은 경우 "확인이 필요합니다"라고 명시
```

### 2. 논리 쉴드 (Logic Shield)

논리적 모순 방지

```yaml
logic_shield:
  type: "consistency_check"
  rules:
    - "자기 모순 검출"
    - "전제-결론 일관성"
    - "단계별 논리 검증"
  checks:
    - "contradiction_detection"
    - "causal_validity"
    - "mathematical_accuracy"
```

**프롬프트 적용:**
```markdown
## 논리 검증
답변하기 전에 다음을 확인하세요:
- [ ] 앞뒤가 모순되지 않는가?
- [ ] 계산의 단계가 올바른가?
- [ ] 결론이 전제에서 유도되는가?
```

### 3. 스코프 쉴드 (Scope Shield)

작업 범위를 벗어나지 않도록 제한

```yaml
scope_shield:
  type: "task_boundary"
  rules:
    - "요청된 작업만 수행"
    - "추가 작업 자동 수행 금지"
    - "범위 초과 시 명시적 확인"
```

### 4. 포맷 쉴드 (Format Shield)

출력 형식 강제

```yaml
format_shield:
  type: "output_constraint"
  rules:
    - "지정된 형식으로만 출력"
    - "불필요한 설명 제거"
    - "스키마 필수 필드 포함"
```

---

## 쉴드 조합 예시

### 신뢰도 높은 분석 태스크

```markdown
## 보호 메커니즘 (Protection Mechanisms)

### 🛡️ 팩트 쉴드
- 오직 제공된 문서/데이터만 참고
- 출처 없는 정보는 `[미확인]` 표시

### 🛡️ 논리 쉴드  
- 분석 단계:
  1. 데이터 파악
  2. 패턴 식별 (근거 명시)
  3. 결론 도출 (논리적 연결 확인)
- 각 단계별 자가 검증

### 🛡️ 스코프 쉴드
- 요청된 분석 범위만 수행
- 예측/추천은 명시적 요청 시에만

### 🛡️ 포맷 쉴드
```json
{
  "facts": ["확실한 사실"],
  "analysis": "논리적 분석",
  "conclusion": "결론",
  "confidence": "high|medium|low",
  "uncertainties": ["불확실한 부분"]
}
```
```

---

## 쉴드 검증 레이어

### 자가 검증 프롬프트

```markdown
검증 단계 - 생성한 내용을 점검합니다:

1. **사실 검증**
   - 제공되지 않은 정보를 사용했는가?
   - 출처 없는 주장이 있는가?

2. **논리 검증**
   - 모순되는 내용이 있는가?
   - 전제와 결론이 일관되는가?

3. **완성도 검증**
   - 요구사항을 모두 충족했는가?
   - 출력 형식을 준수했는가?

문제가 발견되면 수정 후 재검증.
```

---

## Kimi K2.5용 쉴드 최적화

Kimi의 특성 고려:

```yaml
kimi_shields:
  # 명시적 단계 분해 (Kimi는 단계별 지시에 강함)
  fact_shield:
    format: "bullet_list"
    explicit_constraints: true
    
  # 자가 검증 강화
  logic_shield:
    self_check: "required"
    step_verification: true
    
  # 출력 형식 명확히
  format_shield:
    strict: true
    examples: "provide_template"
```
