# ARCHITECTURE.md

> 시스템 아키텍처 개요 및 도메인 구조

---

## 시스템 개요

이 프로젝트는 **프롬프트 하네스 시스템(Prompt Harness System)**입니다.

AI 에이전트(특히 Kimi K2.5)가 효과적으로 작업할 수 있도록 프롬프트 설계 원칙과 템플릿을 제공합니다.

---

## 도메인 구조

```
┌─────────────────────────────────────────┐
│           PROMPT HARNESS SYSTEM         │
├─────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  │
│  │   Input      │  │   Output     │  │
│  │   Layer      │  │   Layer      │  │
│  └──────┬───────┘  └───────┬──────┘  │
│         │                  │          │
│  ┌──────▼──────────────────▼──────┐  │
│  │         HARNESS CORE            │  │
│  │  ┌─────────┐  ┌────────────┐  │  │
│  │  │ Context │  │  Shields   │  │  │
│  │  │ Braid   │  │ (Protection)│  │  │
│  │  └─────────┘  └────────────┘  │  │
│  │  ┌─────────┐  ┌────────────┐  │  │
│  │  │ Connect │  │  Test      │  │  │
│  │  │  ors    │  │  Points    │  │  │
│  │  └─────────┘  └────────────┘  │  │
│  └─────────────────────────────────┘  │
│                   │                   │
│  ┌────────────────▼────────────────┐  │
│  │      TEMPLATE LIBRARY           │  │
│  │  ┌─────────┐ ┌─────────────┐   │  │
│  │  │ Analysis│ │   Coding    │   │  │
│  │  │Creative │ │   Review    │   │  │
│  │  └─────────┘ └─────────────┘   │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

---

## 핵심 모듈

### 1. Connectors (커넥터)
**위치**: `core/connectors/`

표준화된 입력/출력 인터페이스 정의.

- **Input Connector**: 의도 분류, 스키마 검증
- **Output Connector**: 형식 강제, 품질 게이트

### 2. Braids (브레이드)
**위치**: `core/braids/`

컨텍스트 보존 및 오염 방지.

- **System Braid**: 기본 역할 고정
- **Context Braid**: 작업 특화 맥락
- **Few-shot Braid**: 패턴 학습 예시

### 3. Shields (쉴드)
**위치**: `core/shields/`

할루시네이션 방지 메커니즘.

- **Fact Shield**: 제공된 정보만 사용
- **Logic Shield**: 모순 검출
- **Scope Shield**: 작업 범위 제한

### 4. Test Points (테스트 포인트)
**위치**: `core/testpoints/`

단계별 검증 체크포인트.

- **Input Validation**: 입력 검증
- **Intermediate Check**: 중간 검증
- **Output Validation**: 출력 검증

---

## 템플릿 라이브러리

### Analysis Templates
**위치**: `templates/analysis/`

- `structured-analysis.md`: 구조화된 분석
- `chain-of-thought.md`: 단계별 추론

### Coding Templates
**위치**: `templates/coding/`

- `code-generation.md`: 코드 생성
- `code-review.md`: 코드 리뷰

### Creative Templates
**위치**: `templates/creative/`

- `content-creation.md`: 콘텐츠 생성
- `brainstorming.md`: 아이디어 발산

---

## 데이터 흐름

```
User Input
    ↓
[Input Connector] → 검증/분류/라우팅
    ↓
[Context Braid] → 맥락 주입
    ↓
[Shield Layer] → 제약조건 적용
    ↓
[Template Engine] → 템플릿 선택/적용
    ↓
[LLM Execution] → Kimi/GPT/Claude
    ↓
[Output Connector] → 형식화/검증
    ↓
Final Output
```

---

## 확장 포인트

### 새로운 Connector 추가
1. `core/connectors/`에 정의
2. `docs/design-docs/connector-design.md` 업데이트
3. `QUALITY_SCORE.md`에 테스트 기준 추가

### 새로운 Template 추가
1. `templates/<category>/`에 생성
2. `docs/design-docs/template-standards.md` 확인
3. 체크리스트 검증

---

## 의존성

- **외부 의존성 없음**: 순수 Markdown/YAML
- **도구**: gh CLI, linters
- **타겟 LLM**: Kimi K2.5, GPT-4, Claude 3.5

---

*Last updated: 2026-03-28*
