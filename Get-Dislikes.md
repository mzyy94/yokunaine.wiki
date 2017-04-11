---
position: 13

pathname: /:username/items/:id

method: GET

description: よくないねの取得

---


よくないねの数と状態を取得します。
取得に成功すると、よくないねの数と現在のよくないね状態が得られます。

この要求には認証情報が必要です。
{: .warning }


### Fetch API
```javascript
fetch("https://service.yokunaine.mzyy94.com/api/v1/mzyy94/items/7e816b7bed2d1e7fb584", {
    headers: {"Authorization": "Bearer 123e4567-e89b-12d3-a456-426655440000"}
})
.then(response => response.json())
.then(status => {console.log(status)})
.catch(console.error)
```


### Curl
```bash
curl -H "Authorization: Bearer 123e4567-e89b-12d3-a456-426655440000" https://service.yokunaine.mzyy94.com/api/v1/mzyy94/items/7e816b7bed2d1e7fb584
```


<!-- more -->

### Response
```json
{
  "disliked": false,
  "count": 10
}
```

### Error
```json
{
  "type": "about:blank",
  "status": 403,
  "title": "Forbidden",
  "detail": "Invalid Authorization Token"
}
```
