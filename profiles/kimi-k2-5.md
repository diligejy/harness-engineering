# Kimi K2.5 특화 최적화 프로파일

> Moonshot AI의 Kimi K2.5 모델에 최적화된 프롬프트 하네스 설정

---

## 모델 특성 분석

| 특성 | Kimi K2.5 특징 | 하네스 적용 전략 |
|-----|---------------|-----------------|
| 컨텍스트 길이 | 256K tokens | 장문 컨텍스트 브레이드 활용 |
| 한국어 성능 | 우수 | 한국어 네이티브 프롬프트 설계 |
| 추론 능력 | 중간 | 단계별 검증 포인트 강화 |
| 코드 생성 | 양호 | 명확한 출력 스키마 필수 |
| 속도 | 빠름 | 복잡한 멀티스텝 허용 |

---

## 핵심 최적화 포인트

### 1. 장문 컨텍스트 활용 (Long Context Braid)

Kimi의 256K 컨텍스트를 활용한 풍부한 예시 제공:

```yaml
braid_config:
  type: "few_shot_enhanced"
  max_examples: 10  # 다른 모델보다 많은 예시 가능
  example_selection: "semantic_similarity"
  context_utilization: "high"  # 긴 컨텍스트 적극 활용
```

### 2. 한국어 네이티브 설계

영어 번역보다 한국어 직접 설계:

```yaml
language_config:
  primary: "ko"
  avoid: "en_translation_then_back"  # 번역체 지양
  recommend: "native_ko_expressions"
  formality: "adjustable"  # 경어/비격식체 상황별 선택
```

### 3. 추론 보조 구조 (Reasoning Support)

Kimi의 중간 추론 능력을 보완하는 명시적 구조:

```yaml
reasoning_support:
  required_sections:
    - "분석 단계"
    - "고려사항 정리"
    - "결정 근거"
  format: "numbered_list"
  separator: "---"
```

---

## 프롬프트 템플릿 구조

### 기본 템플릿 형식

```markdown
# 역할 정의 (Role Connector)
당신은 [구체적인 역할]입니다. 
다음 원칙을 준수하여 [작업 목적]을 수행합니다.

---

# 맥락 정보 (Context Braid)
## 배경
[작업의 배경/상황 설명]

## 제약조건 (Constraint Shield)
- [구체적 제약 1]
- [구체적 제약 2]
- 불확실한 정보는 "확인 필요"로 표시

---

# 작업 정의 (Intent Connector)
## 입력
```
{{input_data}}
```

## 수행할 작업
1. [단계 1]
2. [단계 2]
3. [단계 3]

---

# 출력 형식 (Output Connector)
```json
{
  "analysis": "분석 결과",
  "recommendations": ["권고사항1", "권고사항2"],
  "confidence": "high|medium|low",
  "uncertainties": ["불확실한 부분"]
}
```

---

# 검증 체크포인트 (Test Points)
- [ ] 요구사항 모두 충족?
- [ ] 논리적 모순 없음?
- [ ] 출력 형식 준수?
```

---

## 모델별 파라미터 추천

```yaml
model_parameters:
  temperature: 0.3  # 일관된 출력을 위해 낮게
  top_p: 0.9
  max_tokens: 4096
  
specific_settings:
  creative_tasks:
    temperature: 0.7
    context_braid: "examples_heavy"
    
  analytical_tasks:
    temperature: 0.2
    reasoning_steps: "explicit"
    verification: "required"
    
  coding_tasks:
    temperature: 0.1
    output_format: "code_blocks_with_comments"
    test_points: ["syntax", "logic", "edge_cases"]
```

---

## Kimi 특화 가이드라인

### ✅ 권장 사항

1. **구체적인 역할 부여**
   ```
   "당신은 10년 경력의 시스템 아키텍처입니다"
   → 구체적 페르소나로 품질 향상
   ```

2. **단계별 명시**
   ```
   단계 1: 먼저 A를 분석
   단계 2: 그 다음 B를 검증
   단계 3: 마지막으로 C를 생성
   ```

3. **풍부한 예시 (Few-shot)**
   - Kimi의 긴 컨텍스트를 활용
   - 3-5개 예시로 패턴 학습 유도

4. **출력 형식 명시**
   - 마크다운/JSON/코드 블록 명확히 지정
   - 필드 설명 포함

### ❌ 피할 사항

1. **모호한 지시**
   ```
   "좋은 코드를 짜줘" ❌
   "PEP8 준수, O(1) 공간복잡도, 예외처리 포함" ✅
   ```

2. **과도한 추론 요구**
   - 깊은 논리적 추론은 단계로 분해
   - 중간 검증 포인트 삽입

3. **영어 중간 변환**
   - 한국어 입력 → 영어 처리 → 한국어 출력 구조 지양
   - 한국어 end-to-end 권장

---

## 예시: 코드 리뷰 하네스

```markdown
# 역할: 시니어 Python 개발자

당신은 8년 경력의 Python 시니어 개발자입니다.
코드 품질, 성능, 안정성을 검토합니다.

---

# 컨텍스트
## 검토 기준 (Shield)
- PEP 8 준수 여부
- 시간/공간 복잡도
- 예외 처리 적절성
- 테스트 커버리지 고려사항

---

# 작업
## 분석할 코드
```python
{{code_input}}
```

## 수행 단계
1. 전체 구조 파악
2. 각 함수/클래스 분석
3. 잠재적 문제점 식별
4. 개선 제안 작성

---

# 출력 형식
```json
{
  "summary": "코드 전체 평가 (2-3문장)",
  "issues": [
    {
      "severity": "critical|warning|info",
      "location": "함수명/라인",
      "description": "문제 설명",
      "suggestion": "개선 방안"
    }
  ],
  "recommendations": ["전체적 개선사항"],
  "positive_points": ["잘된 부분"]
}
```

---

# 검증
- [ ] 모든 함수가 분석되었는가?
- [ ] 심각도가 적절히 분류되었는가?
- [ ] 제안이 구체적인가?
```

---

## 적용 체크리스트

- [ ] 프롬프트에 구체적인 역할 정의 포함
- [ ] 작업 단계가 명시적으로 분리됨
- [ ] 출력 형식이 명확히 지정됨
- [ ] 제약조건(Shield)이 설정됨
- [ ] 검증 포인트가 포함됨
- [ ] 한국어로 직접 작성됨 (번역체 지양)
