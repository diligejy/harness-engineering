# 실행 계획 템플릿 (Execution Plan Template)

> 복잡한 작업을 위한 구조화된 실행 계획

---

## 메타데이터

```yaml
plan_id: P-{YYYYMMDD}-{NNN}
title: "계획 제목"
author: "작성자"
created: "YYYY-MM-DD"
status: "active|completed|cancelled"
priority: "critical|high|medium|low"
estimated_effort: "XS|S|M|L|XL"
domain: "core|templates|docs|infra"
```

---

## 목표 (Objective)

### 문제 설명
[해결하려는 문제 또는 구현하려는 기능에 대한 설명]

### 성공 기준
- [ ] 성공 기준 1
- [ ] 성공 기준 2
- [ ] 성공 기준 3

---

## 현재 상태 (Current State)

### 배경
[작업의 배경과 맥락]

### 제약조건
- 제약 1
- 제약 2

### 관련 문서
- [ARCHITECTURE.md](../../ARCHITECTURE.md)
- [관련 디자인 문서](../design-docs/)
- [관련 제품 스펙](../product-specs/)

---

## 접근법 (Approach)

### 고려한 대안

| 대안 | 장점 | 단점 | 결정 |
|-----|------|------|------|
| 대안 1 | 장점 | 단점 | 선택/기각 |
| 대안 2 | 장점 | 단점 | 선택/기각 |

### 최종 결정
[선택한 접근법과 그 이유]

---

## 실행 단계 (Execution Steps)

### 단계 1: [단계명]
**목표**: [이 단계에서 달성할 것]

**작업**:
- [ ] 작업 1
- [ ] 작업 2
- [ ] 작업 3

**검증**:
- 검증 방법 1
- 검증 방법 2

---

### 단계 2: [단계명]
**목표**: 

**작업**:
- [ ] 
- [ ] 

**검증**:
- 

---

## 의존성 (Dependencies)

### 블로커
- [ ] 의존성 1 (상태)
- [ ] 의존성 2 (상태)

### 선행 조건
- 선행 조건 1
- 선행 조건 2

---

## 리스크 (Risks)

| 리스크 | 영향 | 가능성 | 완화책 |
|--------|------|--------|--------|
| 리스크 1 | 높음/중간/낮음 | 높음/중간/낮음 | 대응책 |
| 리스크 2 | 높음/중간/낮음 | 높음/중간/낮음 | 대응책 |

---

## 진행 로그 (Progress Log)

### YYYY-MM-DD
- 완료: [완료된 작업]
- 발견: [새로 발견된 것]
- 결정: [변경된 결정]
- 차단: [차단된 문제]

---

## 품질 체크리스트

- [ ] QUALITY_SCORE.md 기준 충족
- [ ] RELIABILITY.md 테스트 요구사항 충족
- [ ] 관련 문서 업데이트
- [ ] Cross-link 검증

---

## 완료 정의 (Definition of Done)

- [ ] 모든 성공 기준 충족
- [ ] 품질 기준 충족
- [ ] 문서화 완료
- [ ] Review 완료 (에이전트/인간)
- [ ] Main 브랜치 머지

---

*이 문서는 exec-plans/active/ 또는 exec-plans/completed/에 위치*
