---
position: 12

pathname: /auth/token/:token

method: DELETE

description: 認証トークンの失効

---

認証トークンを失効させます。

この要求には認証情報が必要ありません。
{: .info }



### Fetch API
```javascript
fetch("https://service.yokunaine.mzyy94.com/api/v1/mzyy94/auth/token/123e4567-e89b-12d3-a456-426655440000", {
    method: "DELETE"
})
.then(response => response.json())
.then(status => {console.log(status)})
.catch(console.error)
```


### Curl
```bash
curl -X DELETE https://service.yokunaine.mzyy94.com/api/v1/auth/token/123e4567-e89b-12d3-a456-426655440000
```

<!-- more -->

### Response
```json
{
  "complete": true
}
```

### Error
```json
{
  "type": "about:blank",
  "status": 400,
  "title": "Bad Request",
  "detail": "Already Revoked"
}
```
