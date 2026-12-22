# 이메일 발송

`POST` `/v2/email`

등록된 발신 계정으로 이메일을 발송합니다. 기존 메일에 답장하려면 `inReplyTo`에 원본 메일의 `messageId`를 넣으세요. [이메일 정보 조회](email.md) 응답의 `id`가 아니라 비어 있지 않은 `messageId`를 사용합니다.

## Gmail·Outlook 답장

기존 대화에 답장을 연결할 때는 같은 워크스페이스에서 **발송에 사용하는 연동 계정의 메일함에 동기화된 원본 메일**을 찾습니다. 다른 사용자의 메일함이나 워크스페이스의 공유 메일에서 원본을 볼 수 있다는 것만으로는 기존 대화에 연결되지 않습니다.

- **Gmail:** 원본의 대화 정보를 찾지 못하면 Gmail에 대화 ID를 전달하지 않습니다. `inReplyTo`를 입력해도 기존 대화에 묶인다고 보장할 수 없습니다.
- **Outlook:** 발신 메일함에서 답장에 필요한 원본을 확인할 수 없으면 새 메일로 발송을 시도합니다. `201`은 발송 성공을 뜻하며 기존 대화에 연결됐다는 뜻은 아닙니다.

## Headers

| Name | Value |
| --- | --- |
| Content-Type | `application/json` |
| Authorization | `Bearer <token>` |
| Idempotency-Key | 선택. [중복 실행 방지 키](api-endpoints.md#idempotency-key) |

## Body parameters

| Name | Type | Description |
| --- | --- | --- |
| `emailProvider` | string | 발송 방식. `gmail`, `outlook`, `marketingEmail`, `imap`, `pop3` 중 하나. 필수. |
| `fromAddress` | object | 발신 정보. `email`과 `name`은 각각 선택입니다. 생략하면 등록된 발신 정보를 사용합니다. |
| `toAddressList` | object[] | 수신자 목록. 최소 1명. 각 항목의 `email`은 필수, `name`은 선택입니다. 필수. |
| `ccAddressList` | object[] | 참조 목록. 각 항목의 `email`은 필수, `name`은 선택입니다. |
| `bccAddressList` | object[] | 숨은참조 목록. 각 항목의 `email`은 필수, `name`은 선택입니다. |
| `subject` | string | 메일 제목. 필수. |
| `htmlBody` | string | HTML 본문. 필수. |
| `attachmentIdList` | string[] | [파일 업로드](file/upload.md)에서 받은 첨부 파일 ID 목록. |
| `inlineAttachmentIdList` | string[] | 본문에 표시할 이미지의 업로드 ID 목록. `htmlBody`에서 `<img src="cid:{id}">`로 참조합니다. |
| `inReplyTo` | string | 답장할 원본 메일의 `messageId`. 앞뒤 공백을 제외하고 1~998자입니다. |

일반 첨부와 본문 이미지의 합계는 25MB까지 허용됩니다.

## Response

### `201` 발송 성공

| Name | Type | Description |
| --- | --- | --- |
| `success` | boolean | 발송 성공 시 `true`. |
| `data.id` | string | 발송한 이메일의 ID. 이메일 정보 조회에 사용할 수 있습니다. |
| `data.messageId` | string | 발송한 메일의 Message-ID. 발송 후 재조회 한도로 아직 확인되지 않았다면 빈 문자열입니다. |