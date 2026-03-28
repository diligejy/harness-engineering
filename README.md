# 프롬프트 하네스 시스템 (Prompt Harness System)

> 하네스 엔지니어링 원칙을 적용한 LLM 프롬프트 설계 프레임워크

## 🎯 목표

- Agent-first 설계: AI 에이전트가 효과적으로 작업할 수 있는 환경
- Progressive Disclosure: 작은 entry point에서 필요한 정보까지 점진적 탐색
- Repo as Source of Truth: 모든 지식은 저장소 내에
- Quality-Based Merge: 검증 가능한 기준 충족 시 자동 머지

## � 저장소 구조

```
├── AGENTS.md              # Entry point (~100줄)
├── ARCHITECTURE.md        # 시스템 아키텍처
├── DESIGN.md              # 설계 원칙
├── QUALITY_SCORE.md       # 품질 기준
├── RELIABILITY.md         # 테스트/신뢰성
└── docs/
    ├── design-docs/       # 설계 문서
    ├── exec-plans/        # 실행 계획
    ├── product-specs/     # 제품 요구사항
    └── references/        # 참조 문서
```

## � 시작하기

1. [AGENTS.md](./AGENTS.md) 읽기
2. 작업 유형에 맞는 exec plan 확인
3. 품질 기준 검증 후 머지

---

*OpenAI Harness Engineering 원칙 기반*

