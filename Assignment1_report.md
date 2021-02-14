# [Computer Graphics_Assignment 1] Basic OpenGL viewr & drawing a hierarchcal model

### 1. 개발환경 : pycharm

### 2. 사용언어 : python 3.7.0

### 3. 구현 내용
    A. 마우스 움직임으로 카메라 조작.

       i.   마우스 왼쪽 버튼을 누른 후 drag시 Orbit.
       ii.  마우스 오른쪽 버튼을 누른 후 drag시 Panning.
       iii. 마우스 휠 조작 시 zooming.
       iv.  zx평면(20 x 20) 구현.
       v.   Perspective projection 사용.

    B. OpenGL matrix stack을 사용하여 hierachcal model 애니메이션 만들기
       i. 실행화면 예시( 초기 시행 시 (0, 0, 0)을 target point로 하고있다.)

<img src="https://github.com/yeonsoochoi/Computer_graphics/blob/main/Assignment1/wiki_example_img.png" width="500">

       ii. 계층적 구조

<img src="https://github.com/yeonsoochoi/Computer_graphics/blob/main/Assignment1/wiki_Hierarchical%20structure_img.png" width="500">

       iii. model을 시간 t에 따라 zx평명 위를 회전하게 한다.

       iv.  다리가 t에 따라 진자운동을 하며, 아래에 있는 발 또한 함께 움직인다.

       v.   목이 t에따라 주기적으로 움직인다
          1. 목에 움직임에 따라 얼굴도 함께 움직인다.
          2. 얼굴은 자체적으로 회전하며, 그 회전에 따라 눈과 부리도 함께 움직인다.

       vi.  부리가 t에따라 주기적으로 움직인다.

