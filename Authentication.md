---
position: 2

title: Authentication
---

一部を除いて、APIリクエストには認証が必要です。
認証はトークンによって行われ、トークンは認証APIによって取得できます。

認証を必要とするAPIリクエストは、次のようなAuthorizationヘッダーとして認証情報を付加して行う必要があります。

 `Authorization: Bearer 123e4567-e89b-12d3-a456-426655440000`
