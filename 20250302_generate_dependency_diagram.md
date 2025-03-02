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

## 2. 테스트 코드 작성
아래는 [GenerateDependencyDiagramTask](https://github.com/chaehwanli/DependencyToUml/wiki/20250301_plugin_development)에 대한 테스트 코드입니다.
```
package com.meteroid.dep2uml

import org.gradle.testkit.runner.GradleRunner
import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.api.Test
import java.io.File

class GenerateDependencyDiagramTaskTest {

    @Test
    fun `should generate dependency diagram`() {
        // Given
        val projectDir = createTempDir("testProject")
        val buildFile = File(projectDir, "build.gradle.kts").apply {
            writeText(
                """
                plugins {
                    id("com.meteroid.dep2uml") // 플러그인 ID
                }

                dependencyDiagram {
                    outputPath = "${'$'}{buildDir}/dependency-diagram.puml"
                }
                """.trimIndent()
            )
        }

        // When
        val result = GradleRunner.create()
            .withProjectDir(projectDir)
            .withArguments("generateDependencyDiagram")
            .withPluginClasspath()
            .build()

        // Then
        assertTrue(result.output.contains("BUILD SUCCESSFUL"))
        val outputFile = File(projectDir, "build/dependency-diagram.puml")
        assertTrue(outputFile.exists(), "Dependency diagram file should be created.")
        
        // Clean up
        projectDir.deleteRecursively()
    }
}
```

## 테스트 코드 설명
  - 1. Gradle Test Kit 사용: Gradle Test Kit을 사용하여 실제 Gradle 빌드를 실행합니다.
  - 2. 임시 프로젝트 디렉토리 생성: createTempDir를 사용하여 테스트용 임시 프로젝트 디렉토리를 생성합니다.
  - 3. build.gradle.kts 파일 작성: 테스트할 플러그인을 적용하고, 출력 경로를 설정하는 build.gradle.kts 파일을 작성합니다.
  - 4. Gradle 태스크 실행: GradleRunner를 사용하여 generateDependencyDiagram 태스크를 실행합니다.
  - 5. 결과 검증:
    - 빌드가 성공적으로 완료되었는지 확인합니다.
    - 출력 파일이 생성되었는지 확인합니다.
  - 6. 정리: 테스트가 끝난 후 임시 디렉토리를 삭제합니다.
  - 7. 추가 테스트
    - 다양한 설정 테스트: 다이어그램 스타일, 필터링 옵션 등을 설정하여 다양한 시나리오에 대한 테스트를 추가할 수 있습니다.
    - 예외 처리 테스트: 잘못된 설정이나 의존성이 없는 경우의 예외 처리를 테스트합니다.

이 테스트 코드를 통해 Gradle 플러그인의 기본 기능을 검증할 수 있으며, 향후 추가적인 기능이 구현될 때마다 테스트를 확장할 수 있습니다.