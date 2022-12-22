### 배경

기존에는 ide를 통해 어플리케이션을 실행하고 부하 테스트를 진행했다.

pinpoint agent를 어플리케이션에 붙혀야하는 문제가 있어, 직접 터미널에서 jar파일로 실행하는 방식으로 진행했다.

jar로 어플리케이션을 실행하고 부하 테스트를 진행하니 tps가 3배까지 증가해서 jvm 실행시 옵션이 뭐가 다른건지 확인을 위해 조사했다.

### 조사 내용

-Dfile.encoding=UTF-8: 인코딩 설정, 따로 하지않으면 system default [jvm 인코딩 설정](https://linuxism.ustd.ip.or.kr/420)

**-XX:TieredStopAtLevel=1**: 이게 tps에 영향을 주었다. 클라이언트 옵션으로 컴파일, [tiered compildation in jvm](https://www.baeldung.com/jvm-tiered-compilation)

(관련 토스 slash22 [영상](https://youtu.be/w4fWgLgop5U))