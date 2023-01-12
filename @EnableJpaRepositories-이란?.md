JpaRepository를 상속받으면 Repository 어노테이션을 붙이지 않아도 되는걸 몰랐다.

코드 리뷰 중 피드백을 받고 알게 되었다. + 왜 그렇게 동작하는지 찾아보면 좋다고 코멘트가 달렸다.

나름 찾아본다고 JpaRepository를 뒤져봤다.

특별한 이유가 보이지는 않았지만, Component와 동일하게 붙어있던 Indexed 어노테이션이 눈에 띄었다.




참고 문헌

[parkadd님 블로그](https://parkadd.tistory.com/106)