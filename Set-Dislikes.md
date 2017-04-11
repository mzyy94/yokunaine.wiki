---
position: 14

pathname: /:username/items/:id

method: POST

description: よくないねの実行

---

よくないねします。
よくないねに成功すると、成功状態を得られます。

この要求には認証情報が必要です。
{: .warning }

### Fetch API
```javascript
fetch("https://service.yokunaine.mzyy94.com/api/v1/mzyy94/items/7e816b7bed2d1e7fb584", {
    method: "POST",
    headers: {"Authorization": "Bearer 123e4567-e89b-12d3-a456-426655440000"}
})
.then(response => response.json())
.then(status => {console.log(status)})
.catch(console.error)
```


### Curl
```bash
curl -X POST -H "Authorization: Bearer 123e4567-e89b-12d3-a456-426655440000" https://service.yokunaine.mzyy94.com/api/v1/mzyy94/items/7e816b7bed2d1e7fb584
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
  "status": 409,
  "title": "Conflict",
  "detail": "Already Disliked"
}
```
