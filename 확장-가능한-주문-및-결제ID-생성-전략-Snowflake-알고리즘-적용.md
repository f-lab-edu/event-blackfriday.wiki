## 확장 가능한 주문 및 결제ID 생성 전략 Snowflake 알고리즘 적용
블랙 프라이데이 같은 대규모 할인 행사에서는 짧은 시간에 엄청난 수의 주문과 결제가 한꺼번에 몰립니다. 이런 상황에서 주문번호와 결제번호를 중복 없이 빠르게 생성하는 것은 시스템 안정성의 핵심 이라고 생각합니다.
우리 프로젝트는 이 문제를 해결하기 위해 트위터가 개발한 Snowflake 알고리즘을 도입했습니다. 이 방식을 통해 여러 서버에서 동시에 수많은 ID를 생성하더라도 충돌이 발생하지 않으며, 초당 수십만 개의 주문번호와 결제번호를 처리할 수 있는 시스템을 구축했습니다.

<br>

## 일반적인 ID 생성 방식의 한계
대규모 트래픽 처리 시 일반적인 ID 생성 방식은 여러 문제점을 가지고 있습니다.

<br>

### 1. 데이터베이스 자동 증가(Auto Increment)
```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  order_number VARCHAR(255) UNIQUE NOT NULL,
  -- 다른 필드들...
);
```
- ✅ 장점: 구현이 간단하고 직관적입니다.
- ❌ 단점: 분산 시스템에서 단일 실패 지점(Single Point of Failure)이 됩니다. 대규모 트래픽에서 병목 현상이 발생할 수 있으며, 샤딩된 환경에서는 중복 ID가 생성될 위험이 있습니다.

<br>

### 2. UUID(Universally Unique Identifier)
```kotlin
import java.util.UUID

fun generateOrderNumber(): String {
    return UUID.randomUUID().toString()
}
```
- ✅ 장점: 분산 환경에서 충돌 가능성이 극히 낮고, 중앙 조정 없이 독립적으로 생성 가능합니다.
- ❌ 단점: 길이가 길고(36자), 정렬이 어려우며, 인덱싱 성능에 영향을 줄 수 있습니다. 또한 순차적이지 않아 시간 순서를 파악하기 어렵습니다.

<br>

### 3. 중앙화된 ID 생성 서비스
```kotlin
@Service
class SequenceGeneratorService(
    private val redisTemplate: RedisTemplate<String, String>
) {
    fun generateOrderNumber(): String {
        val nextValue = redisTemplate.opsForValue().increment("order_sequence") ?: 1
        return "ORD$nextValue"
    }
}
```
- ✅ 장점: 순차적인 ID를 보장하고 일관성을 유지할 수 있습니다.
- ❌ 단점: 중앙 서비스에 의존하므로 단일 실패 지점이 되며, 확장성이 제한됩니다. 네트워크 지연과 서비스 부하 증가의 원인이 될 수 있습니다.

<br>

## Snowflake 알고리즘: 분산 환경에 최적화된 해결책
Snowflake 알고리즘은 Twitter에서 개발한 분산 시스템용 ID 생성 방식으로, 64비트 정수를 사용하여 고유하고 정렬 가능한 ID를 생성합니다.

<br>

```markdown
+----------------------------------------------------------+
|                       64 비트 정수                         |
+----------------------------------------------------------+
| 타임스탬프 (41비트)  |  워커 ID (10비트)  |  시퀀스 (12비트)      |
| (밀리초 단위 시간)   |  (서버/프로세스 ID) |  (순차 번호)          |
+--------------------+-------------------+-----------------+
  |                      |                    |
  v                      v                    v
시간 기준 정렬          분산 환경 지원           같은 밀리초 내 구분
(최대 69년)          (최대 1,024개)        (밀리초당 최대 4,096개)
```
- Timestamp (41비트): 밀리초 단위의 시간 정보 (69년 동안 고유한 값)
- Worker ID (10비트): 서버 또는 프로세스의 고유 식별자 (최대 1,024개)
- Sequence (12비트): 같은 밀리초 내에서 생성된 순차 번호 (최대 4,096개)

<br>

## 우리 프로젝트의 Snowflake 구현
본 프로젝트에서는 Kotlin과 Spring Boot 환경에서 Snowflake 알고리즘을 최적화하여 구현했습니다. <br>
주문 및 결제 ID를 각각 다른 프리픽스로 구분하고, 로직은 재사용할 수 있도록 설계했습니다.

<br>

### 기본 Snowflake 생성기
아래는 우리 프로젝트에서 구현한 핵심 Snowflake 생성 코드 입니다.

```kotlin
abstract class SnowflakeGenerator {
    companion object {
        const val SEQUENCE_BITS = 12L                // 시퀀스에 사용할 비트 수 (최대 4,096개)
        const val EPOCH_TIMESTAMP = 1704034800000L   // 기준 시작 시간 (2024-01-01 00:00:00 UTC)
                                                    // 이 시간부터의 경과 시간을 저장하여 비트 수를 절약함

        const val INITIAL_SEQUENCE = 0               // 시퀀스 초기값
        const val INITIAL_TIMESTAMP = -1L            // 마지막 타임스탬프 초기값
        const val MINUS_ONE = -1L                    // 비트 연산에 사용할 상수
        const val ZERO = 0                           // 시퀀스 리셋에 사용할 상수
    }

    // 시퀀스 마스크 생성 (12비트에 해당하는 값: 0000...0000 1111 1111 1111)
    private val sequenceMask = MINUS_ONE xor (MINUS_ONE shl SEQUENCE_BITS.toInt())
    
    // 시퀀스 카운터 (원자적 연산을 위해 AtomicInteger 사용)
    private val sequence = AtomicInteger(INITIAL_SEQUENCE)
    
    // 마지막으로 ID를 생성한 타임스탬프 (동시성 제어를 위해 AtomicLong 사용)
    private var lastTimestamp = AtomicLong(INITIAL_TIMESTAMP)

    // 다음 ID 생성 (동시성 문제 방지를 위해 synchronized 사용)
    @Synchronized
    protected fun nextId(): Long {
        // 현재 시간 가져오기
        var timestamp = System.currentTimeMillis()
        val currentLastTimestamp = lastTimestamp.get()

        // 시간이 역행한 경우 예외 발생 (서버 시간 조정 등의 문제)
        check(timestamp >= currentLastTimestamp) { "Clock moved backwards. Refusing to generate id" }

        if (timestamp == currentLastTimestamp) {
            // 같은 밀리초 내에서는 시퀀스 값 증가
            val currentSequence = sequence.getAndIncrement() and sequenceMask.toInt()
            
            if (currentSequence == ZERO) {
                // 시퀀스가 최대값을 초과한 경우, 다음 밀리초까지 대기
                timestamp = waitNextMillis(currentLastTimestamp)
            }
        } else {
            // 다른 밀리초인 경우 시퀀스 초기화
            sequence.set(ZERO)
        }

        // 마지막 타임스탬프 업데이트
        lastTimestamp.set(timestamp)

        // 최종 ID 생성: (타임스탬프 - 기준시간) << 12 | 시퀀스값
        // 시간 정보가 상위 비트에 위치하여 시간순 정렬이 가능함
        return ((timestamp - EPOCH_TIMESTAMP) shl SEQUENCE_BITS.toInt()) or sequence.get().toLong()
    }

    // 다음 밀리초까지 대기하는 메서드
    private fun waitNextMillis(lastTimestamp: Long): Long {
        var timestamp = System.currentTimeMillis()
        // 현재 시간이 마지막 타임스탬프보다 커질 때까지 대기 (스핀락)
        while (timestamp <= lastTimestamp) {
            timestamp = System.currentTimeMillis()
        }
        return timestamp
    }
}
```

<br>

### 주문 및 결제 ID 생성기
Snowflake 알고리즘을 기반으로 실제 비즈니스 요구사항에 맞게 확장한 생성기 구현
```kotlin
// 모든 ID 생성기의 공통 인터페이스
interface NumberGenerator {
    fun generate(): String  // 문자열 형태의 ID 반환
}

// 주문번호 생성기 - SnowflakeGenerator를 상속받아 주문 전용 접두사 추가
@Component
class OrderNumberGenerator : SnowflakeGenerator(), NumberGenerator {
    companion object {
        const val PREFIX = "ORD"  // 주문번호 접두사 (사람이 식별하기 쉽게 함)
    }

    // Snowflake ID 앞에 ORD 접두사를 붙여 반환
    override fun generate(): String = "$PREFIX${nextId()}"
}

// 결제번호 생성기 - SnowflakeGenerator를 상속받아 결제 전용 접두사 추가
@Component
class PaymentNumberGenerator : SnowflakeGenerator(), NumberGenerator {
    companion object {
        const val PREFIX = "PAY"  // 결제번호 접두사
    }

    // Snowflake ID 앞에 PAY 접두사를 붙여 반환
    override fun generate(): String = "$PREFIX${nextId()}"
}
```

<br>

### 실제 서비스에서의 적용
주문 및 결제 서비스에서는 생성된 ID 생성기를 주입받아 사용합니다.
```kotlin
// 주문 서비스에서 Snowflake ID 생성기 활용
@Service
class OrderService(
    // ... 다른 의존성
    private val orderNumberGenerator: OrderNumberGenerator,  // Snowflake 기반 주문번호 생성기 주입
) {
    // 주문 생성 메서드
    fun createOrder(memberId: Long, request: CreateOrderRequest): OrderResponse {
        // ... 주문 생성 전 검증 로직
        
        // Snowflake 알고리즘으로 고유한 주문번호 생성
        // 대규모 트래픽 상황에서도 충돌 없이 순차적 ID 생성 가능
        val orderNumber = orderNumberGenerator.generate()
        
        val order = Order(
            orderNumber = orderNumber,  // 생성된 주문번호 사용
            memberId = memberId,
            totalAmount = calculateTotalAmount(request.items),
            status = OrderStatus.WAITING,
        )
        
        // ... 주문 저장 및 후속 처리
    }
}
```

```kotlin
// 결제 서비스에서 Snowflake ID 생성기 활용
@Service
class PaymentService(
    // ... 다른 의존성
    private val paymentNumberGenerator: PaymentNumberGenerator,  // Snowflake 기반 결제번호 생성기 주입
) {
    // 결제 처리 메서드
    fun processPayment(memberId: Long, request: PaymentRequest): PaymentResponse {
        // ... 결제 전 검증 로직
        
        // 결제 엔티티 생성 - Snowflake 알고리즘으로 고유 결제번호 생성
        val payment = Payment(
            paymentNumber = paymentNumberGenerator.generate(),  // 고유한 결제번호 생성
            orderNumber = request.orderNumber,                  // 주문번호 참조
            memberId = memberId,
            amount = request.amount,
            status = PaymentStatus.PENDING,
        )
        
        // ... 결제 저장 및 후속 처리
    }
}
```

<br>

## Snowflake 알고리즘의 이점
우리 프로젝트에서 Snowflake 알고리즘을 적용함으로써 얻은 이점은 다음과 같습니다.

1. **분산 환경에서 고성능**: 서버 간 조정 없이 독립적으로 ID 생성 가능
2. **시간 기반 정렬**: 생성된 ID가 시간 순서대로 정렬되어 조회 성능 향상
3. **충돌 방지**: 대규모 트래픽에서도 ID 충돌 가능성 최소화
4. **효율적인 저장**: 64비트 정수로 저장되므로 UUID보다 저장 공간 효율적
5. **가독성**: 숫자 ID에 접두사를 붙여 인간이 식별하기 쉽게 구성

<br>

## 확장 가능성
현재 구현은 단일 서버 환경에 맞추어져 있지만, 분산 시스템으로 확장할 경우 다음과 같은 방식으로 발전시킬 수 있습니다.
```kotlin
abstract class DistributedSnowflakeGenerator {
    companion object {
        const val TIMESTAMP_BITS = 41L       // 시간 정보용 비트 (약 69년)
        const val WORKER_ID_BITS = 10L       // 워커 ID용 비트 (최대 1,024개 서버)
        const val SEQUENCE_BITS = 12L        // 시퀀스용 비트 (밀리초당 최대 4,096개)
        const val EPOCH_TIMESTAMP = 1704034800000L  // 기준 시간 (2024-01-01)
        
        // 워커 ID 최대값 계산 (0 ~ 1023)
        const val MAX_WORKER_ID = -1L ^ (-1L shl WORKER_ID_BITS.toInt())
    }
    
    private val workerId: Long  // 서버 식별자 (환경설정 또는 서비스 디스커버리에서 가져옴)
    
    init {
        // 워커 ID 범위 검증
        require(workerId in 0..MAX_WORKER_ID) { 
            "워커 ID는 0에서 $MAX_WORKER_ID 사이여야 합니다."
        }
    }
    
    // ... 타임스탬프 및 시퀀스 관련 필드
    
    protected fun nextId(): Long {
        // ... 시간 및 시퀀스 처리 로직
        
        // ID 생성: 41비트 타임스탬프 + 10비트 워커ID + 12비트 시퀀스
        return ((timestamp - EPOCH_TIMESTAMP) shl (WORKER_ID_BITS + SEQUENCE_BITS).toInt()) or
               (workerId shl SEQUENCE_BITS.toInt()) or  // 워커 ID를 중간 10비트에 배치
               sequence.get().toLong()                  // 시퀀스를 하위 12비트에 배치
    }
}
```
여기서 workerId는 각 서버나 인스턴스를 식별하는 고유 ID로, 다음과 같은 다양한 방법으로 할당할 수 있습니다.

1. **설정 파일**: 각 서버의 설정 파일에 고유 ID 지정
2. **자동 할당**: Zookeeper, etcd와 같은 분산 코디네이터를 사용해 동적 할당
3. **네트워크 기반**: 서버 IP 주소나 MAC 주소의 일부를 해싱하여 사용
4. **Kubernetes**: Pod 이름이나 메타데이터에서 ID 추출

<br>

이 방식으로 최대 1,024개의 서버 또는 프로세스가 각각 초당 최대 4백만 개의 ID를 생성할 수 있어, 대규모 이커머스 이벤트에서도 안정적으로 운영할 수 있습니다.