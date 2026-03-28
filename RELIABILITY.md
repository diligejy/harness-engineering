# RELIABILITY.md

> 신뢰성/테스트 가이드

---

## 테스트 철학

### 원칙

1. **저장소 내 테스트**: 모든 테스트는 저장소 내에서 실행 가능해야 함
2. **자동화**: 인간 개입 없이 실행 가능해야 함
3. **재현성**: 동일 입력에 동일 출력 보장
4. **빠른 피드백**: 변경사항에 대한 신속한 검증

### 테스트 피라미드

```
         ┌─────────┐
         │  E2E   │  <- 전체 흐름 검증
         │  10%   │
        ├───────────┤
        │ Integration│  <- 컴포넌트 간 검증
        │    20%    │
       ├─────────────┤
       │    Unit     │  <- 개별 컴포넌트 검증
       │    70%     │
       └─────────────┘
```

---

## 테스트 유형

### 1. 구조 검증 (Structure Tests)

**목적**: 파일/디렉토리 구조, 포맷 준수 검증

```bash
# 실행
./scripts/validate-structure.sh
```

**검사 항목**:
- [ ] 필수 파일 존재 (AGENTS.md, ARCHITECTURE.md 등)
- [ ] 문서 포맷 준수 (YAML frontmatter, 마크다운)
- [ ] Cross-link 유효성
- [ ] 네이밍 컨벤션 준수

### 2. 스키마 검증 (Schema Tests)

**목적**: 출력 스키마, 입력 스키마의 유효성 검증

```bash
# 실행
./scripts/validate-schemas.sh
```

**검사 항목**:
- [ ] JSON Schema 유효성
- [ ] 필수 필드 포함 여부
- [ ] 타입 일치 여부
- [ ] 예시 데이터 검증

### 3. 기능 검증 (Functional Tests)

**목적**: 템플릿이 예상대로 동작하는지 검증

```bash
# 실행
./scripts/test-templates.sh
```

**검사 항목**:
- [ ] 변수 치환 정확성
- [ ] 조건부 로직 정확성
- [ ] 출력 형식 준수
- [ ] 에러 처리 적절성

### 4. 통합 검증 (Integration Tests)

**목적**: 전체 파이프라인 검증

```bash
# 실행
./scripts/integration-test.sh
```

**검사 항목**:
- [ ] End-to-end 흐름
- [ ] 컴포넌트 간 상호작용
- [ ] 모델별 호환성
- [ ] 성능 기준 충족

---

## 검증 체크리스트

### 템플릿 생성 시

- [ ] **스키마 검증**: JSON/YAML 스키마가 유효한가?
- [ ] **변수 검증**: 모든 변수가 정의되었는가?
- [ ] **예시 검증**: 예시가 실제로 동작하는가?
- [ ] **cross-link 검증**: 참조하는 문서가 존재하는가?

### PR 제출 시

- [ ] **구조 검증**: 저장소 구조 준수
- [ ] **품질 검증**: QUALITY_SCORE.md 기준 충족
- [ ] **테스트 검증**: 모든 테스트 통과
- [ ] **문서 검증**: 관련 문서 업데이트

### 배포 전

- [ ] **통합 검증**: 전체 시스템 검증
- [ ] **회귀 검증**: 기존 기능 보장
- [ ] **성능 검증**: 응답 시간 기준 충족
- [ ] **보안 검증**: 취약점 없음

---

## 테스트 작성 가이드

### 단위 테스트 예시

```yaml
# tests/unit/test_connector.yaml
test_case:
  name: "Input Connector Validation"
  input:
    user_input: "테스트 입력"
    task_type: "analysis"
  expected:
    validation_passed: true
    routed_to: "analysis_pipeline"
  assertions:
    - "validation_passed == true"
    - "routed_to == 'analysis_pipeline'"
```

### 통합 테스트 예시

```yaml
# tests/integration/test_pipeline.yaml
test_case:
  name: "End-to-End Analysis Pipeline"
  steps:
    - action: "input"
      data: "분석할 텍스트"
    - action: "process"
      template: "structured-analysis"
    - action: "verify"
      checks:
        - "output.format == 'json'"
        - "output.contains('analysis')"
        - "output.confidence in ['high', 'medium', 'low']"
```

---

## CI/CD 파이프라인

```yaml
# .github/workflows/test.yml
name: Test
on: [push, pull_request]

jobs:
  structure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: ./scripts/validate-structure.sh

  schema:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: ./scripts/validate-schemas.sh

  functional:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: ./scripts/test-templates.sh

  integration:
    runs-on: ubuntu-latest
    needs: [structure, schema, functional]
    steps:
      - uses: actions/checkout@v3
      - run: ./scripts/integration-test.sh
```

---

## 테스트 커버리지

| 컴포넌트 | 목표 커버리지 | 현재 커버리지 | 상태 |
|---------|-------------|-------------|------|
| Connectors | 90% | - | 🔴 미측정 |
| Braids | 85% | - | 🔴 미측정 |
| Shields | 90% | - | 🔴 미측정 |
| Test Points | 95% | - | 🔴 미측정 |
| Templates | 80% | - | 🔴 미측정 |

---

## 문제 해결

### 일반적인 문제

**Q: 테스트가 플래키(flaky)함**
- 원인: 비결정적 요소 (랜덤, 시간, 외부 의존성)
- 해결: 결정적 시드, 목(mock) 사용, 고정된 입력

**Q: 테스트가 느림**
- 원인: 통합 테스트 과다, 외부 API 호출
- 해결: 단위 테스트 비율 증가, 캐싱, 병렬 실행

**Q: 테스트 유지보수가 어려움**
- 원인: 과도한 상호 의존성, 복잡한 셋업
- 해결: 독립적 테스트, 명확한 given-when-then 구조

---

## 참고 문서

- [테스트 예시](./tests/examples/)
- [CI 설정](./.github/workflows/)
- [품질 기준](./QUALITY_SCORE.md)

---

*Last updated: 2026-03-28*
