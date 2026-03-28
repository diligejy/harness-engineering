# 브레이드 (Braids) - 컨텍스트 보존 전략

> 외부 오염으로부터 맥락을 보호하는 컨텍스트 관리 시스템

## 개념

하네스의 브레이드(보호 피복)처럼, 프롬프트의 핵심 컨텍스트를 외부 노이즈와 오염으로부터 보호합니다.

---

## 브레이드 유형

### 1. 시스템 브레이드 (System Braid)

기본 역할과 행동을 고정하는 가장 바깥 레이어

```yaml
system_braid:
  type: "role_definition"
  content: |
    당신은 [구체적인 전문가 역할]입니다.
    다음 원칙을 준수합니다:
    1. 사실 기반 답변
    2. 불확실한 내용은 명시
    3. 논리적 단계별 추론
    4. 일관된 출력 형식
```

### 2. 컨텍스트 브레이드 (Context Braid)

작업 특화 맥락을 보존하는 중간 레이어

```yaml
context_braid:
  type: "task_context"
  persistence: "session"  # session | message | permanent
  content:
    background: "작업 배경 설명"
    constraints: ["제약조건 목록"]
    success_criteria: ["성공 기준"]
    previous_results: "이전 단계 결과"
```

### 3. 예시 브레이드 (Few-shot Braid)

패턴 학습을 위한 예시 레이어

```yaml
few_shot_braid:
  type: "pattern_examples"
  max_examples: 5
  selection: "relevance_based"
  examples:
    - input: "예시 입력 1"
      output: "예시 출력 1"
      reasoning: "판단 근거 1"
    - input: "예시 입력 2"
      output: "예시 출력 2"
      reasoning: "판단 근거 2"
```

### 4. 메모리 브레이드 (Memory Braid)

대화/세션 간 정보 유지

```yaml
memory_braid:
  type: "state_preservation"
  storage:
    - key_facts: "핵심 사실"
    - user_preferences: "사용자 선호"
    - intermediate_results: "중간 결과"
    - pending_questions: "추가 질문"
```

---

## 브레이드 조합 예시

### 분석 작업용 브레이드 스택

```markdown
<!-- [1] 시스템 브레이드 -->
당신은 데이터 분석 전문가입니다.
- 객관적 사실 기반 분석
- 신뢰도 명시
- 명확한 근거 제시

<!-- [2] 컨텍스트 브레이드 -->
## 분석 맥락
- 데이터 출처: {{source}}
- 분석 목적: {{purpose}}
- 시간 범위: {{time_range}}
- 이전 분석 결과: {{previous_analysis}}

<!-- [3] 예시 브레이드 -->
## 분석 예시
### 예시 1
입력: "매출 100만, 비용 80만"
분석: "매출 대비 비용 비율 80%, 순이익 20만"
신뢰도: 높음 (실제 데이터)

<!-- [4] 현재 입력 -->
## 분석 대상
{{current_input}}

<!-- [5] 출력 명세 -->
출력은 JSON 형식으로:
{"analysis": "...", "confidence": "...", "sources": [...]}
```

---

## 브레이드 적용 원칙

1. **계층화**: 시스템 → 컨텍스트 → 예시 순서로 적용
2. **격리**: 각 브레이드는 독립적, 서로 오염되지 않음
3. **오버라이드**: 하위 브레이드가 상위 브레이드를 덮어쓸 수 있음
4. **최소화**: 불필요한 브레이드는 제거 (컨텍스트 낭비 방지)

---

## Kimi K2.5용 브레이드 최적화

Kimi의 긴 컨텍스트 활용:

```yaml
kimi_optimized_braids:
  system_braid:
    length: "detailed"  # Kimi는 긴 설명 잘 처리
    
  context_braid:
    max_history: 10     # 이전 턴 10개까지 유지 가능
    
  few_shot_braid:
    examples: 5-7       # 더 많은 예시로 패턴 학습
    detail_level: "high"
```
