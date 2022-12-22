## 3.3 proofs involving quantifiers
* 한정자를 포함하여 증명하기

### 모든 x에 대하여
* Goal이 ∀x(P(x) → Q(x))꼴인 경우
   * P(x)를 참이라고 가정하고 Q(x)를 증명한다.
* 한정자 없이 증명 연습했던 것과 크게 다르지 않다.

### 적어도 하나의 x에 대하여
* 위와 다르게 여기서 x는 임의의 값이 아니다.

* Goal이 ∃xP(x)꼴인 경우의 step
   * 먼저 P(x)를 충족하는 x값을 찾는다.(x를 어떤 값으로 가정)
   * P(x)를 증명한다.

* P(x)를 충족하는 x값을 찾는 방법?
   1. P(x)를 true로 가정하고 x가 어떤 값이어야 하는지 알아내는 방법
   2. trial and error
   3. guessing ...
   * 이렇게 방법의 틀이 정해져 있지 않은 이유는 증명만 하면 되지 일일이 증명을 어떻게 했는지 설명할 필요가 없기 때문

* 그냥 봐서는 Goal을 true로 만드는 값으로 무엇을 넣어봐야 할지 모르겠을 때
   * Givens를 면밀히 살펴본다.
   * 예시1. Givens의 꼴이 ∃xP(x)일때
|Givens|Goal|
|---|---|
|∃xP(x)|∃yQ(y)|
* 이러한 Givens의 꼴은 이 요소가 존재하는 목적을 말해준다.
* x0라는 Givens를 만족하는 값을 가정해보자.
* 그러면 이렇게 나타낼 수 있다 => P(x0)
* 이 식을 true로 가정한다.
* P(x0) === true
* 이 x0는 Goal을 true로 만들어주는 (∃yQ(y) === true) y를 찾기 위한 알맞은 값이 될 수 있다.

## Givens의 form 활용하기

### existential instantiation: 실존적 실체화
* ∃xP(x)꼴의 Given
* 방금 x0라는 새로운 variable을 만듦으로써 P(x0)를 참이라고 가정할 수 있게 되었다.
* 이러한 추론규칙을 existential instantiation이라고 한다.
* x에 들어갈 값을 특정하지는 않고 => Goal이 ∃xP(x)일 때와는 다른 점
* 그저 P(x0)가 참이라고 가정하기 위한 표현임


### universal instantiation: 보편적 실체화
* ∀xP(x)꼴의 Given
* 위의 경우와 달리 보편적 실체화는 바로 적용할 수가 없고, Given을 true로 만드는 값 a를 떠올려야 한다.
* 만약에 아직 a를 알지 못한다면 ∀x(P(x) → Q(x))와 같은 식을  P(a) → Q(a)로 표현할 수 있다.
* 그러나 이 경우에도 P(a)나 !Q(a)가 옳다는 사실을 증명하지 못하면 그리 쓸모는 없다.
* 계속해서 a의 힌트를 찾거나 P(a), !Q(a)를 증명해야 함

### 3.3.4 집합족 문제
* families of sets: 집합들을 원소로 하여 구성된 집합족
* power set(멱집합)의 부분집합

* 논리적 분석은 가장 나중으로 미루고 항상 하던 것처럼 구조를 먼저 바꾼다.
* Goal에 조건문이 있으므로 이것을 분리하여 앞부분을 Givens로 뺀다.







