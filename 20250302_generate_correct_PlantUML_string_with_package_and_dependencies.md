Gradle 프로젝트의 **패키지 및 의존성 정보를 포함하는 PlantUML 문자열을 생성하는 기능**을 테스트하는 코드를 작성해보겠습니다.  

이 테스트에서는 **MockK**를 사용하여 `Project`, `Configuration`, `ResolvedDependency` 등을 모킹하여 검증합니다.

---

## **📌 테스트 코드 (Kotlin, JUnit 5, MockK 사용)**  
```kotlin
import io.mockk.every
import io.mockk.mockk
import org.gradle.api.Project
import org.gradle.api.artifacts.Configuration
import org.gradle.api.artifacts.ResolvedConfiguration
import org.gradle.api.artifacts.ResolvedDependency
import org.junit.jupiter.api.Test
import kotlin.test.assertEquals

class DependencyGraphGeneratorTest {

    @Test
    fun `should generate correct PlantUML string with package and dependencies`() {
        // Mock 프로젝트 및 설정
        val project = mockk<Project>()
        val configuration = mockk<Configuration>()
        val resolvedConfiguration = mockk<ResolvedConfiguration>()
        val dependencyA = mockk<ResolvedDependency>()
        val dependencyB = mockk<ResolvedDependency>()
        val dependencyC = mockk<ResolvedDependency>()

        // Mock 동작 설정
        every { project.configurations } returns mockk {
            every { iterator() } returns mutableSetOf(configuration).iterator()
        }
        every { configuration.isCanBeResolved } returns true
        every { configuration.resolvedConfiguration } returns resolvedConfiguration
        every { resolvedConfiguration.firstLevelModuleDependencies } returns setOf(dependencyA)

        // 의존성 A 설정
        every { dependencyA.moduleGroup } returns "com.example"
        every { dependencyA.moduleName } returns "libraryA"
        every { dependencyA.moduleVersion } returns "1.0.0"
        every { dependencyA.children } returns setOf(dependencyB, dependencyC)

        // 의존성 B 설정 (A의 하위 의존성)
        every { dependencyB.moduleGroup } returns "com.example.utils"
        every { dependencyB.moduleName } returns "libraryB"
        every { dependencyB.moduleVersion } returns "1.2.0"
        every { dependencyB.children } returns emptySet()

        // 의존성 C 설정 (A의 하위 의존성)
        every { dependencyC.moduleGroup } returns "org.example"
        every { dependencyC.moduleName } returns "libraryC"
        every { dependencyC.moduleVersion } returns "2.0.0"
        every { dependencyC.children } returns emptySet()

        // PlantUML 문자열 생성 함수 실행
        val result = generatePlantUMLWithPackages(project)

        // 예상되는 PlantUML 문자열
        val expected = """
            @startuml
            package "com.example" {
                class "libraryA:1.0.0"
            }
            package "com.example.utils" {
                class "libraryB:1.2.0"
            }
            package "org.example" {
                class "libraryC:2.0.0"
            }
            "com.example.libraryA:1.0.0" --> "com.example.utils.libraryB:1.2.0"
            "com.example.libraryA:1.0.0" --> "org.example.libraryC:2.0.0"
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
fun generatePlantUMLWithPackages(project: Project): String {
    val dependencies = mutableListOf<String>()
    val packageDefinitions = mutableSetOf<String>()

    project.configurations
        .filter { it.isCanBeResolved }
        .flatMap { it.resolvedConfiguration.firstLevelModuleDependencies }
        .forEach { dependency -> traverseDependenciesWithPackage(dependency, dependencies, packageDefinitions) }

    return buildString {
        appendLine("@startuml")
        packageDefinitions.forEach { appendLine(it) }
        dependencies.forEach { appendLine(it) }
        appendLine("@enduml")
    }
}

private fun traverseDependenciesWithPackage(
    dependency: ResolvedDependency,
    dependencies: MutableList<String>,
    packageDefinitions: MutableSet<String>
) {
    val packageName = dependency.moduleGroup
    val className = "\"${dependency.moduleName}:${dependency.moduleVersion}\""

    // 패키지 정의 추가
    packageDefinitions.add("""package "$packageName" { class $className }""")

    // 의존성 관계 추가
    dependency.children.forEach { child ->
        val childPackage = child.moduleGroup
        val childClassName = "\"${child.moduleName}:${child.moduleVersion}\""
        dependencies.add("$className --> \"$childPackage.$childClassName\"")
        traverseDependenciesWithPackage(child, dependencies, packageDefinitions)
    }
}
```

---

## **📌 설명**
1. **`generatePlantUMLWithPackages`**
   - Gradle `Project`에서 의존성을 가져와 **PlantUML 문자열을 생성**합니다.
   - `resolvedConfiguration.firstLevelModuleDependencies`를 사용하여 **최상위 의존성부터 순회**합니다.
   - `traverseDependenciesWithPackage`를 호출하여 **재귀적으로 의존성 관계와 패키지 정보를 추가**합니다.

2. **MockK를 이용한 테스트**
   - `mockk<Project>()`, `mockk<Configuration>()` 등으로 Gradle의 API 객체를 모킹하여 테스트 환경을 구성합니다.
   - `every { ... } returns ...`을 사용하여 Gradle API의 예상 동작을 설정합니다.
   - `assertEquals(expected, result)`를 사용해 **실제 생성된 PlantUML 문자열과 예상 문자열이 일치하는지 검증**합니다.

---
