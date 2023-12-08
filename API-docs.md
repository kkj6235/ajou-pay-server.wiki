## Shop
### 매장 조회
<details> 
<summary> GET /shop </summary>

#### Response
```json
{ 
"_id": 2, 
"name": "만권화밥", 
"openStatus": true, 
"waitingOrderCount": 12, 
"icon": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/logo/%EB%A7%8C%EA%B6%8C%ED%99%94%EB%B0%A5.png?ref_type=heads", 
"location": "매장위치" 
}
```
</details>


### 실시간 메뉴 조회

<details> 

<summary> GET /shop/{shopId}/menu </summary>

#### Parameters
**Path**

|Param|Type|Description|
|-|-|-|
|shopId|int|가게 ID|

#### Response
```json
[
"shop": {
		"_id": 5,
		"name": "감탄떡복이",
		"openStatus": true,
		"waitingOrderCount": 6,
		"icon": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/logo/%EA%B0%90%ED%83%84%EB%96%A1%EB%B3%B6%EC%9D%B4.jpg?ref_type=heads",
		"location": "구학생회관 1층",
	},
"menus": [
		{
			"_id" : "6547bca67cfc7a8eebf5e8b8",
			"name" : "알만두튀김 16피스"
			"price" : 2500,
			"image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/gamtan/%EC%95%8C%EB%A7%8C%EB%91%90%ED%8A%80%EA%B9%8016%ED%94%BC%EC%8A%A4.jpg?ref_type=heads",
			"soldout": false
		},
		{
			"_id" : "6547bca67cfc7a8eebf5e8b8",
			"name" : "알만두튀김 16피스"
			"price" : 2500,
			"image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/gamtan/%EC%95%8C%EB%A7%8C%EB%91%90%ED%8A%80%EA%B9%8016%ED%94%BC%EC%8A%A4.jpg?ref_type=heads",
			"soldout": false
		}
	],
]

```
</details>

## Order

### 유저의 주문 현황
<details> 
<summary> GET /order </summary>

#### Response
```json
 {
        "_id": "656bb8c3fd1861cb6fa562fa",
        "userId": "656b8ec725f8b6df24ab910c",
        "shopId": 3,
        "items": [
            {
                "menuId": "6562292377dd1a645a7e960a",
                "quantity": 2
            },
            {
                "menuId": "6562292377dd1a645a7e9609",
                "quantity": 1
            }
        ],
        "paymentMethod": "MONEY",
        "waitingCount": 39,
        "takeout": true,
        "totalPrice": 22000,
        "createdTime": "2023-12-02T23:07:47.000Z",
        "status": "Pending",
        "shop": {
            "_id": 3,
            "name": "행복돈까스",
            "icon": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/logo/%ED%96%89%EB%B3%B5%EB%8F%88%EA%B9%8C%EC%8A%A4.png?ref_type=heads",
            "location": "구학생회관 1층",
            "openStatus": true,
            "waitingOrderCount": 56
        }
    },

```
</details>

### 카카오페이 결제 요청
<details> 
<summary> POST /order </summary>

#### Parameter
**Body**
|Param|Type|Description|
|-|-|-|
|shopId|int|가게 ID|
|items|array|주문한 메뉴들|
|takeout|boolean|포장 여부|

```json
{
    "shopId": 3,
    "items": [
        {
            "menuId": "6562292377dd1a645a7e960a",
            "quantity": 2
        },
	{
	     "menuId": "6562292377dd1a645a7e9609",
             "quantity": 1
	}
    ],
    "takeout": true
}

```

#### Response
```json
{
    "tms_result": false,
    "next_redirect_app_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/aInfo",
    "next_redirect_mobile_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/mInfo",
    "next_redirect_pc_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/info",
    "android_app_scheme": "kakaotalk://kakaopay/pg?url=https://online-pay.kakao.com/pay/mockup/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8",
    "ios_app_scheme": "kakaotalk://kakaopay/pg?url=https://online-pay.kakao.com/pay/mockup/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8",
    "created_at": "2023-11-27T19:57:29",
    "payment_id": "6564761982a446028d679b06"
}
```
</details>

### 카카오페이 결제 검증요청
<details> 
<summary> POST /order/approve </summary>

#### Parameter
**Body**
|Param|Type|Description|
|-|-|-|
|payment_id|string|결제 ID|
|pg_token|string|결제승인 요청을 인증하는 토큰|


```json
{
    "payment_id": "6564761982a446028d679b06",
    "pg_token" : "319e1aa9786ace9d0b36"
}


```

#### Response
```json
{
    "userId": "656374dece9431be555db855",
    "shopId": 3,
    "items": [
        {
            "menuId": "6562292377dd1a645a7e960a",
            "quantity": 3
        },
        {
            "menuId": "6562292377dd1a645a7e9609",
            "quantity": 2
        }
    ],
    "paymentMethod": "CARD",
    "waitingCount": 37,
    "takeout": true,
    "totalPrice": 36500,
    "createdTime": "2023-11-27T11:01:27.000Z",
    "_id": "6564770782a446028d679b09"
}
```
</details>

