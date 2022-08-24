
### 4.31: 0 and Default Cases Differ
* case 0과 default의 차이를 없애기

첫번째 구절: 'of beer on the wall'은 같다.
'bottles' -> container를 사용하면 됨
'No more' -> 해결해야 할 문제

quantity를 사용하면 될 것 같지만, 문제가 있다.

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

*** LSP 원칙

줄임말 | 원칙 | 개념
-- | -- | --
SRP | 단일 책임 원칙 (Single responsibility principle)|한 클래스는 하나의 책임만 가져야 한다.
OCP | 개방-폐쇄 원칙 (Open/closed principle)|소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀 있어야 한다.
LSP | 리스코프 치환 원칙 (Liskov substitution principle)|프로그램의 객체는 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야 한다.
ISP | 인터페이스 분리 원칙 (Interface segregation principle)|특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
DIP | 의존관계 역전 원칙 (Dependency inversion principle)|프로그래머는 추상화에 의존해야지, 구체화에 의존하면 안된다

