---
position: 10

pathname: /auth

method: GET

description: 認証要求

---

## Parameters

callback
: 要求が成功した場合にリダイレクトするURLを指定します。

---

認証要求を行います。


この要求には認証情報が必要ありません。
{: .info }

レスポンスとしてリダイレクト先に案内されます。
{: .success }


### JavaScript
```javascript
location.href = "https://service.yokunaine.mzyy94.com/api/v1/auth?callback=http://localhost:3000";
```


### Curl
```bash
curl https://service.yokunaine.mzyy94.com/api/v1/auth?callback=http://localhost:3000
```


<!-- more -->

### Error
```json
{
  "type": "about:blank",
  "status": 400,
  "title": "Bad Request",
  "detail": "Missing Parameter \"callback\""
}
```
