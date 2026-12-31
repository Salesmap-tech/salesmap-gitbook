# 커스텀 오브젝트 액티비티 목록 조회

<mark style="color:green;">`GET`</mark> `/v2/custom-object/activity`

커스텀 오브젝트 레코드의 액티비티 목록을 조회합니다. `types`로 활동 유형을 쉼표로 구분해 필터링할 수 있고, `startDate`와 `endDate`로 활동 발생 기간을 제한할 수 있습니다.

커스텀 오브젝트 조회 권한이 있는 사용자가 영구 삭제된 레코드의 `customObjectId`를 지정하면 `200 OK`와 빈 `customObjectActivityList`를 반환하며, `nextCursor`는 응답에 포함되지 않습니다. 휴지통에 있는 레코드에는 기존 조회 권한이 그대로 적용됩니다.

시퀀스에서 보낸 문자 활동은 워크스페이스의 문자 활동 연결 설정과 파이프라인 단계 설정에 따라 커스텀 오브젝트에도 연결될 수 있습니다. 목록에는 실제로 연결된 활동만 나타나며, 문자 발송 활동의 `smsId`는 발송 기록의 ID입니다.

예약 폼에서 잡힌 미팅은 워크스페이스의 해당 커스텀 오브젝트의 미팅 활동 연결 설정과 적용되는 파이프라인 단계 설정에 따라 커스텀 오브젝트에도 연결될 수 있습니다. `types=meeting`으로 실제 연결된 미팅 활동을 조회할 수 있으며, `meetingId`는 미팅 원본 ID입니다. 예약 폼에서 일정을 변경하면 연결된 커스텀 오브젝트의 미팅 활동 `date`도 변경된 시작 시각으로 갱신됩니다.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Query parameters**

| Name        | Type   | Description |
| ----------- | ------ | ----------- |
| `cursor`    | string | 첫 요청에서는 생략합니다. 다음 페이지는 이전 응답의 `data.nextCursor`를 그대로 전달하세요. 빈 문자열은 생략한 것으로 처리하며, 그 외의 값이 UUID 형식이 아니면 `400 Bad Request`를 반환합니다. |
| `customObjectId` | string | 액티비티를 조회하려는 커스텀 오브젝트 레코드의 id |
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
        "customObjectActivityList": [
            {
                "id": "<customObjectActivityId>",
                "type": "<type>",
                "date": "2024-03-29T11:16:26.207Z",
                "customObjectId": "<customObjectId>",
                "meetingId": "<meetingId>",
                "kakaoAlimtalkId": "<kakaoAlimtalkId>",
                "emailId": "<emailId>",
                "messageId": "<messageId>",
                "threadId": "<threadId>",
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
