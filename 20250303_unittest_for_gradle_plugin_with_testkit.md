dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/[DependencyToUMLPluginTest.kt](https://github.com/chaehwanli/DependencyToUml/blob/main/dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/DependencyToUMLPluginTest.kt)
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

dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/[GenerateDependencyToUMLTaskTest.kt](https://github.com/chaehwanli/DependencyToUml/blob/main/dependency_to_uml/src/test/kotlin/com/meteroid/dep2uml/plugin/GenerateDependencyToUMLTaskTest.kt)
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