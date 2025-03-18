```mermaid
erDiagram
    BRAND {
      BIGINT id PK
      VARCHAR name
      VARCHAR description
      VARCHAR logoUrl
      VARCHAR websiteUrl
      BOOLEAN isActive
    }
    
    CATEGORY {
      BIGINT id PK
      VARCHAR name
      INT depth
      BIGINT parentId "FK self-reference"
      BIGINT sellerId "FK to MEMBER.id"
      INT displayOrder
      BOOLEAN isDeleted
    }
    
    CATEGORY_BRAND_MAPPING {
      BIGINT id PK
      BIGINT categoryId "FK to CATEGORY.id"
      BIGINT brandId "FK to BRAND.id"
    }
    
    CATEGORY_CLOSURE {
      BIGINT id PK
      BIGINT ancestor "FK to CATEGORY.id"
      BIGINT descendant "FK to CATEGORY.id"
      INT depth
    }
    
    MEMBER {
      BIGINT id PK
      VARCHAR name
      VARCHAR email
      %% 기타 회원 관련 필드들...
    }
    
    PRODUCT {
      BIGINT id PK
      VARCHAR name
      TEXT description
      DECIMAL price
      INT stockQuantity
      BIGINT categoryId "FK to CATEGORY.id"
      BIGINT brandId "FK to BRAND.id"
    }
    
    ORDERS {
      BIGINT id PK
      BIGINT memberId "FK to MEMBER.id"
      DATETIME orderDate
      %% 기타 주문 관련 필드들...
    }
    
    ORDER_ITEM {
      BIGINT id PK
      BIGINT orderId "FK to ORDERS.id"
      BIGINT productId "FK to PRODUCT.id"
      INT quantity
      DECIMAL price
    }
    
    PAYMENT {
      BIGINT id PK
      BIGINT orderId "FK to ORDERS.id"
      DECIMAL amount
      DATETIME paymentDate
      %% 기타 결제 관련 필드들...
    }
    
    %% 관계 설정
    %% 카테고리와 브랜드 매핑
    CATEGORY_BRAND_MAPPING }o--|| CATEGORY : "maps to"
    CATEGORY_BRAND_MAPPING }o--|| BRAND : "maps to"
    
    %% 카테고리 계층 (Closure Table)
    CATEGORY_CLOSURE }o--|| CATEGORY : "ancestor"
    CATEGORY_CLOSURE }o--|| CATEGORY : "descendant"
    
    %% 제품은 카테고리와 브랜드에 속함
    PRODUCT }o--|| CATEGORY : "belongs to"
    PRODUCT }o--|| BRAND : "belongs to"
    
    %% 주문 관련 관계
    ORDERS }o--|| MEMBER : "placed by"
    ORDER_ITEM }o--|| ORDERS : "belongs to"
    ORDER_ITEM }o--|| PRODUCT : "refers to"
    PAYMENT }o--|| ORDERS : "for order"
    
    %% 카테고리의 seller (Member)
    CATEGORY }o--|| MEMBER : "seller"
```