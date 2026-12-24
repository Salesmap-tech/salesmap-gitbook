# 상품 생성

<mark style="color:yellow;">`POST`</mark> `/v2/product`

상품을 생성합니다.

**Headers**

| Name          | Value              |
| ------------- | ------------------ |
| Content-Type  | `application/json` |
| Authorization | `Bearer <token>`   |

**Body parameters**

<table><thead><tr><th width="212">Name</th><th width="98">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td>string</td><td>생성하려는 상품의 이름<br><mark style="color:red;"><strong>Required</strong></mark></td></tr><tr><td><code>price</code></td><td>number</td><td>생성할 상품의 가격. 음수도 허용합니다.<br><mark style="color:red;"><strong>Required</strong></mark></td></tr><tr><td><code>memo</code></td><td>string</td><td>상품 생성 시 작성할 메모 (평문 또는 HTML 문자열). <a href="../memo/input.md">노트 입력·미리보기 처리</a> 참고</td></tr><tr><td><code>fieldList</code></td><td>array</td><td>생성할 상품의 데이터필드<br><sup><sub>*상품의 상태 (활성화 / 비활성화) 를 입력하지 않으면 활성화 상태로 생성됩니다.</sub></sup><br><sup><sub>*상품의 종류 (일반 / 구독 (월간) / 구독 (연간))를 입력하지 않으면 일반 상품으로 생성됩니다.</sub></sup></td></tr></tbody></table>

워크스페이스에 기본 `결제 주기` 필드가 있으면 `fieldList`에 `{"name":"결제 주기","stringValue":"월"}`처럼 지정할 수 있습니다. 선택지는 `월`과 `연`이며, [상품 필드 목록](../field/list.md)의 `GET /v2/field/product`에서 확인할 수 있습니다.

`결제 주기` 항목을 생략하면 `유형`이 `구독 (월간)`인 상품은 `월`, `구독 (연간)`인 상품은 `연`으로 저장됩니다. 일반 상품에는 기본 결제 주기가 없습니다. `stringValue: null`로 항목을 명시하면 기본값을 채우지 않습니다. 저장된 결제 주기는 [상품 목록 조회](productlist.md)에서 확인할 수 있습니다.

**Response**

{% tabs %}
{% tab title="201" %}
```json
{
    "success": true,
    "data": {
        "product":
            {
                "id": "<productId>",
                "name": "생성한 상품의 이름",
                "createdAt": "2024-04-08T05:25:26.020Z"
            }
}
```
{% endtab %}
{% endtabs %}
