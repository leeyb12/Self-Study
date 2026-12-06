# Chapter 15 LINQ
## LINQ의 개념과 기본 구조
> "LINQ(Language Integrated Query)는 C# 언어에 통합된 데이터 질의 기능으로, SQL과 프로그래밍 언어를 결합해 데이터 집합에서 원하는 데이터를 효율적으로 조회할 수 있도록 한다."
- LINQ는 SQL의 데이터 질의 기능을 프로그래밍 언어 내부에 통합한 기능
- DBMS 프로그래밍 시 SQL과 C# 또는 자바 같은 언어를 함께 알아야 하는 번거로움을 해소
- 데이터 질의란 데이터 집합에서 원하는 데이터를 찾는 작업을 의미
- 데이터 질의의 3가지 기본 요소
  - From: 어떤 데이터 집합에 질의할지 지정
  - Where: 어떤 조건으로 필터링할지 지정
  - Select: 어떤 항목을 선택할지 지정

## 전통적 C# 제어문과 LINQ 비교 예시 
| 구분 | 전통적 C# 코드 | LINQ 코드 |
|------|----------------|-----------|
| 데이터 원본 | 배열(<mark>arrProfile</mark>)에 5개의 프로파일 객체 할당 | 같은 배열을 데이터 소스로 사용 |
| 필터링 조건 | <mark>foreach</mark>문 + <mark>if</mark>문으로 키가 175 미만인 것 추출 | <mark>from p in arrProfile where p.Height < 175</mark> |
| 정렬 | <mark>Sort</mark> 메서드 + <mark>Comparison</mark> 대리자 사용 | <mark>orderby p.Height</mark> (오름차순 기본) |
| 결과 저장 | 별도 리스트에 추가 후 정렬 | LINQ 쿼리 결과를 변수에 바로 할당 |
| 코드 길이 및 가독성 | 상대적으로 길고 복잡 | 간결하고 명확함 |

- Comparison 대리자: 두 값을 비교하여 -1, 0, 1을 반환해 정렬 기준으로 사용

## LINQ 주요 절과 연산자 
| 절/메서드 | 역할 및 설명 | 예시 |
|-----------|--------------|------|
| <mark>from</mark> | 데이터 원본 지정, 범위 변수 선언 | <mark>from n in numbers</mark> |
| <mark>where</mark> | 조건에 따른 필터링 | <mark>where n % 2 == 0</mark> (짝수 필터링) |
| <mark>orderby</mark> | 정렬, 기본은 오름차순(<mark>ascending</mark>), 내림차순은 <mark>descending</mark> | <mark>orderby p.Height descending</mark> |
| <mark>select</mark> | 최종 결과 항목 선택, 무명 형식(익명 타입) 가능 | <mark>select new { p.Name, p.HeightInInches } |
| <mark>group by</mark> | 그룹화, 특정 기준으로 데이터 분류 | <mark>group p by p.Height < 175 into g</mark> |
| <mark>join</mark> | 내부 조인, 두 데이터 원본의 특정 필드 값이 일치하는 데이터 결합 | <mark>join b in arrProduct on a.Name equals b.Name</mark> |
| <mark>DefaultIfEmpty()</mark> | 외부 조인에서 조인 결과가 없을 때 빈 값을 삽입 (Left Outer Join 구현) | <mark>join ... into temp from t in temp.DefaultIfEmpty()</mark> | 

## LINQ 예제 해설
### 1. 범위 변수와 필터링
- 범위 변수는 <mark>from</mark> 절에서 데이터 원본의 각 요소를 대표하는 변수
- <mark>where</mark> 절에 조건식을 넣어 필터링 수행
- 예: 1~10에서 짝수만 필터링 후 오름차순 정렬
```cs
var result = from n in numbers
             where n % 2 == 0
             orderby n
             select n;
```

### 2. 프로파일 배열 필터링 및 정렬
- <mark>arrProfile</mark> 배열에서 키(<mark>Height</mark>)가 175 미만인 연예인 필터링
- <mark>orderby</mark>로 키 순서대로 정렬
- 필터링 결과: 김태희, 고현정, 하동훈 등
```cs
var filtered = from p in arrProfile
               where p.Height < 175
               orderby p.Height
               select p;
```

### 3. <mark>select</mark>를 이용한 무명 형식 생성
- 특정 필드만 추출하거나 새로운 프로퍼티 계산 가능
- 예: 이름과 인치 단위 키(height * 0.393)를 포함하는 객체 생성
```cs
var result = from p in arrProfile
             select new { p.Name, HeightInInches = p.Height * 0.393 };
```
- 결과 컬렉션 타입: <mark>IEnumerable<무형 형식></mark>

## 그룹화(GroupBy)
- 특정 기준으로 데이터 분류
- 예: 키가 175 미만인 그룹, 이상인 그룹 두 개로 분리
```cs
var groups = from p in arrProfile
             group p by p.Height < 175 into g
             select new { Key = g.Key, Profiles = g };
```
- 결과는 <mark>Key</mark>(조건 만족 여부)별로 그룹화된 컬렉션

## 조인(Join) 연산
### 1. 내부 조인 (Inner Join)
- 두 데이터 원본에서 특정 필드가 일치하는 데이터만 결합 (교집합)
- 예: A(이름, 키), B(이름, 출연작) 두 컬렉션에서 이름 기준 매칭 후 결합
```cs
var joinResult = from a in arrProfile
                 join b in arrProduct on a.Name equals b.Name
                 select new { a.Name, b.Work, a.Height };
```
- 결과: 이름, 출연작, 키가 한 객체에 포함된 컬렉션

### 2. 외부 조인 (Left Outer Join)
- 기존 데이터 원본(A)를 모두 포함하고, 매칭되는 데이터(B)가 없으면 빈 값(null) 포함
- 구현 절차
  1. 조인 수행 후 임시 컬렉션 생성
  2. <mark>DefaultIfEmpty()</mark> 사용해 빈 값을 삽입
  3. 다시 범위 변수 추출 및 최종 결과 생성
```cs
var leftJoin = from a in arrProfile
               join b in arrProduct on a.Name equals b.Name into temp
               from t in temp.DefaultIfEmpty()
               select new { a.Name, Work = t?.Work, a.Height };
```
- <mark>t?.Work</mark>는 <mark>t</mark>가 null일 수 있어 안전하게 접근하는 구문

<br>
<hr>
LINQ는 데이터 집합에서 조건에 맞는 데이터를 추출하고 정렬, 그룹화, 조인하는 기능을 프로그래밍 언어 내부에 자연스럽게 통합하여, 복잡한 데이터 처리 과정을 간결하고 직관적인 코드로 구현할 수 있게 만든다. 데이터 원본 지정, 조건 필터링, 결과 선택과 같은 기본 절들이 조합되어 다양한 데이터 질의가 가능하며, 내부 조인과 외부 조인으로 여러 데이터 간 관계를 명확히 표현한다. 무명 형식과 그룹화 기능은 복합적인 데이터 구조를 쉽게 다루도록 하며, 쿼리 결과의 타입 추론을 통해 컴파일 시점에 데이터 타입을 정확히 결정한다.