## 9.2 Bottles 테스트는 Bottles 클래스에 대한 것만 테스트하도록 바꿈

하지만 아직 나중의 독자들을 위한 핵심 정보들을 주지 못하고 있다.

* BottleVerse의 이름 변경하기
테스트를 작성하면 코드를 더 잘 이해할 수 있다.
뭐라고 하는지 모르겠지만 verse를 테스트 하겠다고 함
그러려면 number를 선택하고 test의 name을 지어야한다.
이름 짓는 것은 중요하지만 도메인에 대한 이해가 잘 안되었으면 일단은 대충 짓고 넘어가도 된다.

첫 시작이 99니까 숫자로 99를 고르는 것은 말이 된다.

이름이 더 많은 정보를 주도록 바꿔봄(99, 3에 대한 테스트)
- 지금은 그냥 대충 지어놓은 상태
- 그런데 원래는 이러한 정보들을 보여줘야 한다.
   - 무슨 테스트인지 => verse
   - 규칙이 있음을 => rule
   - 대부분의 가사들에 적용됨을 => general
   - range와 관련됨을(하나는 upper, 하나는 lower bound) => upper, lower bound

=> verse general rule upper bound
=> verse general rule lower bound

이제는 BottleVerse의 테스트가 각 lyrics의 케이스를 커버하며서 테스트하고 있다.

테스트는 일관성 있고 완전해야한다.
지금 테스트는 0,1,2가 특별함을 보여주지만,
six pack으로 인해 특별해진 6,7을 보여주지 않는다.
이것도 추가해야한다.


## 9.3 Seeking Context Independence

* context란 무엇인가?
오브젝트의 문맥이란 그것을 둘러싼 환경이다. 정확히 필요한 것들을 갖춘 것이 환경이다.
object가 context로부터 독립적일때 더 유용하다.

<<Bottles 클래스의 테스트에 대해서 문맥을 줄여보는 연습>>
예를 들어 여기서 Bottles라는 이름은 좀더 제너럴하게 바뀐 클래스의 사용법을 반영 못하고 있다.
=> CountdownSong

<<pattern names>>
Decorator, Adapter, Enumerator, and so on
의 단점에 대해서 말함

=>  don’t-include-pattern-names-in-class-names rule.

Rules exist to save money


=> put-domain-behavior-on-instances rule

그런데 test 코드는 변화 가능성보다는 어떤 역할을 하는지를 알려주는게 더 중요하다.
이렇게 Fake Template을 사용하면, 테스트를 더 분명히 보여줄 수 있다.(less noise)

그리고 각 verse에 대한 테스트가 있으므로, 더 이상 여러 range를 테스트할 필요가 없다.
(0-2가 다른 verse들과 다르다고 하더라도)

모든 테스트는 정보를 주어야 하고, 의미없는 나열은 읽는 사람의 비용을 증가시킨다.

## 9.4

