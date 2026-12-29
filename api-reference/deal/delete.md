# 딜 삭제

<mark style="color:yellow;">`POST`</mark> `/v2/deal/<dealId>/delete`

특정 딜을 삭제합니다.

이 딜의 미팅 활동 연결도 해제됩니다. 다른 레코드에 연결된 미팅과 예약 폼으로 잡힌 미팅은 삭제하지 않습니다. 직접 만든 미팅은 남은 레코드 연결이 없으면 함께 삭제합니다.

시퀀스에 등록된 딜도 등록 해제 없이 삭제할 수 있습니다. 삭제하면 진행 중·일시 정지·실패 상태의 등록이 재개할 수 없는 중단 상태로 바뀌고, 아직 시작하지 않은 단계는 실행되지 않습니다. 이미 시작된 발송은 끝날 수 있습니다. 등록 및 단계 이력과 기존 완료 사유는 유지됩니다.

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
