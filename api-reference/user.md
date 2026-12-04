# 유저 목록 조회

<mark style="color:green;">`GET`</mark> `/v2/user`

유저 목록을 조회합니다.

`updatedAt`은 각 유저 레코드의 마지막 수정 시각입니다. 시퀀스 오류가 발생해도 해당 오류 배너를 숨겨 두지 않은 유저의 레코드는 배너를 다시 표시하기 위해 갱신되지 않습니다. 시퀀스 오류를 감지하는 용도로 `updatedAt`을 사용하지 마세요.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "success": true,
    "data": {
        "userList": [
            {
                "id": "<userId>",
                "name": "유저 이름",
                "status": "<유저 상태>",
                "email": "usermail@address.com",
                "role": "<역할 이름>",
                "updatedAt": "2024-04-03T05:59:23.217Z",
                "createdAt": "2024-04-03T05:59:23.217Z"
            },
        ]
    }
}
```
{% endtab %}

{% tab title="40x" %}
```json
{
    "success": false,
    "message": "에러 메세지"
}
```
{% endtab %}
{% endtabs %}
