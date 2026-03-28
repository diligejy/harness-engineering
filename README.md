# 프롬프트 하네스 시스템 (Prompt Harness System)

> 하네스 엔지니어링 원칙을 적용한 LLM 프롬프트 설계 프레임워크

## 🎯 시스템 목표

**어떤 LLM 모델을 사용하더라도 일관되고 고품질의 출력을 얻기 위한 구조화된 프롬프트 시스템**

- 모델 독립적인 프롬프트 아키텍처
- 검증 가능한 출력 파이프라인
- 재사용 가능한 모듈화 컴포넌트
- 맥락 보존 및 오염 방지 메커니즘

---

## 🏗️ 아키텍처 개요

```
┌─────────────────────────────────────────────────────────┐
│                    INPUT LAYER                          │
│         (입력 검증 → 의도 분류 → 라우팅)                │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                 HARNESS CORE                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │   Context   │  │   Intent    │  │    Constraint   │  │
│  │   Braid     │  │  Connector  │  │     Shield      │  │
│  │  (맥락보존)  │  │  (의도명시)  │  │   (제약조건)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              PROCESSING LAYER                           │
│        (Chain-of-Thought → 중간 검증 → 생성)             │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                   OUTPUT LAYER                          │
│         (품질 검증 → 포맷팅 → 최종 출력)                 │
└─────────────────────────────────────────────────────────┘
```

---

## 📂 디렉토리 구조

```
prompt-harness/
├── core/               # 핵심 하네스 모듈
│   ├── connectors/     # 표준 입력/출력 인터페이스
│   ├── braids/         # 컨텍스트 보존 전략
│   ├── shields/        # 할루시네이션 방지 메커니즘
│   └── testpoints/     # 중간 검증 체크포인트
├── profiles/           # 모델별 최적화 프로파일
│   ├── kimi-k2-5.yaml  # Kimi K2.5 특화 설정
│   ├── gpt-4.yaml
│   └── claude-3-5.yaml
├── templates/          # 재사용 가능한 템플릿
│   ├── analysis/       # 분석 작업용
│   ├── creative/       # 창작 작업용
│   └── coding/         # 코딩 작업용
├── checklists/         # 검증 체크리스트
└── docs/               # 설계 문서
```

---

## 🔑 핵심 원칙

### 1. 단일 책임 원칙 (Single Wire Principle)
하나의 프롬프트는 하나의 명확한 목적만 수행

### 2. 브레이크다운 (Breakdown)
복잡한 작업을 검증 가능한 하위 작업으로 분해

### 3. 라벨링 (Labeling)
모든 입력에 명확한 의도와 메타데이터 표시

### 4. 중복 방지 (No Redundancy)
동일한 정보의 반복 입력 제거

### 5. EMI 차폐 (Hallucination Shielding)
사실 기반 생성을 강제하는 보호 메커니즘

---

## 🚀 빠른 시작

```python
from prompt_harness import HarnessBuilder

# 하네스 빌드
harness = HarnessBuilder()\
    .with_profile("kimi-k2-5")\
    .with_template("analysis/structured")\
    .with_shield("fact_check")\
    .build()

# 실행
result = harness.execute(user_input="분석하고 싶은 내용")
```

---

## 📚 설계 문서

- [하네스 엔지니어링 원칙 매핑](./docs/harness-principles.md)
- [커넥터 설계 가이드](./docs/connector-design.md)
- [품질 검증 체계](./docs/quality-checks.md)
- [모델별 최적화 전략](./docs/model-optimization.md)

