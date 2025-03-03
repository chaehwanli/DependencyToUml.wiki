## dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/[DependencyToUMLPluginTest.kt](https://github.com/chaehwanli/DependencyToUml/blob/main/dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/DependencyToUMLPluginTest.kt)
```kotlin
package com.meteroid.dep2uml.plugin

import org.junit.jupiter.api.Assertions.*
import org.gradle.testfixtures.ProjectBuilder
import org.junit.jupiter.api.Test

class DependencyToUMLPluginTest {

    @Test
    fun `should the plugin is applied properly`() {
        // Given: 테스트용 Gradle 프로젝트 생성
        val project = ProjectBuilder.builder().build()

        // When: 플러그인 적용
        project.pluginManager.apply("com.meteroid.dep2uml")

        // Then: 특정 Task가 등록되었는지 확인
        val task = project.tasks.findByName("GenerateDependencyToUML")
        assertNotNull(task, "GenerateDependencyToUML 태스크가 존재해야 합니다.")
        assertTrue(task is GenerateDependencyToUMLTask, "태스크 타입이 올바르지 않습니다.")
    }
}
```

## dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/[GenerateDependencyToUMLTaskTest.kt](https://github.com/chaehwanli/DependencyToUml/blob/main/dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/GenerateDependencyToUMLTaskTest.kt)
```kotlin
package com.meteroid.dep2uml.plugin

import org.gradle.api.Project
import org.junit.jupiter.api.Assertions.*
import org.gradle.testfixtures.ProjectBuilder
import org.junit.jupiter.api.Test

class GenerateDependencyToUMLTaskTest {

    @Test
    fun `should be executed GenerateDependencyToUML task`() {
        // Given: 테스트용 Gradle 프로젝트 생성
        val project: Project = ProjectBuilder.builder().build()
        val task = project.tasks.create(
            "GenerateDependencyToUMLTask",
            GenerateDependencyToUMLTask::class.java
        )

        // When: Task 실행
        task.actions.forEach { it.execute(task) }

        // Then: 정상 실행 여부 확인
        assertNotNull(task, "GenerateDependencyToUMLTask 태스크가 생성되어야 합니다.")
    }
}
```

## Test Fail #1
- org.gradle.internal.instantiation.ClassGenerationException: Class GenerateDependencyToUMLTask is final.
  - 설명 : Gradle이 GenerateDependencyToUMLTask 클래스를 인스턴스화하려고 할 때 발생하는 문제입니다. 이 오류의 원인은 다음과 같습니다:
  - Test fail
```kotlin
    @Test
    fun `should the plugin is applied properly`() {
         ...
        val task = project.tasks.create(
            "GenerateDependencyToUMLTask",
            GenerateDependencyToUMLTask::class.java
        )
         ...
    }
```
  - 원인
    - final 클래스: GenerateDependencyToUMLTask 클래스가 final로 선언되어 있으면, Gradle은 이 클래스를 상속하여 인스턴스를 생성할 수 없습니다. Gradle은 태스크를 동적으로 생성하기 위해 클래스의 인스턴스를 생성하는데, final 클래스는 상속이 불가능하므로 문제가 발생합니다.
  - 해결 방법
    - GenerateDependencyToUMLTask 클래스를 final로 선언하지 않도록 수정해야 합니다. 기본적으로 Kotlin에서는 클래스가 final로 선언되지 않지만, 만약 open 키워드가 없으면 기본적으로 final로 간주됩니다. 따라서 클래스를 open으로 선언하여 상속이 가능하도록 만들어야 합니다.
### Before
```kotlin
class GenerateDependencyToUMLTask : DefaultTask()
```
### After
GenerateDependencyToUMLTask 클래스를 open으로 수정
```kotlin
open class GenerateDependencyToUMLTask : DefaultTask() {
```

## Test Fail #2