
```java
MockMvcBuilders.standaloneSetup(new YourController()).setControllerAdvice(YourContorollerAdvice.class)`
                `.build();
```

참고 문헌

[stackoverflow 글](https://stackoverflow.com/questions/64841599/how-to-call-restcontrolleradvice-class-from-a-unit-test-in-the-service-layer-of)