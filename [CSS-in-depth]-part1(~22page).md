나의 의견은 '-->'로 표현

# part1
* 가장 필수적인 내용을 다룹니다.

## 1. Cascade, specificity, inheritance

* cascade: 종속
* specificity: 특성
* inheritance: 상속

* css가 가진 특성
   * css는 엄밀히 말해서 프로그래밍 언어는 아니다. 그래도 추상화는 필요하다.
   * 순수한 디자인 툴은 아니지만 창조력을 요구한다.
   * 간단한 선언적 구문을 제공하지만 커다란 프로젝트 안에서는 매우 복잡해질 수 있다.

* 보통의 전통적인 프로그래밍에서는 뭐라고 검색해야 할지 분명하지만 css는 그렇지 못할때가 많다. 때에 따라 다른 경우도 많다. (특정 제약조건, 엣지 케이스를 얼마나 대처할 지에 따라) => 그럴수록 꼼수나 임시적 대처법 보다는 css의 원리를 알아야 한다는 이야기

* 기본기부터 시작하자.   

### C in CSS : Cascade
   

* 기본적으로 CSS는 규칙을 정하는 것이다.       

어떤 조건에서 element에게 어떤 것이 벌어지기를 원한다. 그럴때 class를 사용하여 styles을 부여하고, 그것은 해당 element의 child에게도 적용된다.
   

--> 예를 들면 버튼클릭, 클릭된 상태의 버튼 스타일과 클릭 되지 않은 버튼의 스타일을 class로 조정할 수 있다.
   
브라우저는 이 규칙들을 받아서 화면에 그리는데 사용한다.
   
같은 스타일을 적용하는데 여러 방법의 css를 사용할 수 있다. => 솔루션에 따라 다른 페이지에 적용하거나, HTML 구조가 바뀔 때 다른 결과를 얻을 수 있다. => css 개발의 핵심은 "예측 가능한 방식으로" 규칙을 만드는 것이다.
   
-> 여러가지 방식으로 구현할 수 있다는 것은, 단순히 작동 되는 것보다 어떤 방식으로 작성했느냐가 중요하다는 뜻이다.

* 예측가능한 방식으로 규칙을 만들기   
그 첫번째 스텝은 브라우저가 나의 규칙들을 어떻게 사용하는지 이해하는 것이다.   
   
각 규칙이 충돌할때 element를 어떻게 style 해야할까? => 어떤 규칙이 예상대로 동작하지 않는 경우가 있다.   
규칙의 동작을 예상하려면 cascade에 대해 알아야 한다.
   
* stylesheet origin: 스타일이 어디서 왔는지, 스타일은 브라우저의 기본 스타일과 함께 적용됨   
* selector specificity: 선택자의 우선 순위    
* source order: 코드의 순서   
   
<img width="630" alt="Screen Shot 2023-01-07 at 5 23 37 PM" src="https://user-images.githubusercontent.com/54441505/211141238-b48d56cd-647c-4cbb-a4cd-4e15e819c841.png">

* 용어정리
   * declaration: `property`: `value`의 형태로 사용   
      * html의 attributes와 혼동하지 맙시다
   * declaration block: curly braces 안의 declarations 그룹
   * declaration block은 selector와 함께 사용됨 => 이것은 ruleset/ rule이라고 함
```css
// ruleset
selector {
   declaration1;   
   declaration2;   
   declaration3;   
}
```
   
### 1.1.1 stylesheet origin
* 우리가 만드는 css stylesheet은 author styles라고 부른다.
* 브라우저의 디폴트 스타일은 user agent styles => 우선순위가 낮기 때문에 덮어쓸 수 있는 것
   * 브라우저 마다 다르다.
   * 보편적으로 비슷한 것을 한다.
* 예외사항: `!important` annotations 가 적용된 선언
* 따라서 순서는 이렇게 된다.
1 Author important   
2 Author   
3 User agent   
   
### 1.1.2 specificity를 이해하기   
   
   
   
   
   
   
   
   
   
   
   
   