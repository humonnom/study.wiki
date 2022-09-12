## 지난 시간(6장 1~3까지)
- BottlesNumber0, BottlesNumber1 생성

## 남은 과제
- successor의 일반화된 리스코프 원칙 위반
(예상되는 리턴을 하지 않는 것)

## successor 리팩토링

- 예상대로 객체를 리턴한다면?
```js
 const nextBottleNumber = bottleNumber.successor();
```

- 예상하는 대로 BottleNumber 객체를 반환하지 않기 때문에 직접 변환 해주어야한다.
```js
const nextBottleNumber =
this.bottleNumberFor(bottleNumber.successor());
```

- 이런 위반은 응용 프로그램이 복잡해지면 사용되는 곳이 많아지기 때문에 더 해가 된다
코드에 변화를 주는데 어려움을 증가시키고 종속성을 만든다

|객체를 리턴(리스코프 원칙을 지키는 경우)|
|---|
|종속성 ⬇️|
|단순함|

### successor history
- 챕터4: 생성
   - successor가 처음 만들어졌을때는 숫자를 리턴하는 것이 리스코프 원칙에 위반되지 않았다.
   - 숫자를 리턴하는 것이 예상됨
- 챕터5: obsessed on the number argument를 치료하기 위해 BottleNumber가 도입됨
   - 그러나 successor 메소드는 primitive numbers를 리턴하는 상태 그대로 남음

이런 경우 코드는 한번에 고칠 수 없고 작은 단계를 통해 고쳐야 한다.

6.30: successor 관련 코드

- BottleNumber와 BottleNumber0의 successor에서 객체를 반환하도록 하려면, factory를 사용해야하는데 현재는 호출할 수 없다.

- 수정해야하는 곳
1. factory코드를 successor 메소드가 사용할 수 있는 곳으로 옮겨야한다.
2. successor 메소드가 factory를 사용하도록 바꾼다.
3. verse에서 successor 메소드의 리턴이 BottleNumber 객체임을 알게 한다.

### 1단계
- 어떤 위치로 옮길지? 여기서는 팩토리를 BottleNumber의 정적 메서드로 복사하는 것이 가장 적절하다.(6.31)
- 그리고 이름을 바꾼다(BottleNumberFor => for) 이제 메소드가 BottleNumber안에 있으므로 for만 남긴다.
   - BottleNumber.bottleNumberFor()이라고 사용하게 되는 중복(echo chamber)과 너무 긴밀한 결합을 피함
   - polymorphism을 지지한다. 
![image](https://oswalt.dev/assets/2021/06/with-without-polymorphism.png)
       - 예시: toString
          - Object 클래스가 toString default 메소드를 구현한다 그리고 많은 클래스들이 더 구체적인 toString을 구현한다(오버라이딩) 
          - default, 오버라이딩 된 메서드 모두 toString이라면 sender는 이 요청을 어떤 receiver에게 라도 자신있게 보낼 수 있다. 
          - 만약에 toString이라고 하지 않고 numberToString과 같은 식으로 over fit하게 지으면 sender는 이 이름도 알아야 하는 등 복잡성이 쓸데없이 증가한다.
          - for도 어떤 팩토리의 이름으로도 잘 작동하는 generic request이다. receiver의 타입에 상관없이 메세지를 보낼 수 있다. -> factory로 사용하는 클래스가 변경되어도 sender측에서는 바꿀 것이 없다.

- verse메소드에서 for 메소드 사용하기(6.32)

### 2단계
- successor 메소드가 factory를 사용하도록 변경
그런데 이렇게 바꾸면 테스트가 fail 할 것이다. 왜냐면 for 메소드는 숫자를 받길 원하는데, successor 메소드가 객체를 반환할테니까
- 둘다 한번에 고치지 않으려면, 일단은 factory가 두가지 종류의 인풋을 모두 처리하도록 하자(타입을 체크해서 number가 BottleNumber의 인스턴스인 경우 그대로 리턴)

- 이제 2단계를 수행할 수 있다.
- 모든 클래스의 successor 메소드를 변경하자

### 3단계
- verse가 successor의 리턴값을 객체로 예상할 수 있도록 변경(6.37)
- 한군데에서만 쓰이니까 변수로 만들 필요없이 6.38처럼 쓸 수 있다.
- guard clause 삭제하기

이렇게 Liskov violation을 바로 잡는 것은 oop에서, 특히 js같은 동적 타이핑 언어에서는 객체 끼리의 암시적 계약에 대한 신뢰에 의존하기 때문에 중요하다.
이 계약은 다른 객체에 보내는 메세지의 응답에 대한 기대와 실제로 리턴되는 결과에 대한 추정으로 구성된다.

> "기대하는 대로 작동하는 것"

이런 기대의 불일치는 polymorphism을 충분히 사용하지 않아서 나타난다.

## Making the Easy Change

- 리팩토링이 끝났는데, 코드가 six-pack 요구사항에 열려있을까? yes

- 새로운 class를 만들 시간 => BottleNumber6
- factory는 열려있지 않다. 숫자가 6일때, BottleNumber6를 리턴하도록 하자
(factory를 확장에 열리도록 하는 것에 대한 이점과 비용은 다음 챕터에서)

- 새로운 코드를 쓸거니까 TDD모드로 돌아가자

1. 실패하는 테스트 코드 작성하기(6.41)
- 6, 7일때의 verses를 수정하기

2. 테스트를 통과하도록 만들기
- 상속 지침에 따라 BottleNumber6를 만든다.
- 먼저, 빈 클래스를 만들고 container메소드를 만든다.
- factory를 업데이트(6 case 추가) => 그러고 나면 이제 단위는 제대로 나온다.
- quantity 메소드를 추가한다. => 테스트를 통과한다.

> "바꾸기 쉽게 만들고, 쉽게 바꾸어라" - 켄틑 벡

이 책의 대부분은 만들기 쉽게 하기 위한 고민을 했고, 그 노력이 성과를 거두어 쉽게 바꿀 수 있게 되었다.


다음으로 넘어가기 전에, 이렇게 해도 코드는 통과한다(6.46)
quantity, container의 의미를 toString과 비교해보라.
전자는 도메인의 두가지 기본적인 개념을 반영한다. 이것은 bottle numbers를 어떻게 사용하는지와 관계없이 항상 존재한다.

Bottles에서 BottleNumber를 분리하는 것이 99bottles of beer 노래에서 bottle number-ness를 분리한다.
BottleNumbers는 이제 독립된 객체이며, 추출된 문맥 이외에서 자유롭게 사용되어야 한다.

toString을 쓴 방법이 통과하는 이유는 BottleNumber6가 verse가 암시적으로 toString을 사용한다는 것을 알기 때문이다.
이 예상은 BottleNumber6가 발견된 컨텍스트와 결합시키고 이것은 새로운 컨텍스트에서 bottle number 클래스를 재사용하는 능력을 방해한다.

- 다른 bottle number 클래스들과 string을 도출하는 rule이 다르다.
- BottleNumber6의 quantity, container 메소드는 superclass와 같다.


이 챕터의 목표는 six-pack 요구사항에 열기 위한 코드 정리였다.
그것만 한게 아니라 다른 이슈들도 해결했다.

- data clump code 스멜을 잡았다.
- factory를 사용하도록 함(다형성)
- successor를 리스코프 원칙에 위배되지 않도록 수정

---
다음장: factory가 모든 경우에 best가 아니다.(앞에서 말한 것처럼 확장에 닫혀있다) 이것을 해결하자.



---
# polymorphism
## What is Polymorphism
- computer science에서는 같은 인터페이스를 통해, 다른 객체에 접근할 수 있는 것을 말한다.
- 각 객체는 인터페이스에 대해 고유한 독립적인 구현을 제공한다.
- oop의 core concepts 중의 하나

## 종류
- Ad hoc polymorphism (function overloading, operator overloading)
- parametic polymorphism
- subtyping: 상속을 통해 제공함


<!--
### polymorphic test
어떤 객체가 polymorphic한지 알려면? - simple test
- 여러개의 is-a를 통과하거나
- 여러개의 instanceof를 통과한다면

### JAVA의 경우
JAVA의 경우, 모든 클래스는 'Object' 클래스를 확장한다. 따라서 모든 오브젝트는 두개 이상의 instanceof를 통과하므로 polymorphic하다.

JAVA는 정적인 polymorphism, 동적인 polymorphism을 제공함
1. 정적 바인딩: parameters를 다르게 해야함 -> 컴파일러가 정적 바인딩 할 수 있음
2. 동적 바인딩: 런타임에 바인딩이 결정됨

-->
### 장점
polymorphism의 장점: 행동을 share 할 수 있다

---
참고
- [wiki](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
- [OOP Concepts for Beginners: What is Polymorphism](https://stackify.com/oop-concept-polymorphism/)

---







