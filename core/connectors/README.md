# 커넥터 (Connectors)

> 표준화된 입력/출력 인터페이스 정의

## 개념

하네스의 커넥터처럼, 프롬프트 시스템에서 입력과 출력의 "물리적 인터페이스"를 정의합니다.
어떤 형태의 데이터가 들어오고, 어떤 형태로 나가는지 명확히 규정합니다.

---

## 입력 커넥터 (Input Connectors)

### 1. 기본 구조

```yaml
input_connector:
  version: "1.0"
  
  # 의도 분류
  intent_detection:
    required: true
    fields:
      - task_type: "analysis|generation|comparison|extraction"
      - domain: "code|text|data|creative"
      - urgency: "high|normal|low"
  
  # 입력 데이터 스키마
  schema:
    required_fields:
      - user_input: "string"
    optional_fields:
      - context: "string"
      - constraints: ["string"]
      - examples: ["object"]
      - output_format: "string"
  
  # 유효성 검증
  validation:
    - check: "required_fields_present"
    - check: "input_length_limit"
      max: 10000
    - check: "no_harmful_content"
```

### 2. 템플릿

```markdown
<!-- INPUT CONNECTOR v1.0 -->
## 의도 분류
- **작업 유형**: {{task_type}}
- **도메인**: {{domain}}
- **우선순위**: {{urgency}}

## 입력 데이터
{{user_input}}

## 컨텍스트
{{context}}

## 제약조건
{{#each constraints}}
- {{this}}
{{/each}}

## 원하는 출력 형식
{{output_format}}
```

---

## 출력 커넥터 (Output Connectors)

### 1. 기본 구조

```yaml
output_connector:
  version: "1.0"
  
  # 출력 형식 지정
  format:
    type: "structured"  # structured | free_text | code
    schema: "json"      # json | markdown | xml
    
  # 필수 필드
  required_fields:
    - result: "string"
    - reasoning: "string"
    - metadata:
        - confidence: "high|medium|low"
        - processing_time: "number"
        - version: "string"
  
  # 품질 검증
  quality_gates:
    - gate: "schema_compliance"
    - gate: "completeness_check"
    - gate: "consistency_check"
```

### 2. JSON 스키마 예시

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["result", "reasoning", "metadata"],
  "properties": {
    "result": {
      "type": "string",
      "description": "최종 결과물"
    },
    "reasoning": {
      "type": "string",
      "description": "결정 과정 설명"
    },
    "metadata": {
      "type": "object",
      "required": ["confidence"],
      "properties": {
        "confidence": {
          "type": "string",
          "enum": ["high", "medium", "low"]
        },
        "uncertainties": {
          "type": "array",
          "items": { "type": "string" }
        },
        "sources": {
          "type": "array",
          "items": { "type": "string" }
        }
      }
    }
  }
}
```

---

## 커넥터 조합 예시

### 코드 분석 태스크

```yaml
task: code_analysis

input_connector:
  schema:
    code: "string (required)"
    language: "string (optional)"
    focus_areas: ["performance", "security", "maintainability"]

output_connector:
  format:
    type: "structured"
    schema: "json"
  required_fields:
    - summary: "코드 전체 요약"
    - issues: ["발견된 문제점 목록"]
    - recommendations: ["개선 제안 목록"]
    - score: "0-100 종합 점수"
```

---

## 커넥터 설계 원칙

1. **단일 목적**: 하나의 커넥터는 하나의 명확한 작업만 수행
2. **명시적 계약**: 입력/출력 스펙을 명확히 문서화
3. **확장 가능**: 새로운 필드 추가가 용이한 구조
4. **검증 내장**: 입력 유효성 검증을 커넥터 레벨에서 수행
5. **버전 관리**: 커넥터 버전으로 하위 호환성 관리
