# 목차
## 회원
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/members/login|form|[로그인](#로그인)|
|POST|/members/logout|api|[로그아웃](#로그아웃)|
|POST|/members|form|[회원 등록](#회원-조회)|

## 키워드
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/keywords/{id}/edit|form|[키워드 수정](#키워드-수정)|

## 회원이 선호하는 술
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/preffered-alcohols|api|[회원이 선호하는 술 추가](#회원이-선호하는-술-추가)|
|DELETE|/preffered-alcohols/{id}|api|[회원이 선호하는 술 삭제](#회원이-선호하는-술-삭제)|

## 리뷰
|Method|URI|type|Description|
|:--|:--|:--|:--|
|POST|/reviews|form|[리뷰 등록](#리뷰-등록)|
|POST|/reviews/{id}|form|[리뷰 수정](#리뷰-수정)|
|DELETE|/reviews/{id}|api|[리뷰 삭제](#리뷰-삭제)|
|PATCH|/reviews/{id}/recommendation|api|[리뷰 추천/비추천](#리뷰-추천-비추천)|
