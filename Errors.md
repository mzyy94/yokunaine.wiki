---
position: 3

title: Errors
---

HTTPレスポンスコードによって、APIの成功や失敗情報を通知します。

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
  "code": 401,
  "message": "error message here"
}
```
