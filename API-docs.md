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

