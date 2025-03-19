## 세션 기반 회원가입 및 로그인 Redis와 Spring Session을 활용한 구현
우리 프로젝트에서는 분산 환경에서도 안정적인 인증 시스템이 필요했습니다. Spring Security 프레임워크 대신 Redis와 Spring Session을 활용하여 세션 기반 인증 시스템을 직접 구현했습니다.

<br>

## 인증 방식 선택: JWT vs 세션
인증 시스템 설계 시 JWT(JSON Web Token)와 세션 기반 인증 중 선택해야 했습니다.

<br>

**JWT 방식의 특징**
- 무상태성(Stateless): 서버에 상태 저장 불필요
- 확장성: 서버 확장에 제약 없음
- 오버헤드 감소: 데이터베이스 조회 불필요

<br>

**세션 방식의 특징**
- 보안성: 민감한 정보가 클라이언트에 노출되지 않음
- 즉시 무효화: 세션을 서버에서 즉시 제거 가능
- 메모리 효율성: 클라이언트-서버 간 전송 데이터 최소화
- 세션 불일치 위험: 분산 환경에서 세션 공유 문제 발생 가능


<br>

## 세션 관리 방식 비교와 Redis 세션 클러스터링
### 세션관리의 주요 방식들
서버 확장 환경에서 사용자 세션을 관리하는 방식은 크게 세 가지로 나눌 수 있다.

<br>

### 1. Sticky Session
<img width="885" alt="image" src="https://github.com/user-attachments/assets/79a2b93f-4726-4606-af36-73f824b1bf85" />

<br>

**동작 원리:**
- 사용자가 처음 접속하면 로드 밸런서는 해당 사용자를 특정 서버에 할당합니다.
- 로드 밸런서는 이후 해당 사용자의 모든 요청을 항상 같은 서버로 전달합니다.
- 세션 정보는 각 서버의 로컬 메모리에만 저장됩니다.

**장점:**
- 구현이 간단하고 추가 인프라가 필요 없습니다.
- 서버 내부에서만 세션을 처리하므로 응답 시간이 빠릅니다.
- 네트워크 오버헤드가 없습니다.

**단점:**
- 서버에 장애가 발생하면 해당 서버의 모든 세션이 손실됩니다.
- 사용자 수가 서버별로 불균형하게 분포될 수 있어 일부 서버에 부하가 집중될 수 있습니다.
- 서버를 확장하거나 축소할 때 세션 재분배가 어렵습니다.
- 서버 유지보수 시 사용자 세션이 끊길 수 있습니다.


<br>

### 2. Session Replication
<img width="885" alt="image" src="https://github.com/user-attachments/assets/fe936302-66f5-4b92-8736-861b6c0bf863" />

<br>

**동작 원리:**
- 사용자가 특정 서버에 접속하여 세션을 생성하면, 이 세션 데이터는 클러스터 내 모든 서버에 복제됩니다.
- 세션 데이터가 변경될 때마다 변경사항이 모든 서버에 실시간으로 전파됩니다.
- 로드 밸런서는 세션을 고려하지 않고 자유롭게 요청을 분산할 수 있습니다.

**장점:**
- 서버 장애 발생 시에도 다른 서버에서 세션을 계속 사용할 수 있습니다.
- 로드 밸런서가 단순하게 구성될 수 있으며, 효율적인 부하 분산이 가능합니다.
- 서버 유지보수나 재시작 시에도 사용자 경험이 중단되지 않습니다.

**단점:**
- 서버 수가 증가할수록 복제해야 할 데이터와 서버가 늘어나 오버헤드가 증가합니다.
- 모든 서버가 모든 세션 데이터를 저장하므로 메모리 사용량이 증가합니다.
- 세션 데이터가 많을 경우 네트워크 트래픽이 증가하고 성능이 저하될 수 있습니다.
- 복제 중 일시적인 불일치가 발생할 수 있습니다.

<br>

### 3. Redis 세션 클러스터링
<img width="885" alt="image" src="https://github.com/user-attachments/assets/b0f4d12e-6c8f-40ec-9f05-e089b7f61987" />

<br>

**동작 원리:**
- 모든 세션 데이터는 별도의 Redis 서버에 저장됩니다.
- 애플리케이션 서버는 세션이 필요할 때 Redis에서 가져와 사용합니다.
- 로드 밸런서는 세션을 고려하지 않고 요청을 자유롭게 분산할 수 있습니다.

**장점:**
- 서버 장애 시에도 세션이 유지됩니다.
- 서버 확장이 용이하며 새 서버도 기존 세션에 접근할 수 있습니다.
- 메모리 사용이 효율적입니다 (필요한 세션만 로드).
- 세션 데이터 중앙 관리가 가능합니다.

**단점:**
- Redis 서버가 단일 장애점이 될 수 있습니다 (Redis 클러스터로 해결 가능).
- 추가 인프라 설정이 필요합니다.
- 세션 접근 시 네트워크 지연이 발생할 수 있습니다.

<br>

## Spring Session과 Redis 통합의 내부 동작 원리
### Spring Session 선택 배경
Spring Session은 HttpSession을 추상화하여 여러 환경에서 일관된 세션 관리를 가능하게 하는 프레임워크입니다. 다음과 같은 이유로 Spring Session을 선택했습니다.

1. **서블릿 컨테이너 독립성**: Tomcat, Jetty 등 서블릿 컨테이너에 관계없이 동일한 방식으로 세션 관리
2. **투명한 통합**: 기존 코드 변경 없이 HttpSession API를 그대로 사용하면서 저장소만 변경 가능
3. **다양한 저장소 지원**: Redis, JDBC, MongoDB 등 다양한 백엔드 저장소 지원

<br>

Spring Session은 서블릿 필터를 기반으로 동작합니다. `@EnableRedisHttpSession` 어노테이션을 사용하면 다음과 같은 과정으로 세션이 관리됩니다.

1. **필터 등록**: `DelegatingFilterProxy`가 서블릿 필터 체인에 등록되어 모든 HTTP 요청을 가로챕니다.
2. **세션 ID 추출**: 쿠키에서 세션 ID를 추출하거나 새 세션을 생성합니다.
3. **Redis 조회**: 세션 ID를 키로 사용하여 Redis에서 세션 데이터를 조회합니다.
4. **세션 컨텍스트 설정**: 조회된 세션 데이터로 `SessionRepositoryRequestWrapper`를 생성합니다.
5. **요청 처리**: 애플리케이션에서 `HttpSession`을 사용하면 내부적으로 Redis에 저장된 세션에 접근합니다.
6. **응답 시 세션 저장**: 요청 처리가 완료되면 변경된 세션 데이터를 Redis에 자동으로 저장합니다.

이러한 과정이 모두 투명하게 이루어지므로, 개발자는 기존 `HttpSession` API를 그대로 사용하면서 분산 환경의 이점을 얻을 수 있습니다.

<br>

### Redis 세션 관리 흐름
<img width="885" alt="image" src="https://github.com/user-attachments/assets/ef38dd5f-b3d2-4087-940b-7dd55f08e55f" />

<br>

사용자가 로그인하는 순간부터 세션이 생성되고 저장되는 과정, 그리고 이후 요청이 처리되는 전체 과정을 시각적으로 확인할 수 있습니다. <br>
인터셉터가 Redis와 직접 통신하며 세션을 검증하는 과정과, 서비스 레이어에서 세션을 생성하고 관리합니다. <br>
이 구조에서는 모든 애플리케이션 서버가 동일한 Redis 인스턴스를 세션 저장소로 사용하기 때문에, 사용자는 어떤 서버에 연결되더라도 일관된 세션 상태를 유지할 수 있습니다. <br>
Spring Session 프레임워크의 강점은 이러한 모든 과정이 개발자에게 투명하게 이루어진다는 점입니다. 개발자는 기존 `HttpSession` API를 그대로 사용하면서도, 추가 코드 작성 없이 분산 환경에서의 세션 관리라는 복잡한 문제를 효과적으로 해결할 수 있습니다.


<br>

### Redis와의 통합 구현
Spring Session Data Redis는 Redis를 세션 저장소로 사용하기 위한 구현체입니다. 이 조합을 선택한 주요 이유는 다음과 같습니다.

1. **성능**: Redis의 인메모리 특성으로 인한 빠른 세션 접근 속도
2. **TTL 지원**: Redis의 키 만료 기능을 활용한 효율적인 세션 만료 처리
3. **데이터 구조**: Redis의 Hash 자료구조를 활용한 효율적인 세션 속성 관리
4. **클러스터링**: Redis 클러스터를 통한 고가용성 확보

Spring Session은 다음과 같은 방식으로 Redis에 세션 데이터를 저장합니다.

1. **키 구조**: `spring:session:sessions:{세션ID}` 형식의 키 사용
2. **Hash 구조**: 세션의 각 속성은 Redis Hash의 필드-값 쌍으로 저장
3. **만료 관리**: Redis의 EXPIRE 명령어를 사용하여 세션 타임아웃 설정


<br>

### 주요 구현 코드
Redis 세션 설저을 위한 코드는 이렇게 구성했습니다.

```kotlin
@Configuration
@EnableRedisHttpSession(
    maxInactiveIntervalInSeconds = 3600,  // 세션 유효 시간 1시간
    redisNamespace = "blackfriday:session"  // Redis 키 네임스페이스
)
class RedisConfig(
    @Value("\${spring.data.redis.host}")
    private val host: String,

    @Value("\${spring.data.redis.port}")
    private val port: Int
) {
    @Bean
    fun redisConnectionFactory(): RedisConnectionFactory {
        val redisStandaloneConfiguration = RedisStandaloneConfiguration().apply {
            hostName = host
            this.port = port
        }
        return LettuceConnectionFactory(redisStandaloneConfiguration)
    }

    @Bean
    fun springSessionDefaultRedisSerializer(): RedisSerializer<Any> {
        // Kotlin 객체 직렬화를 위한 설정
        val objectMapper = ObjectMapper().apply {
            registerModule(KotlinModule.Builder().build())
            registerModule(JavaTimeModule())
            disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        }
        return GenericJackson2JsonRedisSerializer(objectMapper)
    }
}
```

<br>

**세션 관리를 위한 서비스 클래스 구현**

```kotlin
@Service
class SessionService(
    private val httpSession: HttpSession
) {
    companion object {
        private const val USER_KEY = "USER"
    }

    fun createSession(member: Member) {
        val sessionUser = SessionUser(
            id = member.id!!,
            email = member.email,
            roles = member.membershipType.getRoleNames()
        )
        httpSession.setAttribute(USER_KEY, sessionUser)
    }

    fun getSessionUser(): SessionUser? {
        return httpSession.getAttribute(USER_KEY) as? SessionUser
    }

    fun removeSession() {
        httpSession.invalidate()
    }
}
```

Redis 세션을 클러스팅을 통해, 트래픽 증가 시 애플리케이션 서버를 수평적으로 확장해도 세션 관리에 영향이 없도록 설계를 했습니다.