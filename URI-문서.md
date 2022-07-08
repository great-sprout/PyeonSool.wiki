# 목차
## 회원
|Method|URI|type|Description|
|:--|:--|:--|:--|
|GET|/members/login|-|로그인 페이지|
|POST|/members/login|form|[로그인](#로그인)|
|POST|/members/logout|api|[로그아웃](#로그아웃)|
|GET|/members/add|-|회원가입 페이지|
|POST|/members/add|form|[회원 등록](#회원-등록)|
|GET|/members/{nickname}|-|마이 페이지|

## 키워드
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/keywords/edit|form|[키워드 수정](#키워드-수정)|

## 술
|Method|URI|type|Description|
|:--|:--|:--|:--|
|GET|/alcohols|-|술 목록 페이지|
|GET|/alcohols/{alcoholId}|-|상세 페이지|
|POST|/alcohols/{alcoholId}/like|api|[회원이 좋아하는 술에 추가](#회원이-좋아하는-술에-추가)|
|POST|/alcohols/{alcoholId}/dislike|api|[회원이 좋아하는 술 취소](#회원이-좋아하는-술-취소)|

## 리뷰
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/reviews/add|form|[리뷰 등록](#리뷰-등록)|
|POST|/reviews/{reviewId}/edit|form|[리뷰 수정](#리뷰-수정)|
|DELETE|/reviews/{reviewId}|api|[리뷰 삭제](#리뷰-삭제)|
|GET|/reviews/{reviewId}/recommend|api|[리뷰 추천/비추천 개수 조회](#리뷰-추천비추천-개수-조회)|
|POST|/reviews/{reviewId}/recommend|api|[리뷰 추천](#리뷰-추천)|
|DELETE|/reviews/{reviewId}/recommend|api|[리뷰 추천 취소](#리뷰-추천-취소)|
|POST|/reviews/{reviewId}/not-recommend|api|[리뷰 비추천](#리뷰-비추천)|
|DELETE|/reviews/{reviewId}/not-recommend|api|[리뷰 비추천 취소](#리뷰-비추천-취소)|
|POST|/reviews/add|api|[리뷰 등록](#리뷰-등록)|

---
# Description
## 로그인
- `POST /members/login`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|userId|String|form||
|password|String|form||
### Responses
#### 200 OK

## 로그아웃
- `POST /members/logout`
### Responses
#### 200 OK

## 회원 등록
- `POST /members/add`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|form||
|userId|String|form||
|password|String|form||
|phoneNumber|String|form||
|keywordIds|`List<Long>`|form|3개 선택|

### Responses
#### 200 OK

## 키워드 수정
- `POST /keywords/{keywordId}/edit`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|keywordId|`List<Long>`|form|3개 선택|

### Responses
#### 200 OK
## 회원이 좋아하는 술에 추가
- `POST /alcohols/{alcoholId}/like`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|alcoholId|Long|path||

### Responses
#### 200 OK
## 회원이 좋아하는 술 취소
- `POST /alcohols/{alcoholId}/dislike`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|alcoholId|Long|path||

### Responses
#### 200 OK
## 리뷰 등록
- `POST /reviews/add`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|alcoholId|Long|form||
|grade|Byte|form||
|content|String|form||

### Responses
#### 200 OK
## 리뷰 수정
- `POST /reviews/{reviewId}/edit`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||
|grade|Byte|form||
|content|String|form||

### Responses
#### 200 OK

## 리뷰 삭제
- `DELETE /reviews/{reviewId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK

## 리뷰 추천/비추천 개수 조회
- `GET /reviews/{reviewId}/recommend`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK
```json
{
  "likeCount": 20,
  "dislikeCount": 10
}
```

## 리뷰 추천
- `POST /reviews/{reviewId}/recommend`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK

## 리뷰 추천 취소
- `DELETE /reviews/{reviewId}/recommend`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK

## 리뷰 비추천
- `POST /reviews/{reviewId}/not-recommend`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK

## 리뷰 비추천 취소
- `DELETE /reviews/{reviewId}/not-recommend`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reviewId|Long|path||

### Responses
#### 200 OK

## 리뷰 등록
- `POST /reviews/add`

### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|alcoholId|Long|body||
|grade|Byte|body||
|content|String|body||

### Responses
#### 200 OK
