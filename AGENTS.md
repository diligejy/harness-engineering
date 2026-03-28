# AGENTS.md

> Agent-first 작업을 위한 저장소 가이드

이 저장소는 **하네스 엔지니어링(Harness Engineering)** 원칙에 따라 구성되어 있습니다. 
AI 에이전트(Kimi, Codex 등)가 효과적으로 작업할 수 있도록 설계되었습니다.

---

## 🎯 핵심 원칙 (Core Beliefs)

1. **저장소가 진실의 원천 (Repo is the Source of Truth)**
   - 모든 지식은 저장소 내에 있어야 함
   - Google Docs, Slack, 개인 머릿속의 정보는 접근 불가

2. **Progressive Disclosure (점진적 정보 공개)**
   - 작은 entry point에서 시작
   - 필요에 따라 deeper sources 탐색
   - 한꺼번에 과부하 주지 않음

3. **Agent 가독성 우선 (Agent Legibility First)**
   - 코드/문서가 에이전트가 이해하기 쉽게 작성됨
   - "boring" 기술 선호 (composability, API stability)

4. **품질 기반 머지 (Quality-Based Merge)**
   - 검증 가능한 기준 충족 시 자동 머지
   - 인간 리뷰는 선택적, 에이전트 리뷰는 필수

---

## 📁 저장소 구조

```
├── AGENTS.md              # 이 파일 (Entry Point)
├── ARCHITECTURE.md        # 시스템 아키텍처 개요
├── docs/
│   ├── design-docs/       # 설계 문서 및 핵심 신념
│   ├── exec-plans/        # 실행 계획 (active/completed)
│   ├── product-specs/     # 제품 요구사항
│   └── references/        # 외부 도구/기술 참조
├── DESIGN.md              # 설계 원칙
├── QUALITY_SCORE.md       # 품질 평가 기준
├── RELIABILITY.md         # 신뢰성/테스트 가이드
└── README.md              # 프로젝트 개요
```

---

## 🚀 작업 시작하기

### 새로운 작업

1. **작업 유형 확인**:
   - 작은 변경: `docs/exec-plans/active/`에 lightweight plan 생성
   - 복잡한 작업: structured exec plan 작성 (템플릿: `docs/exec-plans/TEMPLATE.md`)

2. **컨텍스트 수집**:
   - `ARCHITECTURE.md`에서 관련 도메인 확인
   - `docs/design-docs/`에서 설계 원칙 확인
   - `docs/product-specs/`에서 요구사항 확인

3. **품질 기준 확인**:
   - `QUALITY_SCORE.md`에서 해당 도메인의 기준 확인
   - `RELIABILITY.md`에서 테스트 요구사항 확인

### 작업 완료 조건

- [ ] `QUALITY_SCORE.md`의 해당 도메인 기준 충족
- [ ] `RELIABILITY.md`의 테스트/검증 요구사항 충족  
- [ ] 관련 문서 업데이트 (docs/ 하위 필요시)
- [ ] Exec plan 완료 표시 및 `completed/`로 이동

---

## 📚 주요 문서

| 문서 | 목적 | 언제 읽나 |
|-----|------|----------|
| `ARCHITECTURE.md` | 시스템 전체 구조 | 새 도메인 작업 시작 시 |
| `DESIGN.md` | 설계 원칙 | 설계 결정 필요 시 |
| `QUALITY_SCORE.md` | 품질 기준 | 작업 완료 전 검증 |
| `RELIABILITY.md` | 테스트/신뢰성 | 구현/배포 전 |
| `docs/design-docs/core-beliefs.md` | 핵심 신념 | 방향성 체크 |

---

## 🛠️ 도구 및 워크플로우

### 권장 도구
- **gh CLI**: GitHub 작업
- **Kimi/Codex**: 코드/문서 생성
- **Local scripts**: `./scripts/` (저장소 내 skill)

### 작업 루프
1. Plan 작성 (`docs/exec-plans/active/`)
2. 구현 (에이전트가 코드/문서 생성)
3. 자가 리뷰 (에이전트가 스스로 검증)
4. 품질 검증 (`QUALITY_SCORE.md` 기준)
5. PR 생성 및 머지

---

## ⚠️ 주의사항

- **컨텍스트는 희소자원**: 필요한 정보만 제공
- **모든 것이 "중요"하면 아무것도 중요하지 않음**: 우선순위 명확히
- **문서는 썩는다**: 자주 업데이트, `doc-gardening` 작업
- **인간은 검토하지 않을 수도 있음**: 에이전트-에이전트 리뷰로 충분

---

## 🔗 Cross-Links

- 아키텍처: [ARCHITECTURE.md](./ARCHITECTURE.md)
- 설계 원칙: [DESIGN.md](./DESIGN.md)
- 품질 기준: [QUALITY_SCORE.md](./QUALITY_SCORE.md)
- 신뢰성: [RELIABILITY.md](./RELIABILITY.md)
- 실행 계획: [docs/exec-plans/](./docs/exec-plans/)

---

*Last updated: 2026-03-28*
*Version: 1.0*
