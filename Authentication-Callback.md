---
position: 11

pathname: /auth/callback

method: GET

description: トークンの発行

---

## Parameters

code
: 認証Tokenを得るためのコード

state
: 認証認証要求からリダイレクトした状態を保持する値

---

認証要求のコールバックから、トークンを発行します。
トークンの発行が成功すると、Cookieにセットされたコールバック先にトークンを付与してリダイレクトします。


この要求には認証情報が必要ありません。
{: .info }

認証要求時にセットされたCookieが必要です。
{: .error }

レスポンスとしてリダイレクト先に案内されます。
{: .success }


### JavaScript
```javascript
location.href = "https://service.yokunaine.mzyy94.com/api/v1/auth/callback?code=fefef5f067171f247fb415e38cb0631797b82f4141dcdee66db846c3ade57a03&state=91c56490cd01866e7ebc62247a3501962524c999190a9563403c7b7800bbd78d";
```

### Curl
```bash
curl https://service.yokunaine.mzyy94.com/api/v1/auth/callback?code=fefef5f067171f247fb415e38cb0631797b82f4141dcdee66db846c3ade57a03&state=91c56490cd01866e7ebc62247a3501962524c999190a9563403c7b7800bbd78d
```


<!-- more -->


### Error
```json
{
  "type": "about:blank",
  "status": 400,
  "title": "Bad Request",
  "detail": "Missing Cookie \"callback\" and/or \"token\""
}
```
