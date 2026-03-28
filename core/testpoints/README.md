# 테스트 포인트 (Test Points) - 검증 체크포인트

> 중간 단계별 결과 검증을 위한 테스트 접근점

## 개념

하네스의 테스트 포인트처럼, 프롬프트 체인의 각 단계에서 결과를 검증할 수 있는 접근점을 제공합니다.

---

## 테스트 포인트 유형

### 1. 입력 검증 (Input Test Point)

```yaml
test_point:
  id: "TP-001"
  stage: "input"
  checks:
    - name: "completeness"
      description: "필수 입력 필드 존재 확인"
      assert: "all(required_fields in input)"
      
    - name: "clarity"
      description: "의도 명확성 확인"
      assert: "intent_confidence > 0.7"
      
    - name: "safety"
      description: "유해/악의적 입력 탐지"
      assert: "not contains_harmful_content"
```

### 2. 중간 처리 검증 (Processing Test Point)

```yaml
test_point:
  id: "TP-002"
  stage: "intermediate"
  checks:
    - name: "reasoning_validity"
      description: "추론 과정 논리적 타당성"
      
    - name: "context_preservation"
      description: "컨텍스트 오염 여부 확인"
      assert: "context_drift < threshold"
      
    - name: "progress_check"
      description: "목표로의 진행 상황"
```

### 3. 출력 검증 (Output Test Point)

```yaml
test_point:
  id: "TP-003"
  stage: "output"
  checks:
    - name: "format_compliance"
      description: "출력 형식 준수"
      
    - name: "completeness"
      description: "모든 요구사항 충족"
      
    - name: "quality_gate"
      description: "품질 기준 충족"
      criteria:
        - "no_hallucination"
        - "logical_consistency"
        - "appropriate_length"
```

---

## 체크리스트 템플릿

### 분석 작업용 체크리스트

```markdown
## 검증 체크리스트

### ✅ 입력 검증
- [ ] 요청된 작업이 명확한가?
- [ ] 필요한 모든 컨텍스트가 제공되었는가?
- [ ] 모호하거나 불명확한 부분이 없는가?

### ✅ 처리 검증  
- [ ] 분석 단계가 논리적인가?
- [ ] 각 단계의 결론이 근거를 갖는가?
- [ ] 컨텍스트가 유지되었는가?

### ✅ 출력 검증
- [ ] 요구된 형식으로 출력되었는가?
- [ ] 모든 필수 필드가 포함되었는가?
- [ ] 신뢰할 수 있는 정보만 포함되었는가?
- [ ] 모순되는 내용이 없는가?
```

---

## 자가 검증 (Self-Verification)

### LLM을 이용한 자가 체크

```markdown
출력을 생성한 후, 다음 질문에 답하세요:

1. 이 응답이 사용자의 요청을 정확히 이해했는가?
2. 제공된 정보만 사용했는가? 추측은 어디까지인가?
3. 논리적으로 모순되는 부분이 있는가?
4. 출력 형식이 요구사항을 충족하는가?
5. 개선이 필요한 부분이 있는가?

문제가 있다면 수정하세요.
```

---

## 테스트 포인트 적용 예시

### 코드 생성 파이프라인

```
[입력] 
   ↓ TP-1: 요구사항 명확성 검증
[설계]
   ↓ TP-2: 설계의 타당성 검증
[코드 생성]
   ↓ TP-3: 문법/논리 검증
[테스트 케이스 생성]
   ↓ TP-4: 커버리지 검증
[최종 출력]
   ↓ TP-5: 전체 품질 검증
```

---

## 자동 검증 규칙

```yaml
auto_validation:
  syntax_check:
    enabled: true
    for: ["code", "json", "yaml"]
    
  completeness_check:
    enabled: true
    required_fields: "from_schema"
    
  consistency_check:
    enabled: true
    check_contradictions: true
    
  hallucination_check:
    enabled: true
    reference_bound: true
```
