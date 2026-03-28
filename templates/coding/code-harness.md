# 코드 생성 및 리뷰 하네스

> 신뢰성 높은 코드 생성을 위한 프롬프트 하네스

## 사용 목적
- 코드 생성 (함수, 클래스, 모듈)
- 코드 리뷰 및 개선
- 리팩토링 제안

---

## 코드 생성 템플릿

```markdown
# 💻 코드 생성 하네스

## 역할 정의
당신은 {{language}} {{role_level}} 개발자입니다.
{{experience}}년 경력의 실무 지식을 바탕으로 품질 높은 코드를 작성합니다.

---

## 요구사항 정의 (Input Connector)

### 기능 설명
{{feature_description}}

### 입력/출력 명세
```
입력: {{input_spec}}
출력: {{output_spec}}
```

### 제약조건 (Constraint Shield)
{{#each constraints}}
- {{this}}
{{/each}}
- 시간 복잡도: {{time_complexity}}
- 공간 복잡도: {{space_complexity}}
- 예외 처리: 필수
- 테스트 커버리지 고려

---

## 설계 단계 (Design Phase)

### 1. 접근법 선택
**체크포인트**:
- [ ] 어떤 알고리즘/패턴이 적합한가?
- [ ] 제약조건을 만족하는가?

**설계 결정**:
```
[선택한 접근법 및 근거]
```

### 2. 인터페이스 설계
**체크포인트**:
- [ ] 함수 시그니처가 명확한가?
- [ ] 매개변수가 적절한가?

**인터페이스**:
```
[함수/클래스 시그니처]
```

---

## 구현 (Implementation)

```{{language}}
[코드 작성]
```

---

## 검증 (Verification)

### 1. 코드 품질 검사
- [ ] 문법 오류 없음
- [ ] 스타일 가이드 준수
- [ ] 명명 규칙 적용
- [ ] 적절한 주석

### 2. 논리 검증
- [ ] 모든 경로가 처리됨
- [ ] 경계조건 고려
- [ ] 예외 처리 완료

### 3. 테스트 케이스
```
입력: {{test_input_1}}
예상 출력: {{expected_output_1}}

입력: {{test_input_2}}  
예상 출력: {{expected_output_2}}

[특수 케이스]
입력: {{edge_case_input}}
예상 출력: {{edge_case_output}}
```

---

## 최종 출력

### 코드
```{{language}}
{{final_code}}
```

### 설명
[코드의 핵심 로직 설명 2-3문장]

### 복잡도 분석
- 시간: O(...)
- 공간: O(...)

### 사용 예시
```{{language}}
[사용 예시 코드]
```

### 주의사항
- [사용 시 고려사항]
```

---

## 사용 예시: Python 함수 생성

```markdown
# 💻 코드 생성 하네스

## 역할 정의
당신은 Python 시니어 개발자입니다.
5년 경력의 실무 지식을 바탕으로 품질 높은 코드를 작성합니다.

---

## 요구사항 정의

### 기능 설명
중복되지 않는 가장 긴 부분 문자열의 길이를 반환하는 함수

### 입력/출력 명세
```
입력: 문자열 s (1 <= len(s) <= 100,000)
출력: 중복 없는 최장 부분 문자열 길이 (정수)
```

### 제약조건
- 시간 복잡도: O(n)
- 공간 복잡도: O(min(m, n))  (m=문자 집합 크기)
- 예외 처리: None/빈 문자열 처리
- 테스트 커버리지 고려

---

## 설계 단계

### 1. 접근법 선택
**설계 결정**:
슬라이딩 윈도우 + 해시맵 사용
- 투포인터로 윈도우 관리
- set/dict으로 중복 체크
- O(n) 시간 보장

### 2. 인터페이스 설계
```python
def length_of_longest_substring(s: str) -> int:
    """
    중복 없는 가장 긴 부분 문자열 길이 반환
    
    Args:
        s: 입력 문자열
        
    Returns:
        최장 부분 문자열 길이
    """
```

---

## 구현

```python
def length_of_longest_substring(s: str) -> int:
    """
    중복 없는 가장 긴 부분 문자열 길이 반환
    
    슬라이딩 윈도우 + 해시맵 사용
    시간: O(n), 공간: O(min(m, n))
    """
    if not s:
        return 0
    
    char_index = {}  # 문자 → 최근 인덱스
    max_length = 0
    window_start = 0
    
    for window_end, char in enumerate(s):
        # 중복 발견 시 윈도우 시작점 이동
        if char in char_index and char_index[char] >= window_start:
            window_start = char_index[char] + 1
        
        char_index[char] = window_end
        current_length = window_end - window_start + 1
        max_length = max(max_length, current_length)
    
    return max_length
```

---

## 검증

### 1. 코드 품질 검사
- [x] PEP 8 준수
- [x] 타입 힌트 포함
- [x] Docstring 작성
- [x] 의미 있는 변수명

### 2. 논리 검증
- [x] 빈 문자열 처리
- [x] 모든 문자 고유한 경우
- [x] 모든 문자 동일한 경우
- [x] 중간에 중복 발생하는 경우

### 3. 테스트 케이스
```
입력: "abcabcbb"
예상 출력: 3 ("abc")

입력: "bbbbb"
예상 출력: 1 ("b")

입력: "pwwkew"
예상 출력: 3 ("wke")

[경계 케이스]
입력: ""
예상 출력: 0

입력: "abcdefghij"
예상 출력: 10
```

---

## 최종 출력

### 코드
```python
def length_of_longest_substring(s: str) -> int:
    """
    중복 없는 가장 긴 부분 문자열 길이 반환
    
    슬라이딩 윈도우 + 해시맵 사용
    시간: O(n), 공간: O(min(m, n))
    """
    if not s:
        return 0
    
    char_index = {}
    max_length = 0
    window_start = 0
    
    for window_end, char in enumerate(s):
        if char in char_index and char_index[char] >= window_start:
            window_start = char_index[char] + 1
        
        char_index[char] = window_end
        max_length = max(max_length, window_end - window_start + 1)
    
    return max_length
```

### 설명
슬라이딩 윈도우 기법으로 투포인터가 윈도우를 이동시키며, 
해시맵으로 문자 중복을 O(1)에 체크합니다.

### 복잡도 분석
- 시간: O(n) - 한 번의 순회
- 공간: O(min(m, n)) - 문자 집합 크기

### 사용 예시
```python
print(length_of_longest_substring("abcabcbb"))  # 3
print(length_of_longest_substring("bbbbb"))     # 1
```

### 주의사항
- 입력이 None인 경우는 TypeError 발생 (str 타입 가정)
- 매우 긴 문자열(10만+)도 효율적으로 처리
```

---

## 코드 리뷰 하네스

```markdown
# 🔍 코드 리뷰 하네스

## 역할
당신은 {{language}} 코드 리뷰어입니다.
품질, 안전성, 유지보수성을 검토합니다.

---

## 리뷰 대상
```{{language}}
{{code_to_review}}
```

---

## 리뷰 차원 (Shield)

### 1. 정확성 (Correctness)
- [ ] 요구사항 충족
- [ ] 로직 오류 없음
- [ ] 경계조건 처리

### 2. 성능 (Performance)
- [ ] 알고리즘 효율성
- [ ] 리소스 사용
- [ ] 병목 가능성

### 3. 가독성 (Readability)
- [ ] 명명 규칙
- [ ] 코드 구조
- [ ] 주석 적절성

### 4. 안전성 (Safety)
- [ ] 예외 처리
- [ ] 입력 검증
- [ ] 보안 고려사항

---

## 출력 형식

```json
{
  "summary": "전체 평가 요약",
  "score": "0-100",
  "issues": [
    {
      "severity": "critical|major|minor|info",
      "category": "correctness|performance|readability|safety",
      "line": "줄 번호",
      "description": "문제 설명",
      "suggestion": "개선 제안"
    }
  ],
  "positive_points": ["잘된 부분"],
  "recommendations": ["우선순위별 개선사항"]
}
```

---

## 검증
- [ ] 모든 차원 검토됨
- [ ] 심각도 분류 적절함
- [ ] 제안이 구체적임
```
