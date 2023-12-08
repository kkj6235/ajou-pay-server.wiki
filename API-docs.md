<html>
<body>
<!--StartFragment--><h2 dir="auto">Shop</h2><h3 dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="">매장 조회</a></h3><ul><li dir="auto"><p dir="auto"><code>GET</code> <strong>/shop</strong></p></li><li dir="auto"><h4 dir="auto"></h4></li><li dir="auto"><h4 dir="auto">Response</h4></li><li dir="auto"><pre dir="auto" language="json" class="content-editor-code-block white code highlight js-syntax-highlight language-json"><code>{ 
"_id": 2, 
"name": "만권화밥", 
"openStatus": true, 
"waitingOrderCount": 12, 
"icon": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/logo/%EB%A7%8C%EA%B6%8C%ED%99%94%EB%B0%A5.png?ref_type=heads", 
"location": "매장위치" 
}</code></pre></li></ul><h3 dir="auto">실시간 메뉴 조회</h3><ul><li dir="auto"><p dir="auto"><code>GET</code> <strong>/shop/{shopId}/menu</strong></p></li><li dir="auto"><h4 dir="auto"></h4></li><li dir="auto"><h4 dir="auto">Parameters</h4></li><li dir="auto"><p dir="auto"><strong>Path</strong></p></li><li dir="auto">
Param | Type | Description
-- | -- | --
shopId | int | 가게 ID

</li><li dir="auto"><h4 dir="auto"></h4></li><li dir="auto"><pre dir="auto" language="json" class="content-editor-code-block white code highlight js-syntax-highlight language-json"><code>{
    "orderId" : "656bb8c3fd1861cb6fa562fa",
    "newStatus" : "Preparing"
}</code></pre></li><li dir="auto"><h4 dir="auto"></h4></li><li dir="auto"><h4 dir="auto">Responses</h4></li><li dir="auto"><pre dir="auto" language="json" class="content-editor-code-block white code highlight js-syntax-highlight language-json"><code>{
    "message": "Order status updated",
    "order": {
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
        "status": "Preparing"
    }
}</code></pre></li></ul><!--EndFragment-->
</body>
</html>## Shop

### [매장 조회]()

<details>
<summary>

`GET` **/shop**

</summary>

#### 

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
<summary>

`GET` **/shop/{shopId}/menu**

</summary>

#### 

#### Parameters

**Path**

| Param | Type | Description |
|-------|------|-------------|
| shopId | int | 가게 ID |


#### 

#### Responses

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
<summary>

`GET` **/order**

</summary>

#### 

#### Responses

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
<summary>

`POST` **/order**

</summary>

#### 

#### Parameters

**Body**

| Param | Type | Description |
|-------|------|-------------|
| shopId | Int | 가게 ID |
| items | Array | 주문한 메뉴들 |
| takeout | Boolean | 포장 여부 |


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

#### 

#### Responses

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
<summary>

`POST` **/order/approve**

</summary>

#### 

#### Parameters

**Body**

| Param | Type | Description |
|-------|------|-------------|
| payment_id | String | 결제 ID |
| pg_token | String | 결제승인 요청을 인증하는 토큰 |


#### 

#### 

```json
{
    "payment_id": "6564761982a446028d679b06",
    "pg_token" : "319e1aa9786ace9d0b36"
}
```

#### 

#### Responses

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

## Menu

### 전체 메뉴 조회

<details>
<summary>

`GET` **/menu**

</summary>

#### 

#### Responses

```json
{
        "_id": "6562292377dd1a645a7e95cc",
        "name": "공기밥",
        "price": 1000,
        "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/paldal/%EA%B3%B5%EA%B8%B0%EB%B0%A5.jpg?ref_type=heads",
        "soldout": false,
        "shopId": 0
},

{
    "_id": "6562292377dd1a645a7e95de",
    "name": "김치전골",
    "price": 5000,
    "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/dasan/%EA%B9%80%EC%B9%98%EC%A0%84%EA%B3%A8.jpg?ref_type=heads",
    "soldout": false,
    "shopId": 1
}
.....
```

</details>

### 특정 메뉴 조회

<details>
<summary>

`GET` **/menu/{menuId}**

</summary>

#### 

#### Parameters

**Path**

| Param | Type | Description |
|-------|------|-------------|
| menuId | String | 메뉴 ID |


#### 

#### Responses

```json
{
    "_id": "6562292377dd1a645a7e95de",
    "name": "김치전골",
    "price": 5000,
    "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/dasan/%EA%B9%80%EC%B9%98%EC%A0%84%EA%B3%A8.jpg?ref_type=heads",
    "soldout": false,
    "shopId": 1
}
```

</details>

## User

### 유저 로그인

<details>
<summary>

`POST` **/user/login**

</summary>

#### 

#### Parameters

**Body**

| Param | Type | Description |
|-------|------|-------------|
| loginId | String | 로그인 ID |
| password | String | 비밀번호 |


#### 

```json
{
"loginId":"mmmm",
"password":"9101112"
}
```

#### 

#### 

#### Responses

```json
{
    "createdDate": "2023-11-30T06:30:48.421Z",
    "email": "mmmm@ajou.ac.kr",
    "loginId": "mmmm",
    "name": "이민서",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65682c189b8337cacb31e00a",
    "role": {
        "isAdmin": false
    }
}
```

</details>

### 유저 회원가입

<details>
<summary>

`POST` **/user/register**

</summary>

#### 

#### Parameters

**Body**

| Param | Type | Description |
|-------|------|-------------|
| loginId | String | 로그인 ID |
| name | String | 이름 |
| password | String | 비밀번호 |
| phone | String | 휴대폰 번호 |
| email | String | 이메일 주소 |


##### 

```json
{
    "loginId" : "mmm4"
    "name": "이민구",
    "password":"9101112",
    "phone":"010-3564-5789",
    "email":"mmmm4@ajou.ac.kr"
}
```

#### 

#### Responses

```json
{
    "createdDate": "2023-12-06T13:48:53.508Z",
    "email": "mmmm4@ajou.ac.kr",
    "loginId": "mmmm4",
    "name": "이민구",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65707bc54e799a15385860aa",
    "role": {
        "isAdmin": false
    }
}
```

</details>

### 유저 정보 업데이트

<details>
<summary>

`PUT` **/user/{userId}**

</summary>

#### 

#### Parameters

**Path**

| Param | Type | Description |
|-------|------|-------------|
| userId | String | 유저 ID |


**Body**

| Param | Type | Description |
|-------|------|-------------|
| name | String | 이름 |
| password | String | 비밀번호 |
| phone | String | 휴대폰 번호 |
| email | String | 이메일 주소 |


#### 

```json
{
"name":"이민구",
"password":"9101112",
"phone":"010-3564-5789",
"email":"mmmm4@ajou.ac.kr"
}
```

#### 

#### Responses

```json
{
    "createdDate": "2023-12-06T16:11:13.996Z",
    "email": "mmmm4@ajou.ac.kr",
    "loginId": "mmm4",
    "name": "이민구",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65709d214e799a15385860ae",
    "role": {
        "isAdmin": false
    }
}
```

</details>

### 유저 로그아웃

<details>
<summary>

`GET` **/user/logout**

</summary>

#### 

#### Responses

```json
{
    "message": "Logout successful."
}
```

</details>

## Admin

### 가게 주문정보 조회

<details>
<summary>

`GET` **/admin/order**

</summary>

#### Responses

```json
[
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
        "status": "Preparing"
    },
    {
        "_id": "656bb9dafd1861cb6fa56304",
        "userId": "656b8ec725f8b6df24ab910c",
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
        "paymentMethod": "MONEY",
        "waitingCount": 40,
        "takeout": true,
        "totalPrice": 36500,
        "createdTime": "2023-12-02T23:12:26.000Z",
        "status": "Pending"
    }
]
```

</details>

### 주문 상태 변경

<details>
<summary>

`PATCH` **/admin/order**

</summary>

#### Parameters

**Body**

| Param | Type | Description |
|-------|------|-------------|
| orderId | String | 주문 ID |
| newStatus | String | 주문 상태 |


#### 

```json
{
    "orderId" : "656bb8c3fd1861cb6fa562fa",
    "newStatus" : "Preparing"
}
```

#### 

#### Responses

```json
{
    "message": "Order status updated",
    "order": {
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
        "status": "Preparing"
    }
}
```

</details>

Shop[매장 조회](https://github.com/kkj6235/ajou-pay-server/wiki/_new)GET /shopResponse{ 
"_id": 2, 
"name": "만권화밥", 
"openStatus": true, 
"waitingOrderCount": 12, 
"icon": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/logo/%EB%A7%8C%EA%B6%8C%ED%99%94%EB%B0%A5.png?ref_type=heads", 
"location": "매장위치" 
}실시간 메뉴 조회GET /shop/{shopId}/menuParametersPathParamTypeDescriptionshopIdint가게 IDResponses[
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
]Order유저의 주문 현황GET /orderResponses {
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
    },카카오페이 결제 요청POST /orderParametersBodyParamTypeDescriptionshopIdInt가게 IDitemsArray주문한 메뉴들takeoutBoolean포장 여부{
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
}Responses{
    "tms_result": false,
    "next_redirect_app_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/aInfo",
    "next_redirect_mobile_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/mInfo",
    "next_redirect_pc_url": "https://online-pay.kakao.com/mockup/v1/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8/info",
    "android_app_scheme": "kakaotalk://kakaopay/pg?url=https://online-pay.kakao.com/pay/mockup/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8",
    "ios_app_scheme": "kakaotalk://kakaopay/pg?url=https://online-pay.kakao.com/pay/mockup/b0fb6ccc131bc30b972a224e074192128ace2df5a1bbe40b60aec6c089a9e6f8",
    "created_at": "2023-11-27T19:57:29",
    "payment_id": "6564761982a446028d679b06"
}카카오페이 결제 검증요청POST /order/approveParametersBodyParamTypeDescriptionpayment_idString결제 IDpg_tokenString결제승인 요청을 인증하는 토큰{
    "payment_id": "6564761982a446028d679b06",
    "pg_token" : "319e1aa9786ace9d0b36"
}Responses{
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
}Menu전체 메뉴 조회GET /menuResponses{
        "_id": "6562292377dd1a645a7e95cc",
        "name": "공기밥",
        "price": 1000,
        "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/paldal/%EA%B3%B5%EA%B8%B0%EB%B0%A5.jpg?ref_type=heads",
        "soldout": false,
        "shopId": 0
},

{
    "_id": "6562292377dd1a645a7e95de",
    "name": "김치전골",
    "price": 5000,
    "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/dasan/%EA%B9%80%EC%B9%98%EC%A0%84%EA%B3%A8.jpg?ref_type=heads",
    "soldout": false,
    "shopId": 1
}
.....특정 메뉴 조회GET /menu/{menuId}ParametersPathParamTypeDescriptionmenuIdString메뉴 IDResponses{
    "_id": "6562292377dd1a645a7e95de",
    "name": "김치전골",
    "price": 5000,
    "image": "https://git.ajou.ac.kr/ajou-pay/jj-s3/-/raw/main/dasan/%EA%B9%80%EC%B9%98%EC%A0%84%EA%B3%A8.jpg?ref_type=heads",
    "soldout": false,
    "shopId": 1
}User유저 로그인POST /user/loginParametersBodyParamTypeDescriptionloginIdString로그인 IDpasswordString비밀번호{
"loginId":"mmmm",
"password":"9101112"
}Responses{
    "createdDate": "2023-11-30T06:30:48.421Z",
    "email": "mmmm@ajou.ac.kr",
    "loginId": "mmmm",
    "name": "이민서",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65682c189b8337cacb31e00a",
    "role": {
        "isAdmin": false
    }
}유저 회원가입POST /user/registerParametersBodyParamTypeDescriptionloginIdString로그인 IDnameString이름passwordString비밀번호phoneString휴대폰 번호emailString이메일 주소{
    "loginId" : "mmm4"
    "name": "이민구",
    "password":"9101112",
    "phone":"010-3564-5789",
    "email":"mmmm4@ajou.ac.kr"
}Responses{
    "createdDate": "2023-12-06T13:48:53.508Z",
    "email": "mmmm4@ajou.ac.kr",
    "loginId": "mmmm4",
    "name": "이민구",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65707bc54e799a15385860aa",
    "role": {
        "isAdmin": false
    }
}유저 정보 업데이트PUT /user/{userId}ParametersPathParamTypeDescriptionuserIdString유저 IDBodyParamTypeDescriptionnameString이름passwordString비밀번호phoneString휴대폰 번호emailString이메일 주소{
"name":"이민구",
"password":"9101112",
"phone":"010-3564-5789",
"email":"mmmm4@ajou.ac.kr"
}Responses{
    "createdDate": "2023-12-06T16:11:13.996Z",
    "email": "mmmm4@ajou.ac.kr",
    "loginId": "mmm4",
    "name": "이민구",
    "phone": "010-3564-5789",
    "status": true,
    "_id": "65709d214e799a15385860ae",
    "role": {
        "isAdmin": false
    }
}유저 로그아웃GET /user/logoutResponses{
    "message": "Logout successful."
}Admin가게 주문정보 조회GET /admin/orderResponses[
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
        "status": "Preparing"
    },
    {
        "_id": "656bb9dafd1861cb6fa56304",
        "userId": "656b8ec725f8b6df24ab910c",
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
        "paymentMethod": "MONEY",
        "waitingCount": 40,
        "takeout": true,
        "totalPrice": 36500,
        "createdTime": "2023-12-02T23:12:26.000Z",
        "status": "Pending"
    }
]주문 상태 변경PATCH /admin/orderParametersBodyParamTypeDescriptionorderIdString주문 IDnewStatusString주문 상태{
    "orderId" : "656bb8c3fd1861cb6fa562fa",
    "newStatus" : "Preparing"
}Responses{
    "message": "Order status updated",
    "order": {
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
        "status": "Preparing"
    }
}