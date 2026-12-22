# Base URL 및 버전

## Base URL

```text
https://salesmap.kr/api
```

## API 버전 관리

* 현재 최신 버전: `v2`
* API 버전은 URL의 경로에 포함됩니다. 예: `/v2/deal`
* CRM과 SeA API 모두 같은 공통 Base URL과 버전 정책을 따릅니다.

## OpenAPI 명세 제공 종료

`GET /api/v2/openapi`에서 제공하던 OpenAPI JSON 명세는 더 이상 제공되지 않습니다. 각 엔드포인트의 요청·응답 형식은 [API 레퍼런스](README.md)를 참고하세요. 이 변경으로 다른 REST v2 엔드포인트의 호출 방법이 바뀌지는 않습니다.
