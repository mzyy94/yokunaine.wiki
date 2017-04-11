---
position: 3

title: Errors
---

[RFC 7807](https://tools.ietf.org/html/rfc7807)に従ってAPIの失敗情報を通知します。

| Code | Name                  | 詳細                    |
|------|-----------------------|------------------------|
| 200  | OK                    | 成功                    |
| 400  | Bad Request           | 不正な要求               |
| 401  | Unauthorized          | 認証が必要               |
| 403  | Forbidden             | アクセス違反             |
| 404  | Not Found             | リクエスト先が存在しない   |
| 409  | Conflict              | リクエストが衝突          |
| 429  | Too Many Requests     | リクエストが多すぎる      |
| 500  | Internal Server Error | なんらかのエラー          |

また、詳細な情報として次のフォーマットのJSONを返します：

### 例

```json
{
  "type": "about:blank",
  "status": 401,
  "title": "Unauthorized",
  "detail": "Missing Authorization Header"
}
```
