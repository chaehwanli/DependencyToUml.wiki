# Gradle 플러그인 개발을 위한 테스트 코드 
Gradle 플러그인 개발을 위한 테스트 코드를 작성하겠습니다. 이 테스트 코드는 GenerateDependencyDiagramTask와 관련된 기능을 검증합니다. 
아래는 Gradle 플러그인 태스크에 대한 테스트 코드 예시입니다.

## 1. Gradle 플러그인 테스트 설정
Gradle 플러그인 테스트를 위해 build.gradle.kts에 필요한 의존성을 추가합니다.

```gradle 
dependencies {
    testImplementation("org.gradle:gradle-test-kit:7.5") // Gradle Test Kit
    testImplementation("org.junit.jupiter:junit-jupiter:5.11.1") // JUnit 5
    testImplementation("io.mockk:mockk:1.13.8") // MockK
}
```