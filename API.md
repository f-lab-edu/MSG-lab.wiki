MSG-Lab API 사용법입니다.

## 알림 메세지 전송하기

### 기본 정보

```http
POST /push-message
Content-Type: application/json; charset=utf-8;
{
  "to": "/topics/news",
  "notification": {
    "title": "Breaking News",
    "body": "asdad"
  }
}
```

MSG-Lab 서버로 전송할 알림메세지에 대한 구체적인 정보와 전송하고 싶은 주제를 전송합니다.

- notification의 title은 필수값입니다.
- to의 입력값이 비워져있다면, default 주제로 전송됩니다.
- 어떤 topic이든지, client가 해당 topic을 구독하고 있어야만 전송됩니다.