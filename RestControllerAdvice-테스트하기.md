아래처럼 내가 만든 어드바이스를 등록해서 테스트할 수 있다.
```java
MockMvcBuilders.standaloneSetup(new YourController()).setControllerAdvice(YourContorollerAdvice.class)`
                `.build();
```

참고 문헌

[stackoverflow 글](https://stackoverflow.com/questions/64841599/how-to-call-restcontrolleradvice-class-from-a-unit-test-in-the-service-layer-of)