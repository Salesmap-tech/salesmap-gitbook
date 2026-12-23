# 고객 액티비티 목록 조회

<mark style="color:green;">`GET`</mark> `/v2/people/activity`

고객의 액티비티 목록을 조회합니다. `types`로 활동 유형을 쉼표로 구분해 필터링할 수 있고, `startDate`와 `endDate`로 활동 발생 기간을 제한할 수 있습니다.

딜·리드 대상 워크플로에서 고객 번호로 보낸 문자는 문자 활동 연결 설정과 관계없이 수신 고객에도 연결됩니다. 회사 번호로 보낸 문자에 수신 고객이 연결된다고 가정하지 마세요.

이미 세일즈맵 미팅에 연결된 캘린더 일정에 외부 참석자를 새로 추가하면, 동기화 시 이메일 주소가 일치하는 워크스페이스의 고객에게 미팅이 연결될 수 있습니다. 예약 폼에서 잡힌 미팅도 워크스페이스의 미팅 활동 연결 설정에 따라 예약자 외의 고객에게 연결될 수 있습니다. `types=meeting`으로 해당 고객에 실제 연결된 미팅 활동을 조회할 수 있습니다. 이 응답의 `peopleId`는 조회 대상 고객 ID이며 미팅의 대표 고객을 뜻하지 않습니다. 미팅 원본 ID(`meetingId`)는 반환하지 않습니다.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Query parameters**

| Name        | Type   | Description |
| ----------- | ------ | ----------- |
| `cursor`    | string | 페이지네이션을 위한 커서 |
| `peopleId` | string | 액티비티를 조회하려는 고객의 id |
| `types`     | string | 조회할 활동 유형 목록. 여러 값은 쉼표로 구분합니다. 예: `MemoCreate,RecordingCreate` |
| `startDate` | string | 조회 시작일. `YYYY-MM-DD` 또는 offset이 포함된 ISO date-time을 지원합니다. 날짜만 입력하면 KST 일 시작 시각으로 해석합니다. |
| `endDate`   | string | 조회 종료일. `YYYY-MM-DD` 또는 offset이 포함된 ISO date-time을 지원합니다. 날짜만 입력하면 KST 일 종료 시각으로 해석합니다. |

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "success": true,
    "data": {
        "peopleActivityList": [
            {
                "id": "<peopleActivityId>",
                "type": "<type>",
                "date": "2024-03-29T11:16:26.207Z",
                "peopleId": "<peopleId>",
                "webFormId": "<webFormId>",
                "webFormName": "<webFormName>",
                "documentId": "<documentId>",
                "documentName": "<documentName>",
                "smsId": "<smsId>",
                "todoId": "<todoId>",
                "memoId": "<memoId>",
                "emailId": "<emailId>",
                "messageId": "<messageId>",
                "threadId": "<threadId>",
                "recordingId": "<recordingId>"
            }
        ],
        "nextCursor": "cursor"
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
