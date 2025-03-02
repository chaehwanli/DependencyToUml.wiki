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