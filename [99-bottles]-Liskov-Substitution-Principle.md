# case 0과 default의 차이를 없애기

## 첫번째 구절
### 4.31: 0 and Default Cases Differ

* 마지막 부분인 'of beer on the wall'은 같다.
'bottles' -> container를 사용하면 됨
'No more' -> 해결해야 할 문제

* quantity를 사용하면 될 것 같지만, 문제가 있다.

'no more' !== 'No more'

'No more'은 표현이 다른 문제를 가지고 있어서 이 부분을 해결해야 함


### 4.32: Quantity Capitalized in 0 Case
* 이렇게 바꿔 보았다.
`${capitalize(this.quantity(number))}`

* 그런데 0를 제외한 경우 quantity의 리턴값이 string이 아니기 때문에 문제가 있다.
capitalize의 입력은 string이어야 하는데,
number가 1-99일때 quantity가 number를 리턴함

* 해결책1: 4.35: Default Branch Converts Result
   * 두 phrase를 같게 만들기 위해서 `.toString()`을 case0와 default에 모두 사용한다

* 해결책1이 가진 문제
   * 메세지 sender인 verse가 capitalize에게 메세지를 보내기 위해 몰라도 되는 것을 알아야 한다.
      * 어떤 것이든 capitalize를 사용하려면 string으로 바꿔줘야 한다는 것

> subtypes must be substitutable for their supertypes
서브타입은 수퍼타입을 대체할 수 있어야 한다.

* 여기서 원칙 하나를 소개한다.

### LSP 원칙

줄임말 | 원칙 | 개념
-- | -- | --
SRP | 단일 책임 원칙 (Single responsibility principle)|한 클래스는 하나의 책임만 가져야 한다.
OCP | 개방-폐쇄 원칙 (Open/closed principle)|소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀 있어야 한다.
LSP | 리스코프 치환 원칙 (Liskov substitution principle)|프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다.
ISP | 인터페이스 분리 원칙 (Interface segregation principle)|특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
DIP | 의존관계 역전 원칙 (Dependency inversion principle)|프로그래머는 추상화에 의존해야지, 구체화에 의존하면 안된다


* Liskov, in plain terms, requires that objects be what they promise they are. When using inheritance, you must be able to freely substitute an instance of a subclass for an instance of its superclass. Subclasses, by definition, are all that their superclasses are, plus more, so this substitution should always work.

* 상속을 사용할때, 서브 클래스가 항상 수퍼 클래스를 대체할 수 있어야 함을 이야기하고 있다.
서브 클래스는 수퍼 클래스 +@ 이기 때문에 이 대체는 항상 작동해야 한다.


* 이 원칙은 Duck types에도 적용된다.

<!--
이 부분 설명 보강하기
-->


> duck typing: duck의 역할을 하는 모든 객체는 duck의 API를 모두 구현해야 한다.
duck type에 해당하는 객체끼리 서로 대체할 수 있다.

[duck typing](https://en.wikipedia.org/wiki/Duck_typing)
```python
class Duck:
    def swim(self):
        print("Duck swimming")

    def fly(self):
        print("Duck flying")
```

* 원칙에서 중요한 것은 "계약"이다.
여기서는 verse라는 sender가 quantity의 메세지에 대한 결과값이 어떤지 보기 위해서 테스트를 하고 있다.
이렇게 sender가 return 타입에 대해 처리하게 하는 것은 규칙 위반이다.

* 현재 코드의 문제점

1. 다양한 리턴 타입을 sender가 알아야 함  

리턴 타입이 하나 -> sender가 리턴 타입에 대해 고려할 필요가 없음
**리턴 타입이 여러개 -> sender가 리턴 타입을 고려하여 각 타입에 대응해야 함**

2. toString을 거쳐야 할 필요가 있는지 체크하지 않고 실행하고 있음(비효율적임)

* 리턴을 일관되게 하는 계약을 잘 지키면 이런 문제가 사라진다.
-> 4.37 처럼 고치면 된다. 이제 quantity는 항상 capitalizable한 결과를 리턴한다
-> 4.38 verse 코드는 이렇게 바뀔 수 있음

* 첫번째 구절의 다른 부분은 차이가 없고 이제 bottles만 남았는데, 이것은 container로 바꾸면 된다.
-> 4.39 이제 첫번째 구절은 완전히 똑같다.

## 두번째 구절
* 지금까지 한 리팩토링들은 패턴이 있다.
   * 차이들을 작은 메세지로 치환함
* 아직 차이는 남아있지만 지금까지 사용한 방법들이 앞으로도 사용될 것이다.

### 4.40: 0과 default 브랜치의 두번째 구절의 차이
no more -> quantity 사용
bottles -> container 사용

## 세번째 구절
### 4.43: 0과 default 브랜치의 세번째 구절의 차이

* 유일한 공통점은 ', ' 콤마와 space이다.
* 즉 이를 제외한 모든 것이 다르다.

* 문자열이 얼마나 긴지는 중요한게 아니다.
* 두 가지가 반대편에 있다는 것은 하나의 컨셉을 반영하는데,
   1. 이 컨셉에 이름을 붙여야 한다.
   2. 그것을 드러낼 수 있는 메소드를 만든다.
   3. 차이를 메세지를 보내는 것으로 대체한다.

* 두 구절의 카테고리에 이름을 붙이기
   - 이 구절은 최근 맥주의 개수에 어떤 일이 일어났는지 이야기한다.
   - beer가 있다면 ? 하나를 마신다.
   - beer가 없다면 ? 사러 간다.

   - 상황에 따른 행동을 이야기함(action)

* 지금까지 차이를 없애기 위해 사용한 리팩토링 방식 리마인드

|smallest possible steps|
|---|
|Define a method for the concept.|
|Alter it to return one of the differences.|
|Replace that difference with a message send.|
|Add the number argument to the new method, with appropriate default. Implement the conditional.|
|Pass the number argument from the current sender.|
|Send the message from the other branch, this time including the number argument. Clean up.|

* 지금까지 만든 메서드들은 처음의 switch 구문의 형태이다.

* 이것이 명백해지면, 다음과 같이 한번에 메서드를 만들어 낼 수 있다.

* 4.44 처럼 action 메서드를 만들면 세번째 구절도 차이가 없다.

이렇게 갑자기 만든다고?
이전 챕터에서 container를 만들다가 망할 뻔했다. 그러니까 하지 말라고 했던 일을 다시 하라고 말하는 것처럼 들리는데
그것과 이것은 다르다.

왜냐면 그때는 작은 스텝으로 문제를 해결하는 법을 몰랐으니까.
지금은 flocking rules, refactoring bit by bit 등을 사용하면서 여러 구절을 같게 만드는 연습을 한 후니까
패턴을 알 것이다.
그러면 이제는 이 정도의 청크로 작업해도 괜찮다.


그런데 크게 작업하기 시작했을때 test가 fail한다면 다시 뒤로 가서 조금씩 작업해라


## 4번째 구절

### 지금까지 한 것
* container, pronoun, quantity, action를 만들고 역할을 부여함
* switch 구문을 제거하기 위한 horizontal refactoring이 거의 끝났다.

* 마지막 차이가 남아있다. 이 것을 해결하면서 기대하지 못한 추상화를 찾기 위한 flocking rules의 힘을 알게될 겁니다.

### 4.46 현재 상황

4번째 구절의 뒷 부분은 같습니다.(of beer on the wall)
bottles도 container를 이용할 수 있습니다.
그러면 남는 것은 99입니다.

quantity를 이용할 수 있을까요?
* 4.47처럼 quantity를 사용할 수 있는데요
   * 테스트는 통과하지만 옳은 추상화 인가요?
   * 아니오 -> 이유를 찾아봅시다


* 4.47이 좋지 않은 이유
   * 4.48: 추상화의 일관성을 해칩니다
      * 브랜치의 개수가 달라짐
      * beers의 개수로서 유효하지 않은 -1을 체크합니다  

* 몇가지 질문을 해봅시다
1. quantity 메소드의 역할은 무엇인가
2. 네번째 구절을 완전히 똑같이 못하더라도 비슷하게라도 만드는 방법은 없을까?

<details>
<summary>1에 대한 답</summary>
<div markdown="1">
    <br>
    <div align=center>
   <p>1. 숫자에 따라서 어떤 것을 불러야하는지 알려준다(number -> string)</p>
        </div>  
    <br>
</div>
</details>

* song과 verse 메소드 관계를 다시 살펴보면(4.49) 노래가 99부터 0까지 아래로 진행된다는 걸 알 수 있다.
그런데 이 노래는 사실 0까지 간다고 끝나는게 아니라 영원히 부를 수 있다.

* 99라는 4번째 구절의 마지막 숫자 부분은 미묘한 차이를 가지게 되는데, 어떻게 해결할 지 모른다면 한번에 해결하려고 하지말고 조금씩 비슷하게 만들어보자.

* 일단 지금 존재하는 코드를 이용해서 네번재 구절을 비슷해 보이게 만들자. 그러다 보면 quantity에 99를 넣어줘야 한다는 사실을 알게 될 것이다.(4.51)

* container도 사용하도록 바꾸고 나면 코드는 이렇다.(4.52)

* 이제 99가 number-1과 같은 컨셉을 나타내도록 해야한다.

### 새로운 메서드 만들기

input|output
|--|--|
50|49
5|4
1|0
0|99

















