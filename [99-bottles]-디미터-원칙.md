## 8.6. Obeying the Law of Demeter : 디미터 법칙에 따르기

- 지난번: (8.5) BottleVerse를 템플릿으로 주입했는데 그 과정에서 이름을 BottleVerse -> verseTemplate으로 바꾸었다.
- 종속성 체인을 포함한 코드는 Low of Demeter를 위반할 수 있다.
- 이번 섹션에서는 그 법칙에 대해서 이야기한다.

### 8.6.1. Understanding the Law
- 8.19를 보면 verse 메소드가 알고 있어야 하는 것
   - this.verseTemplate가 생성자이고, new 키워드로 호출될 수 있음
   - argument로 number를 받는다는 것
   - 그렇게 호출한 생성자가 리턴한 객체의 lyrics 메세지를 보내야 한다는 것
   - 그 lyrics가 가사를 만들어 리턴한다는 것

이것들은 Bottles가 컨트롤하지 않지만 알아야하는 것들이다.
=> 다른말로 하면 종속성이라고 할 수 있다.

종속성은 약점이다.
만약에 verseTemplate이 바뀌면, Bottles에 영향을 끼치고, Bottles가 바뀌어야만 하는 상황이 된다.
종속성은 최소화 해야한다.

이제부터 그 작업을 해보자

어떤 종속성도 더해서 좋을 게 없지만, 그 중에서도 특별히 치명적인 것이 있다.
이 코드는 디미터의 법칙을 위반한다.

8.20 => bestFriend 종속성이 주입되었다고 가정한다.
return 문을 보면, 메세지의 체인이 이어지고 있다.

여기서 Foo가 알아야하는 것은
- pet 메세지는 bestFriend 객체로 보낼 수 있다.
- 이 메세지가 리턴한 객체로 preferredToy 메세지를 보낼 수 있다.
- 이 메세지가 리턴한 객체로 .. 등

맨처음에 Foo는 bestFriend 객체에게 메세지를 보내서 Pet객체를 리턴받는다.
이 경우에 bestFriend 객체를 Foo가 알고 있으므로, direct collaborator로 볼 수 있다.

여기까지는 좋은데
그 다음에 Foo가 하는 것은 리턴받은 Pet 객체로 preferredToy 메세지를 보내는 것이다.
Pet은 Foo의 direct collaborator가 아니다. 따라서 이 경우
Foo가 collaborator의 collaborator에게 의존한다고 볼 수 있다.

Toy에 의존하는 것은 collaborator의 collaborator의 collaborator에게 의존하는 것

지금은 작동하지만 좋은 코드가 아님을 다이어그램을 보면 알 수 있다.

이런식으로 코드를 짜면, 예상치못한 컨텍스트에서 Foo를 사용할 수 있는 능력이 떨어진다.
(Foo만 제공하는 것으로 요청을 수행할 수 없고, toy를 가진 Pet을 가진, Friend를 제공해야함)

이 메세지들은 Foo로 하여금 다른 객체들과 밀접하게 결합되도록 한다.
(모든 객체들이 이용가능해야 제대로 작동하기 때문에)

Foo를 재사용하려고 할때 이것은 명백해진다. 테스트는 많은 목적이 있지만, 얼마나 코드를 다시 쓰기가 쉬운지를 재현하는 역할도 한다. 밀접하게 커플링된 코드는 테스트하기 어렵다.
왜냐면 모든 테스트를 돌리기 위해 많은 context를 제공해야하기 때문이다.

이걸 차치하고서 또 나쁜 점이 있다.
메세지를 체이닝하는 것으로 요구사항을 만족시키면, 객체가 정말로 원하는게 무엇인지 알아채지 못한상태로 코드를 일하게 한다.
지금 이 예제의 경우, 메세지 체이닝이 길어지는 이유가 있는데, 그 이유가 아직 드러나지 않은 것이다.

이 프로그램은 추상화에 의존하는데, 작성자는 그 뜻을 알아도 나중에 읽는 사람은 모를 수 있다.
이것에 곧 이름을 붙여 해결해볼텐데, 그 전에 LoD의 정의에 대해 알아보자

[OOP: An Objective Sense of Style](https://www2.ccs.neu.edu/research/demeter/papers/law-of-demeter/oopsla88-law-of-demeter.pdf)에서의 정의

> 모든 클래스 C와 C에 연결된 메서드 M에 대해서, M이 메세지를 보내는 모든 객체는 아래의 클래스와 연관되어야 한다.
1. M의 argument classes
2. C의 인스턴스 variable classes

M에 의해서 만들어진 객체, M이 부른 메서드나 함수에 의해 만들어진 객체, objects in global variables are considered as arguments of M


공식적인 정의라서 함축되어있기 때문에 풀어서 보면

메세지는 다음 대상에만 전송되어야한다.
* 메소드에 인자로 넘겨지는 오브젝트
* 직접적으로 이용가능한 오브젝트(self)

+ 디미터의 법칙은 모든 각 객체가 아니라 리턴된 오브젝트의 API에 주목한다.

```js
'AbCdE'.repeat(2).replace('C', '!').toLowerCase().slice(1) // -> 'b!deabcde'
```
이 코드는 디미터의 법칙을 벗어나지 않는데, 그 이유는 각 메세지가 리턴하는 객체가 같은 API를 준수하는 객체이기 때문이다.
점의 개수가 중요한게 아니다.

이 법칙은 객체가 메세지를 보낼 수 있는 대상의 목록을 효과적으로 제한한다. 목적은 객체 사이의 결합을 낮추는 것이다.
메세지 전송자의 입장에서 보면, 객체는 그 이웃에게는 이야기할 수 있지만, 이웃의 이웃에게는 하지 못한다.
객체는 direct collaborator에게만 메세지를 보낼 수 있다.

### 8.6.2. Curing Demeter Violations

메세지 체인을 해결하는 명백한 한가지 방법은 메세지 포워딩이다.
(위임이라고 하는 기술)

Friend에게 위임함
이제 Foo를 테스트하기 쉬워졌고 이는 재사용이 쉬워졌음을 의미한다.

그러나 근본적인 문제가 해결된 것은 아니다.
Foo는 여전히 Pets와 Toys가 포함된 컨텍스트에서만 사용될 수 있음


어플리케이션에 존재하는 객체와 메세지에 대한 지식으로 디미터의 법칙을 위반하는 것을 피하려는 시도를 할때 이런식으로 이름을 짓게 되는데,
기존 객체의 이름으로 짓는 것을 피하려면 발신자의 관점에서 생각하는 것이다.

Foo가 원하는 것: 친한 친구의 애완동물의 가장 좋아하는 장난감의 내구성

여기서 Foo는 pet과 노는 적합한 시간을 알고 싶어한다.
그러면 이 장난감이 얼마나 오래 살아남을지 알아야한다.

메세지 이름을 이렇게 쓸 수 있다 => playdateTimeLimit

이제 메서드의 이름은 다른 객체의 존재를 암시하지 않는다.
이름을 이렇게 새로 짓고 나면 코드 바꾸기는 간단하다.


이제 Foo는 직접 연결된 객체에만 말을 걸고 있다.
새로운 요구사항이 생겨도 Foo에 대한 수정없이 새로운 요구를 충족시킬 수 있다.

코드에는 FriendWithChild가 있고 FriendWithPet이 있어서, 다형적으로 구현되어 있다.
(같은 api로 여러 요구사항 충족)

## 8.7. Identifying What The Verse Method Wants

이제 다시 Bottles로 돌아오자

4번째 줄이 디미터의 법칙을 위반하고 있다.
(new는 클래스에 보내는 메세지로 여긴다.) new-is-just-a- message perspective

종속성을 주입하는 것의 규칙은 주입된 객체에만 메세지를 보낼 수 있다는 것이다.
new를 메세지로 본다면 인스턴스를 주입해야함을 제안한다.

그런데 여기서는 생성자에 인자가 있기 때문에, 인스턴스를 주입할 수가 없다.

Bottles가 BottleVerse와 독립적이려면, BottleVerse가 주입되어야 한다.
그런데 바깥에서는 number가 무엇인지 알기 어렵기 때문에, 인스턴스를 만들거나 주입할 수가 없다.

할 수 있는 옵션은? 어떤 다운 스트림이 알맞은 number로 인스턴스를 만들기 바라면서 클래스에게 pass하는 것이다.

이제 이 위반을 수정할 가치가 있는지 판단해야 한다.
판단하기에 좋은 것은 테스트를 하는 것이다.

추출된 클래스에 대한 테스트가 없는데, 이것은 뒤에서 다룰 것이다.
verse 메서드에 대한 테스트를 생각해보자.

- 테스트는 재사용의 첫번째 형태이다.
- Bottles가 다른 객체에 얼마나 강하게 결합되어 있는지 테스트 할 수 있다.
- lyrics가 무거운 작업이라고 생각하자.
**- 그러면 lyrics를 실제로 호출하지 않고도 테스트할 수 있어야 한다.** => ??

디미터 원칙 위반때문에, 당신은 lyrics를 가진 verseTemplate을 주입할 수 없다.
대신에 lyrics를 포함한 객체를 얻기 위해 new 키워드를 통해 생성해야한다.
설명하기 어려운 것은 나쁜 징조이다. 테스팅 준비도 어렵게 느껴진다.

이런 어려움은 디미터 위반과 직결된다. 만약에 Bottles가 verseTemplate에게 직접 lyrics 메세지를 보낸다면 훨씬 쉬울 것이다.

만약에 verse 템플릿을 가지고 있다면, 주어진 number에 대한 구절을 원한다면
그러면 verseTemplate에 직접 lyrics 메세지를 보낼 수 있다.

결합을 느슨하게 하는 설계를 해라

이제 코드를 수정하자.
- BottleVerse에 lyrics 메서드 추가(number를 인자로 받는)
- static 

효과 => 포워딩을 써서 한 step을 제거한다, verse template role을 위한 API를 만든다.

이제 Bottles에서 verseTemplate의 역할은 verse template role을 수행하는 player를 가진 것으로 간주된다.

지금 이름이 비슷해서 static 함수랑 메서드랑 헷갈리는데 이거 그대로 두지 마라.

우리가 방금 만든 static 메서드는 Bottles가 원하는 것을 추상화하여 보여준다.
new_lyrics로 짓지 않은 이유? 그저 메서드 이름을 결합하여 포워딩 함수 이름을 짓지 마라.

왜 굳이 BottleVerse의 인스턴스를 만들어야 하는가?

인스턴스와 클래스의 차이
- 인스턴스 : 서로 다른 데이터와 결합하여 협업하는 객체를 만든다.
- 클래스 : 이 사이드에서는 다양한 데이터를 포함하지 않는다.

new 키워드를 쓰지 않는 것과(인스턴스로 만들지 않는 것이) 미래에 static method를 instance로 만드는 것의 비용을 생각하자.

static 메서드가 리팩토링에 저항하기 때문에, 클래스에서 인스턴스로 옮기는 것은 매우 큰 비용이 든다.
new 타이핑을 피하는 것은 보잘 것 없는 이득이다.

항상 인스턴스를 만드는 것이 경제적이다.

여기까지가 포워딩 메소드를 이용한 디미터 위반 fix이다.

이 위반을 고치는 게 더 나쁜 예시도 있지만 그건 예외적인 사항이고, 디미터 원칙을 위반하면 안된다.
이제 마지막 걱정이 남았다.

구체성보다 추상화에 기대려는 노력에도 불구하고, 31번째에 여전히 concreation이 남아있다.


## 8.8. Pushing Object Creation to the Edge

하드코딩된 BottleVerse 문제

lyrics의 비교
- static : 
- 인스턴스 메소드 : 
   - BottleNumber와 for에 의존한다.
   - blank line을 포함한다. => 하나 이상의 역할을 함(Single Responsibility Principle.)
   - number를 사용하는데, 이걸 참조하는 곳이 한군데 밖에 없다.
      - 그렇다는 것은 이것이 number가 아니라 다른 것일 수 있음을 보여준다.
      - 적합한 number를 제공할 수 있다면, 적합한 BottleNumber를 제공할 수 있을 것이다.

- 이 우려들을 종합해보면 한가지 수정이 모든 것을 고칠 수 있다.

Well-designed object-oriented applications consist of loosely-coupled objects that rely on polymorphism to vary behavior. 

다형성은 다양한 동작들을 할 수 있는 객체를 만든다. 다른 동작을 하지만, 바깥에서 보았을때는 같아 보인다.

From the...











































