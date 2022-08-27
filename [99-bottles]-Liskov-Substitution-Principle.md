## 지금까지의 과정 Recap


```
                          ⬇️
[ 새로운 요구사항 ] ----- [ 리팩토링 ] ---- [ 새로운 기능 추가 ] 
```

* verse 메소드의 switch 문의 케이스들의 차이점을 없애 나가는 중
(지난 시간에 1까지 없앴음) 

* 남은 것: case 0

# case 0과 default의 차이를 없애기

## 첫번째 구절 => `No more`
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

* 그런데 quantity의 리턴값을 생각해보자.(4:34)
```js
quantity(number) {
    if (number === 0) {
      return 'no more';
    } else {
      return number;
    }
  }
```
* 0: string
* 0를 제외한 경우: string이 아님

capitalize의 입력은 string이어야 하는데 어떤 경우에는 quantity의 리턴값이 string 아님 

* 해결책1: 4.35: quantity의 리턴값을 string으로 만들어줌
   * 두 phrase를 같게 만들기 위해서는 `.toString()`을 case0와 default에 모두 사용해야 함(4:36)

* 해결책1이 가진 문제
   * 메세지 sender인 verse가 capitalize에게 메세지를 보내기 위해 몰라도 되는 것을 알아야 한다.
      * 어떤 것이든 capitalize를 사용하려면 string으로 바꿔줘야 한다는 것


* 여기서 원칙 하나를 소개한다.

### LSP 원칙 - SOLID 원칙 중의 하나

줄임말 | 원칙 | 개념
-- | -- | --
SRP | 단일 책임 원칙 (Single responsibility principle)|한 클래스는 하나의 책임만 가져야 한다.
OCP | 개방-폐쇄 원칙 (Open/closed principle)|소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀 있어야 한다.
LSP | 리스코프 치환 원칙 (Liskov substitution principle)|프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다.
ISP | 인터페이스 분리 원칙 (Interface segregation principle)|특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
DIP | 의존관계 역전 원칙 (Dependency inversion principle)|프로그래머는 추상화에 의존해야지, 구체화에 의존하면 안된다

> subtypes must be substitutable for their supertypes
서브타입은 수퍼타입을 대체할 수 있어야 한다.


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
1. 다양한 리턴 타입을 sender가 알아야 함(리턴 타입이 일관되지 않아 생기는 문제)  
2. toString을 거쳐야 할 필요가 있는지 체크하지 않고 실행하고 있음(case 0에도 실행함, 비효율적임)

* 리턴을 일관되게 하는 계약을 잘 지키면 이런 문제가 사라진다.
-> 4.37 처럼 고치면 된다. 이제 quantity는 항상 capitalizable한 결과를 리턴한다
-> 4.38 verse 코드는 이렇게 바뀔 수 있음


## 두번째 구절 => 리팩토링의 패턴
* 지금까지 한 리팩토링들의 패턴: 차이 => 작은 메세지로 치환
* 같은 방법이 앞으로도 사용될 것이다.

### 4.40: 0과 default 브랜치의 두번째 구절의 차이
no more -> quantity 사용
bottles -> container 사용

## 세번째 구절
### 4.43: 0과 default 브랜치의 세번째 구절의 차이

* 유일한 공통점은 ', ' 콤마와 space이다.
* 즉 이를 제외한 모든 것이 다르다.

* 문자열이 얼마나 긴지는 중요한게 아니다.
* 두 가지가 반대편에 있다는 것은 하나의 컨셉을 반영한다.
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

* 작은 스텝으로 문제를 해결하는 법을 안다.
* flocking rules, refactoring bit by bit를 충분히 연습함
* 그러면 이제는 이 정도의 청크로 작업해도 괜찮다.

* 그런데 크게 작업하기 시작했을때 test가 fail한다면 다시 뒤로 가서 조금씩 작업해라

## 4번째 구절

### 지금까지 한 것
* container, pronoun, quantity, action를 만들고 역할을 분명히 함
* switch 구문을 제거하기 위한 horizontal refactoring이 거의 끝났다.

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

<!--
수학적으로 봤을때
successor은 한단계 높은 방향으로의 다음 숫자이고
predecessor은 낮은 방향으로의 다음 숫자이다

숫자에 대한 default 방향을 위로 생각하는 사람들의 직관을 보여준다

그런데 verse에서는 반대로 흘러간다. 0다음이 99인 것을 제외하고는 다음 숫자가 더 적다
그래서 successor를 사용하되, 더 높은 레벨로 간다기 보다 뒤이어 오는 숫자로 개념을 정의할 필요가 있다.

-->

'다음 숫자'

successor 개념이 추상적이기 때문에 단계를 잘 나누어 수행되어야 한다.

먼저 메서드를 만들고
디폴트 브랜치에 대한 값을 리턴하도록 만들자 -> 4.53
그리고 디폴트 브랜치에서 해당 메서드를 사용하도록 바꾸자 -> 4.54

successor가 0에도 작동할 수 있도록 수정 -> 4.55
브랜치 0에서도 해당 메소드를 사용하도록 바꾼다 -> 4.56


이제 0브랜치와 디폴트 브랜치의 구절이 모두 동일하다. -> 4.57

* quantity와 successor를 분리하는 것이 각 메소드가 하나의 책임을 가질 수 있게 한다.
* 컨셉을 섞지 않고 잘 나누는 것이 중요하다(단일 책임 원칙)
   - quantity: 어떤 숫자에 대해서 어떤 가사를 부를 것인지 결정하는 것
   - successor: 다음에 불릴 구절을 결정하는 것


이 두가지를 혼동한다면, 결과적으로 만들어진 메소드는 이해하기 힘들것이다.

<!--
나중에 리팩토링 하기가 더 어려울 것 이다.
하나의 아이디어를 가진 코드에 변화를 주려는 시도가 다른 아이디어를 깨뜨릴 수 있다. 
-->
* 적용되는 모든 곳에서 추상화를 참조해야한다. 
<!--
4.9 추상화에 의지하기

추상화는 유익하다.
- 코드를 한 곳으로 통합(메소드)하여 고치기 쉽게 한다
- 이 통합한 코드에 이름을 붙이고, 아이디어에 접근하는 지름길로 그 이름을 사용할 수 있다
- 그 외에도 미묘하게 도움이 된다 -> 추상화는 당신의 코드가 아이디어에 의존하고 있는 곳을 알려준다
   이 마지막 부분의 효과를 보려면 이것이 적용되는 모든 곳에서 추상화를 참조해야한다. -> 어디는 쓰고 어디는 안쓰고 그러지 말라는 뜻


위의 코드를 분석해보면 ${this.container(number-1)} 
이 부분에서는 0case에서 number-1이라는 입력이 -1이 된다. 이것은 false 브랜치에 해당해서 bottles를 반환하는데
이 코드가 테스트를 통과하는 것은 설계한 것이 아니라 우연이다

해당 구절에서는
다음 구절의 컨테이너를 원한다(0이라면 99에 대한 ‘bottles’)
이제 추상화를 고수해서 number-1번의 모든 것을 successor로 대체해야한다. -> 4.58

모든 코드가 같다 -> 4.59

이 템플릿이 모든 경우에 작동하는지 볼가요? switch문 위에 복사해서 붙여넣어 봅시다 -> 4.60

테스트 후 녹색이 뜨면 switch문을 삭제하면 되고
레드가 뜬다면 방금 복사한 부분을 지워서 쉽게 다시 녹색으로 돌아갈 수 있다
-->
4.61 -> 드디어 완성되었습니다


이것으로 전체 리팩토링이 완료됩니다

switch statement -> single template(작고 일관성을 가진 추상화를 참조하는)
파렴치한 그린보다 나아졌을까요?
<!--
매트릭스에 따르면 더 나쁘다고 한다
우리가 한것은 하나의 조건문(conditional)을 여러개로 바꾸었고 55%의 코드를 추가했다

하지만, 이런 점수에도 불구하고 이 코드가 더 좋다
-->
정적 분석 도구로는 판단할 수 없는 개선이 있었다

container, pronoun, quantity, action, successor라는 개념은 이전의 모든 버전에서 드러나지 않았던 개념이지만
지금 이 코드에서는 보이고, 따로 분리 되었다 => 숨은 추상화 발굴

이번 장에서는 3장에서부터 시작된 리팩터링을 완료함

### flocking rules

* 전체 문제를 이해할 필요없이 규칙을 반복 적용하면 추상화가 드러난다


---

다음으로 넘어가기 전에 고려할 질문: 다른 프로그래머가 파렴치한 그린에서 flocking rules를 따라서 리팩토링한다면, 결과는 같을까?
같을거라고 말하면서 이것이 큰 가치라고 말함

다음 챕터에서 우리는 six-pack으로 돌아갑니다.


```
                                             ⬇️                     
[ 새로운 요구사항 ] ----- [ 리팩토링 ] ---- [ 새로운 기능 추가 ] 
```

### point
* quantity & successor => 단일 책임 원칙(메소드의 책임을 섞지 않는 것)
* quantity의 일관적인 리턴 => 리스코프 치환 원칙의 일반적인 적용
* flocking rules를 반복해서 추상화를 뽑아내는 것(차이를 메소드로 만들기)
* 추상화의 일관성을 유지하는 것(quantity에서 브랜치 개수를 유지했던 것)












 
















