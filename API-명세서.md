## 개요
모든 API는 <code>/api/v1/</code> 접두어를 사용합니다.</p>

<br>

## 인증 방식
세션 기반 인증을 사용합니다. 인증이 필요한 모든 요청에는 `X-Auth-Token` 헤더에 세션 ID를 포함해야 합니다.

<br>

## 주요 API 목록

### 상품 관리 API

메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/products | 상품 등록 | 판매자 전용
PUT | /api/v1/products/{id} | 상품 정보 수정 | 판매자 전용
DELETE | /api/v1/products/{id} | 상품 삭제 | 판매자 전용
POST | /api/v1/products/{id}/stock/increase | 재고 증가 | 판매자 전용
GET | /api/v1/products/{id} | 상품 상세 조회 | 모든 사용자
GET | /api/v1/products | 상품 목록 조회 | 모든 사용자

<br>

### 주문 관리 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/orders | 주문 생성 | 로그인 필요
POST | /api/v1/orders/{orderNumber}/cancel | 주문 취소 | 로그인 필요
GET | /api/v1/orders/{orderNumber} | 주문 조회 | 로그인 필요
GET | /api/v1/orders | 주문 목록 조회 | 로그인 필요

<br>

### 결제 관리 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/payments | 결제 처리 | 로그인 필요
POST | /api/v1/payments/{paymentNumber}/cancel | 결제 취소 | 로그인 필요
GET | /api/v1/payments/{paymentNumber} | 결제 조회 | 로그인 필요
GET | /api/v1/payments | 결제 목록 조회 | 로그인 필요

<br>

### 회원 관리 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/members/signup | 회원 가입 | 모든 사용자
POST | /api/v1/members/login | 로그인 | 모든 사용자
POST | /api/v1/members/logout | 로그아웃 | 로그인 필요
GET | /api/v1/members/profiles/me | 내 프로필 조회 | 로그인 필요
PUT | /api/v1/members/profiles/me/details | 프로필 수정 | 로그인 필요
DELETE | /api/v1/members/accounts/me | 회원 탈퇴 | 로그인 필요
POST | /api/v1/members/seller | 판매자로 전환 | 로그인 필요

<br>

### 멤버십 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/memberships/subscribe | Prime 멤버십 가입 | 로그인 필요
POST | /api/v1/memberships/unsubscribe | Prime 멤버십 해지 | Prime 회원
GET | /api/v1/memberships/status | 멤버십 상태 확인 | 로그인 필요

<br>

### 카테고리 관리 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/categories | 카테고리 생성 | 판매자 전용
PUT | /api/v1/categories/{id} | 카테고리 수정 | 판매자 전용
DELETE | /api/v1/categories/{id} | 카테고리 삭제 | 판매자 전용
GET | /api/v1/categories/all | 전체 카테고리 조회 | 모든 사용자
GET | /api/v1/categories/{id}/sub-categories | 하위 카테고리 조회 | 로그인 필요
GET | /api/v1/categories/tree | 카테고리 트리 조회 | 모든 사용자
PUT | /api/v1/categories/{id}/parent | 카테고리 부모 변경 | 판매자 전용

<br>

### 브랜드 관리 API
메서드 | 엔드포인트 | 설명 | 권한
-- | -- | -- | --
POST | /api/v1/brands | 브랜드 생성 | 판매자 전용
GET | /api/v1/brands | 전체 브랜드 조회 | 모든 사용자
GET | /api/v1/brands/{id} | 특정 브랜드 조회 | 모든 사용자
PUT | /api/v1/brands/{id} | 브랜드 수정 | 판매자 전용
GET | /api/v1/brands/by-category/{categoryId} | 카테고리별 브랜드 조회 | 모든 사용자
GET | /api/v1/brands/{brandId}/categories | 브랜드별 카테고리 조회 | 모든 사용자
POST | /api/v1/brands/{brandId}/categories/{categoryId} | 브랜드에 카테고리 추가 | 판매자 전용
DELETE | /api/v1/brands/{brandId}/categories/{categoryId} | 브랜드에서 카테고리 제거 | 판매자 전용

<br>

## 응답 형식
모든 API는 일관된 JSON 형식으로 응답합니다. 성공 시 HTTP 상태 코드 200~299를 반환하며, 실패 시 적절한 오류 코드와 메시지를 포함한 응답을 반환합니다.