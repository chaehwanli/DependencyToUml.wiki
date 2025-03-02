Gradle 프로젝트의 **패키지 및 의존성 정보를 포함하는 PlantUML 문자열을 생성하는 기능**을 테스트하는 코드를 작성해보겠습니다.  

이 테스트에서는 **MockK**를 사용하여 `Project`, `Configuration`, `ResolvedDependency` 등을 모킹하여 검증합니다.

---

## **📌 테스트 코드 (Kotlin, JUnit 5, MockK 사용)**  
```kotlin
import com.meteroid.dep2uml.analyzer.DefaultGradleDependencyAnalyzer
import io.mockk.mockk
import io.mockk.every
import org.gradle.api.Project
import org.gradle.api.artifacts.Configuration
import org.gradle.api.artifacts.ResolvedConfiguration
import org.gradle.api.artifacts.ResolvedDependency
import org.junit.jupiter.api.Assertions.assertEquals

import org.junit.jupiter.api.Test

class DependencyGraphGeneratorTest {
    @Test
    fun `should generate correct PlantUML string with package and dependencies`() {
        // Mock project and configuration
        val project = mockk<Project>()
        val configuration = mockk<Configuration>()
        val resolvedConfiguration = mockk<ResolvedConfiguration>()
        val dependencyA = mockk<ResolvedDependency>()
        val dependencyB = mockk<ResolvedDependency>()
        val dependencyC = mockk<ResolvedDependency>()

        // Mock returns
        every { project.configurations } returns mockk {
            every { iterator() } returns mutableSetOf(configuration).iterator()
        }
        every { configuration.isCanBeResolved } returns true
        every { configuration.name } returns "implementation"
        every { configuration.resolvedConfiguration } returns resolvedConfiguration
        every { resolvedConfiguration.firstLevelModuleDependencies } returns setOf(dependencyA)

        // dependency A
        every { dependencyA.moduleGroup } returns "com.example"
        every { dependencyA.moduleName } returns "libraryA"
        every { dependencyA.moduleVersion } returns "1.0.0"
        every { dependencyA.children } returns setOf(dependencyB, dependencyC)

        // dependency B (sub-dependency of A)
        every { dependencyB.moduleGroup } returns "com.example.utils"
        every { dependencyB.moduleName } returns "libraryB"
        every { dependencyB.moduleVersion } returns "1.2.0"
        every { dependencyB.children } returns emptySet()

        // dependency C (sub-dependency of A)
        every { dependencyC.moduleGroup } returns "org.example"
        every { dependencyC.moduleName } returns "libraryC"
        every { dependencyC.moduleVersion } returns "2.0.0"
        every { dependencyC.children } returns emptySet()

        // Running PlantUML string generation function
        val analyzer = DefaultGradleDependencyAnalyzer()
        val defaultPlantUMLGenerator = DefaultPlantUMLGenerator()
        val result = defaultPlantUMLGenerator.buildPlantUMLContent(analyzer.analyzeProject(project))

        // 예상되는 PlantUML 문자열
        val expected = """
            @startuml
            package com.example {
                class libraryA {
                    version : 1.0.0
                }
            }
            package com.example.utils {
                class libraryB {
                    version : 1.2.0
                }
            }
            package org.example {
                class libraryC {
                    version : 2.0.0
                }
            }
            com.example.libraryA --> com.example.utils.libraryB
            com.example.libraryA --> org.example.libraryC
            @enduml
        """.trimIndent()

        // 결과 검증
        assertEquals(expected, result)
    }
}
```

---

## **📌 테스트 대상 함수 (패키지 포함 PlantUML 생성)**
이 테스트 코드는 아래 함수를 검증하는 용도로 작성되었습니다.

```kotlin
    fun buildPlantUMLContent(dependencies: List<DependencyInfo>): String {
        val sb = StringBuilder()
        sb.append("@startuml\n")
        val packageMap = mutableMapOf<String, MutableList<String>>()

        // Collecting package and class information
        dependencies.forEach { dep ->
            packageMap.computeIfAbsent(dep.group) { mutableListOf() }.add(dep.name)
        }

        // Package and class definitions
        packageMap.forEach { (group, names) ->
            sb.append("package $group {\n")
            names.forEach { name ->
                sb.append("    class $name {\n")
                sb.append("        version : ${dependencies.find { it.name == name }?.version}\n")
                sb.append("    }\n")
            }
            sb.append("}\n")
        }

        // 의존성 관계 추가
        dependencies.forEach { dep ->
            // Add relationships using actual dependency names
            // For example, let dep.dependencies be a list of names of other packages that the dependency depends on.
            dep.dependencies.forEach { dependencyName ->
                sb.append("${dep.group}.${dep.name} --> $dependencyName\n")
            }
        }

        sb.append("@enduml")
        return sb.toString()
    }

```
---
## **📌 추가적으로 수정된 코드 **

dependency_to_uml/src/main/kotlin/com/meteroid/dep2uml/model/DependencyInfo.kt
```kotlin
data class DependencyInfo(
    val group: String,
    val name: String,
    val version: String,
    val type: DependencyType,
    val dependencies: List<String> = emptyList() // 의존관계를 표시하기 위해 추가
)
```
dependency_to_uml/src/main/kotlin/com/meteroid/dep2uml/analyzer/DefaultGradleDependencyAnalyzer.kt
```kotlin
    private fun analyzeDependency(
        dependency: ResolvedDependency,
        processed: MutableSet<String> = mutableSetOf(),
        configurationName: String
    ): List<DependencyInfo> {
        val key = "${dependency.moduleGroup}:${dependency.moduleName}"
        if (key in processed) {
            return emptyList()
        }

        processed.add(key)
        val typeOfConfigurationName = DependencyConfiguration.fromConfigurationName(configurationName)

        val childDependencies = dependency.children.map { "${it.moduleGroup}.${it.moduleName}" } // 의존 관계 추가

        return listOf(
            DependencyInfo(
                group = dependency.moduleGroup,
                name = dependency.moduleName,
                version = dependency.moduleVersion,
                type = typeOfConfigurationName,
                dependencies = childDependencies // 의존 관계 추가
            )
        ) + dependency.children.flatMap { analyzeDependency(it, processed, configurationName) }
    }
```

---

## **📌 설명**
1. **`buildPlantUMLContent`**
   - Gradle `Project`에서 의존성을 가져와 **PlantUML 문자열을 생성**합니다.
   - `dependencies: List<DependencyInfo>`를 사용하여 **최상위 의존성부터 순회**합니다.
   - **재귀적으로 의존성 관계와 패키지 정보를 추가**합니다.
2. **`DependencyInfo`**
   - 의존 관계를 표시하기 위해서 `DependencyInfo`에 `dependencies` attribute 추가
3. **MockK를 이용한 테스트**
   - `mockk<Project>()`, `mockk<Configuration>()` 등으로 Gradle의 API 객체를 모킹하여 테스트 환경을 구성합니다.
   - `every { ... } returns ...`을 사용하여 Gradle API의 예상 동작을 설정합니다.
   - `assertEquals(expected, result)`를 사용해 **실제 생성된 PlantUML 문자열과 예상 문자열이 일치하는지 검증**합니다.

---
