[배경]

스프링 프레임워크의 상수들은 패키지로 묶어 관리되고 있었습니다.(HTTP 관련 상수로 기억합니다...)

프로젝트를 진행하며 참고하던 `스프링 부트 핵심 가이드`에서 클래스로 관리하는 패턴을 알게되어 2가지 방식의 차이점이 궁금해졌습니다.

[진행]

chatGPT를 이용하여 2가지 방식의 차이점을 확인했습니다.

<img width="500" height="400" alt="constant, pakage vs class by chatGPT" src="https://user-images.githubusercontent.com/46879264/208027139-15c0c351-c072-4d52-9e86-e5eca1fb8561.png">

[결론]

class로 묶는 방식은 하나의 클래스에 너무 많은 역할이 모이는것 같아, 패키지로 나누기로 했습니다.(추가작업 예정)