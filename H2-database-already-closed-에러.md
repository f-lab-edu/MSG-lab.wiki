테스트용으로 H2 데이터베이스를 사용중 아래와 같은 익셉션이 출력되었다.
```bash
org.h2.jdbc.JdbcSQLException: Database is already closed
```

처음엔 익셉션 문구가 빠르게 콘솔을 채워서 꽤 당황했다.

어플리케이션을 중단하고 읽어보니, 전부 동일한 문구라 안심했다.

친절하게 어떻게 해결할 수 있는지 익셉션 문구에 담겨 있었다.
```bash
to disable automatic closing at VM shutdown, add ";DB_CLOSE_ON_EXIT=FALSE" to the db URL
```
그래도 혹시 몰라 검색을 했다.

동일한 증상을 겪은 유저들을 확인 할 수 있었고 안내문구대로 수정하니 잘 해결되었다.

[스택오버 플로우 글](https://stackoverflow.com/questions/52480973/h2-in-memory-test-db-closed-despite-db-close-on-exit-false)