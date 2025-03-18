## Jib 기반 컨테이너 이미지 자동화
Java 애플리케이션의 **컨테이너 이미지**를 빌드할 때, 기존 **Dockerfile** + **Docker 데몬** 방식 대신 **Google의 Jib**을 도입하여 **자동화**했습니다.  
이를 통해 **이미지 크기**를 줄이고, **빌드 시간**을 단축하며, **CI/CD** 파이프라인을 단순화할 수 있었습니다.

<br>

## 전통적인 Docker 빌드의 한계
<img width="920" alt="image" src="https://github.com/user-attachments/assets/036ecedc-fb8a-42ad-bacb-51c33616dc94" />

1. **Docker 데몬 필요**  
   - CI 환경에서 Docker 데몬을 띄워야 하므로 설정이 복잡  
   - root 권한 문제로 보안 취약점 발생 가능
2. **수동 레이어 관리**  
   - Dockerfile 작성 시 레이어 최적화를 직접 해야 함  
   - 작은 코드 변경에도 전체 이미지 재빌드 위험
3. **긴 빌드 시간**  
   - Gradle/Maven 빌드 후 다시 Docker 빌드를 실행 → 중복 작업  
4. **이미지 크기↑**  
   - 불필요한 파일이나 JDK까지 포함 → 이미지가 무거워짐

<br>

## Jib 선택 이유
<img width="920" alt="image" src="https://github.com/user-attachments/assets/9c50af2b-99f8-48e5-9669-1b17d5e68f35" />

1. **Dockerfile 불필요**  
   - Gradle/Maven 플러그인만 설정하면 이미지 생성  
2. **Docker 데몬 없이 빌드**  
   - CI/CD 환경에서 **docker** 명령 없이 이미지 푸시 가능  
3. **레이어 최적화**  
   - **의존성 / 리소스 / 클래스** 레이어 분리 → 변경된 부분만 재빌드  

<br>

### Jib 구현 방식
```kotlin
plugins {
    id("com.google.cloud.tools.jib") version "3.4.4"
    // ...
}

jib {
    from {
        image = "eclipse-temurin:17-jre-focal"
        platforms {
            platform {
                architecture = "amd64"
                os = "linux"
            }
        }
    }
    to {
        val dockerHubUsername = System.getenv("DOCKER_HUB_USERNAME") ?: "cjyeon1022"
        image = "docker.io/$dockerHubUsername/blackfriday-app"
        tags = setOf("latest", System.getenv("GITHUB_SHA") ?: version.toString())
    }
    container {
        jvmFlags = listOf("-Xms512m", "-Xmx1024m")
        ports = listOf("8080")
        environment = mapOf(
            "SPRING_PROFILES_ACTIVE" to (System.getenv("SPRING_PROFILES_ACTIVE") ?: "prod"),
            "TZ" to "Asia/Seoul",
        )
        creationTime.set("USE_CURRENT_TIMESTAMP")
    }
}
```
- from: eclipse-temurin:17-jre-focal 베이스 이미지로 최소한의 JRE 환경 구성
- to: Docker Hub로 이미지 푸시, 태그(latest, 커밋 해시 등) 지정
- container: JVM 메모리 옵션, 노출 포트(8080), 환경 변수 설정

<br>

## CI/CD 통합 (예: Github Actions)
```yml
# .github/workflows/deploy.yml (발췌)
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}

      - name: Build and Push with Jib
        run: |
          ./gradlew jib
```
- Docker Hub 로그인 후 ./gradlew jib 실행 → 자동으로 이미지 빌드 & 푸시
- Dockerfile, docker 명령어 없이도 CI/CD 환경에서 컨테이너 이미지를 생성

