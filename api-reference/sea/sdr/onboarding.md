# AI SDR 온보딩

회사 홈페이지를 바탕으로 AI SDR 온보딩을 시작하고 진행 상태를 확인합니다. 두 API 모두 [세일즈맵 사용자 API 토큰](../../authentication.md)을 `Authorization: Bearer <token>` 헤더에 전달합니다. 데이터 조회용 SeA 프로필 API 토큰과는 다릅니다.

## 온보딩 시작

`POST` `/v2/sdr`

`Content-Type: application/json`으로 다음 값을 전달합니다.

| Name | Type | Description |
| --- | --- | --- |
| `companyName` | string | 회사 이름. 공백만 입력할 수 없습니다. 필수 |
| `companyPageUrl` | string | 학습할 회사 홈페이지 URL. 필수 |

- `201 Created`: 새 온보딩을 시작했거나 실패한 온보딩을 다시 시작했습니다. `data.skipped`는 `false`입니다. 완료 여부는 `data.onboardingId`로 조회하세요.
- `200 OK`: 같은 회사 URL에 실패하지 않은 온보딩 또는 프로필이 있어 새로 생성하지 않았습니다. 삭제 대기 중인 완료 프로필도 해당할 수 있습니다. `data.skipped`는 `true`이며, `data.onboardingId`로 기존 상태를 조회할 수 있습니다.
- `409 Conflict`: 워크스페이스의 프로필 한도에 도달했거나, 기존 처리가 아직 끝나지 않아 재시도를 시작할 수 없습니다.

## 온보딩 상태 조회

`GET` `/v2/sdr/{onboardingId}`

`onboardingId`에는 온보딩 시작 응답에서 받은 ID를 전달합니다. 조회에 성공하면 `200 OK`와 함께 다음 `data` 필드가 반환됩니다.

| Name | Type | Description |
| --- | --- | --- |
| `onboardingId` | string | 조회한 온보딩 ID |
| `status` | string | `inprocess`(진행 중), `completed`(완료), `failed`(실패) 중 하나 |
| `sdrConfig` | object \| null | 완료 프로필이 삭제 대기 중이 아니면 프로필 `id`와 공개 코드 `code`를 반환합니다. 진행 중이거나 실패했거나 프로필이 삭제 대기 중이면 `null`입니다. |

새로 시작한 온보딩이 완료되면 `sdrConfig.id`는 해당 `onboardingId`와 같습니다. `status: "completed"`이더라도 `sdrConfig`가 `null`일 수 있으므로 프로필을 사용하기 전에 두 값을 모두 확인하세요.

형식이 올바르지 않거나 해당 워크스페이스에서 찾을 수 없는 ID에는 `404 Not Found`가 반환됩니다. 이전 방식으로 발급한 온보딩 ID는 기존 SDR 프로필이 남아 있어도 조회되지 않을 수 있습니다. 기존 ID로 `404`를 받았다면 같은 회사 URL로 온보딩 시작을 다시 요청해 **응답의 `onboardingId`와 `skipped`**를 확인하세요. 일치하는 항목이 없으면 새 온보딩을 시작할 수 있습니다.
