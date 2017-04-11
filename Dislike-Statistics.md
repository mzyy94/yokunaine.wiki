---
position: 16

pathname: /statistics/dislike

method: GET

description: 総よくないね数の取得

---


これまでにされたよくないねの数を取得します。

この要求には認証情報が必要ありません。
{: .info }


### Fetch API
```javascript
fetch("https://service.yokunaine.mzyy94.com/api/v1/statistics/dislike")
.then(response => response.json())
.then(status => {console.log(status)})
.catch(console.error)
```

### JavaScript
```javascript
var xhr = new XMLHttpRequest();
xhr.open("GET","https://service.yokunaine.mzyy94.com/api/v1/statistics/dislike",true);
xhr.responseType="json";
xhr.onload = function(e) {
  if (xhr.status === 200) {
    console.log(xhr.response.total);
  }
};
xhr.send();
```


### Curl
```bash
curl https://service.yokunaine.mzyy94.com/api/v1/statistics/dislike
```


<!-- more -->

### Response
```json
{
  "total": 334
}
```

### Error
```json
{
  "type": "about:blank",
  "status": 500,
  "title": "Internal Server Error"
}
```
