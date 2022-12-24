## API 가이드

MSG-Lab API 가이드입니다.

API 가이드의 예상 독자는 **개발자**입니다.

가이드는 아래 내용을 기술합니다.
- 사용법
- 제한사항

## 알림 메세지 전송하기

### 기본 정보

```http
POST /push-message
Content-Type: application/json; charset=utf-8;
{
  "to": "/topics/news",
  "notification": {
    "title": "Breaking News",
    "body": "My name is foo"
  }
}
```

알림메세지를 유저에게 전송합니다.

- Content-Type에 application/json을 포함해야 합니다.
- notification의 title은 필수값입니다.
- topic을 구독중인 유저에게만 전송됩니다.
- to의 입력값이 비워져있으면, default 주제로 전송됩니다.