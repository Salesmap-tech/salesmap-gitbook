# 딜 삭제

<mark style="color:yellow;">`POST`</mark> `/v2/deal/<dealId>/delete`

특정 딜을 삭제합니다.

딜을 삭제해도 연결되어 있던 할 일의 알림은 자동으로 취소되지 않습니다. 삭제 뒤에도 남아 있는 미완료 할 일은 담당자의 개인 알림 설정에 따라 예정된 알림을 보낼 수 있습니다.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Path parameters**

| Name     | Type   | Description |
| -------- | ------ | ----------- |
| `dealId` | string | 삭제 할 딜의 Id  |

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "success": true,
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
