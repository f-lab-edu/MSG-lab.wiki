### Always make the build pass

`./gradlew build` 명령어가 항상 성공해야 합니다.

### Add Javadoc

모든 public 클래스/메소드는 javadoc이 있어야 합니다.

### Check the warnings

모든 경고 문구를 처리해야 합니다. false positive 케이스에는 `@SuppressWarnings`를 사용하세요.

### Use lombok

반복적인 코드 생산을 방지해야 합니다.
`@NoArgsConstructor`, `@AllArgsConstructor`, `@Getter`, `@FieldNameConstants` 등을 사용하세요.

### Use enum

상수에는 enum을 사용하세요.

### Use stream

for loop 대신 stream을 사용하세요.

### Use meaningful name

의미있는 이름을 사용해서 명명해주세요.

### Consider Using static instance

반복적으로 상용되는 상태값이 없는 인스턴스는 static 생성을 고려해 주세요.

### Class name alway start with upper-case

클래스 이름은 항상 대문자로 시작합니다.

### Method name alway start with lower-case

메소드 이름은 항상 소문자로 시작합니다.

### Use Camel case

카멜 케이스 명명법을 사용하세요.

### Use builder

생성자 대신 빌더 패턴을 사용해주세요.

### Use dto

파라미터 인수가 너무 많으면 dto를 사용하세요.

### Use upper-case & snake case in constant

상수는 모두 대문자로 명명하고, 스네이크 케이스를 사용합니다.

### Make the test hard-coded

테스트는 하드코딩으로 검증합니다. 언제나 성공하는 테스트 케이스는 만들지 않습니다.

### Use AOP

메인 로직과 관련없는 관심사는 분리합니다.

### Consider of making require, check method

반복적인 검증코드 대신, 코틀린의 require, check 메소드 등을 직접 만들어 사용하세요.

### How to write issue description

잘 작성된 이슈는 다음과 같은 이유로 중요합니다.
- 이 이슈가 해결되어야하는 이유를 알 수 있어요
- 이 이슈를 어떻게 해결해야하는지 알 수 있어요

이슈를 잘 작성하기 위해서는 아래의 내용을 포함해 주세요.
- 문제 상황을 설명해 주세요.
- 이슈가 해결되었을때의 결과를 설명해주세요.
- as-is, to-be 형식으로 변경하고 싶은 내용을 보여주세요.
- 이 이슈가 다루고 있는 문제 상황이 언급된 코멘트 등을 링크로 남겨주세요.

아래는 잘 작성된 이슈 예시입니다.
- [#53](https://github.com/f-lab-edu/MSG-lab/issues/53)
- [#46](https://github.com/f-lab-edu/MSG-lab/issues/46)

### How to write pull request description

좋은 PR 설명은 리뷰어와 리뷰이에게 "**문맥**"과 "**의도**"를 보여주어 원활한 의사소통을 도와줍니다.(+ 릴리즈 노트 작성에도 좋습니다.)

PR을 잘 설명하기 위해서는 아래의 내용을 포함해 주세요.
- 어떤 이슈를 해결하는지 설명해주세요.
- 코드를 왜 수정했는지 알려주세요.
- 이 결과 어떤 기능을 사용할 수 있는지 알려주세요.

아래는 잘 작성된 PR 예시입니다.
- [#25](https://github.com/f-lab-edu/MSG-lab/pull/25)
- [#20](https://github.com/f-lab-edu/MSG-lab/pull/20)

참고문헌
[아르메리아](https://armeria.dev/community/developer-guide#developer-guide)

<img width="600" height="300" alt="Screenshot 2023-01-10 at 10 06 33 AM" src="https://user-images.githubusercontent.com/46879264/211439095-a782ff68-55c9-438f-8c86-50010f3447ff.png">

_[저의 컨트리뷰션이 포함된 아르메리아의 릴리즈 노트입니다.](https://armeria.dev/release-notes/1.21.0/#-thank-you)_