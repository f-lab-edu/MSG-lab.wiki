아래와 같이 이중 괄호 초기화를 이용하여 헤더값 초기화를 시도했습니다.

이중 괄호안은 static 영역이지만, configFCM은 그렇지 못해 적용하지 못한 기술이지만, 새로 알게된 자바의 문법이라 기록합니다.

```java
    private HttpHeaders headers = new HttpHeaders() {
        {
            setContentType(MediaType.APPLICATION_JSON);
            add("Authorization", configFCM.getAuth());
        }
    };
```

PR [링크](https://github.com/f-lab-edu/MSG-lab/pull/18/files#r1038777592)