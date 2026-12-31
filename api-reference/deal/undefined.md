# 딜 액티비티 목록 조회

<mark style="color:green;">`GET`</mark> `/v2/deal/activity`

딜의 액티비티 목록을 조회합니다. `types`로 활동 유형을 쉼표로 구분해 필터링할 수 있고, `startDate`와 `endDate`로 활동 발생 기간을 제한할 수 있습니다.

자동화 문자 발송 활동은 발송 후 연결된 레코드의 목록에 나타납니다. 시퀀스의 딜 등록에서 보낸 문자는 해당 딜에 연결되며, 고객 등록에서 보낸 문자의 딜 연결은 워크스페이스의 문자 활동 연결 설정과 딜의 파이프라인 단계 설정을 따릅니다.

예약 폼에서 잡힌 미팅은 워크스페이스의 미팅 활동 연결 설정과 딜의 파이프라인 단계 설정에 따라 딜에도 연결될 수 있습니다. `types=meeting`으로 실제 연결된 미팅 활동을 조회할 수 있습니다. 이 응답은 미팅 원본 ID(`meetingId`)를 반환하지 않습니다.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Query parameters**

| Name        | Type   | Description |
| ----------- | ------ | ----------- |
| `cursor`    | string | 첫 요청에서는 생략합니다. 다음 페이지는 이전 응답의 `data.nextCursor`를 그대로 전달하세요. 빈 문자열은 생략한 것으로 처리하며, 그 외의 값이 UUID 형식이 아니면 `400 Bad Request`를 반환합니다. |
| `dealId` | string | 액티비티를 조회하려는 딜의 id |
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
        "dealActivityList": [
            {
                "id": "<dealActivityId>",
                "type": "<type>",
                "date": "2024-03-29T11:16:26.207Z",
                "dealStatus": "<dealStatus>",
                "dealId": "<dealId>",
                "webFormId": "<webFormId>",
                "smsId": "<smsId>",
                "todoId": "<todoId>",
                "memoId": "<memoId>",
                "emailMessageId": "<emailMessageId>",
                "recordingId": "<recordingId>"
            }
        ],
        "nextCursor": "2bc78e1c-1ed9-4fd7-897d-44c87764ea31"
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
