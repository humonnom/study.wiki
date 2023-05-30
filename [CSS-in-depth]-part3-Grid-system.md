# 7 - Positioning
---
# 1.Fixed Positioning
- 고정 위치
- 상하좌우 네 가지 속성으로 위치 적용(view port 기준)
- 위치를 적용함으로써 크기를 암시할 수 있음

# 2. Absolute Positioning
- Fixed Positioning과 동일하나 포함된 **블럭**이 다르다.
- 가장 가까운 조상 요소를 기준으로 위치가 결정됨
- 부모 요소의 위치가 지정 되지 않은 경우 위치가 지정된 요소를 찾을 때까지 계속해서 위로 올라감
- 만약에 위치가 지정된 요소를 찾지 못하면 initial containing block를 기준으로 위치가 적용됨

- 버튼을 'X'으로 나타낼 때 주의할 점 => 화면 리더기가 읽을 수 있도록 해야함
![image](https://github.com/humonnom/study/assets/54441505/160a3d44-72b9-4c46-9fc7-6083e37e5fb1)
- aria label
https://www.w3schools.com/accessibility/accessibility_screen_readers.php
- menu, tooltips, info boxes
![Screen Shot 2023-05-30 at 9 31 03 AM](https://github.com/humonnom/study/assets/54441505/5b04e22c-6a1c-4f35-b7ce-82416d172d43)

# 3. Relative positioning
- 마찬가지로 상하좌우 값 세팅
- 네거티브 밸류 세팅 가능
- 원래 위치를 기준으로 움직임
- 그러므로 left, right 혹은 top, bottom을 동시에 사용할 수는 없다
- 동시에 사용하면 한쪽 value가 (right, bottom) 무시됨
- 이 포지셔닝만 단독으로 사용하는 경우는 잘 없고, absolute 포지션 요소의 내부 요소를 배치하는 데 사용함


## Dropdown menu 만들기


