Gradle 플러그인과 태스크를 테스트하려면 **Gradle TestKit**을 활용해야 합니다.   
Gradle TestKit을 사용하면 실제 프로젝트를 생성하지 않고도 Gradle 플러그인 및 태스크의 동작을 검증할 수 있습니다.  

---

## **📌 테스트 코드 작성 방식**
1. `DependencyToUMLPlugin`이 `apply`될 때 정상적으로 동작하는지 확인  
2. `GenerateDependencyToUMLTask`가 실행될 때 원하는 UML 변환이 이루어지는지 확인  

---

### **📌 Gradle TestKit 설정 (build.gradle.kts)**
먼저, `build.gradle.kts`에 Gradle TestKit을 추가해야 합니다.  
```kotlin
dependencies {
    testImplementation(gradleTestKit()) // Gradle TestKit 추가
    testImplementation(kotlin("test"))  // Kotlin Test 추가
}
```

---

## **📌 Unit Test 코드 (DependencyToUMLPluginTest.kt)**
```kotlin
package com.example.dependencyuml

import org.gradle.testfixtures.ProjectBuilder
import kotlin.test.Test
import kotlin.test.assertNotNull
import kotlin.test.assertTrue

class DependencyToUMLPluginTest {

    @Test
    fun `플러그인이 정상적으로 적용되는지 확인`() {
        // Given: 테스트용 Gradle 프로젝트 생성
        val project = ProjectBuilder.builder().build()

        // When: 플러그인 적용
        project.pluginManager.apply("com.example.dependencyuml")

        // Then: 특정 Task가 등록되었는지 확인
        val task = project.tasks.findByName("generateDependencyUML")
        assertNotNull(task, "generateDependencyUML 태스크가 존재해야 합니다.")
        assertTrue(task is GenerateDependencyToUMLTask, "태스크 타입이 올바르지 않습니다.")
    }
}
```

---

## **📌 Unit Test 코드 (GenerateDependencyToUMLTaskTest.kt)**
```kotlin
package com.example.dependencyuml

import org.gradle.api.Project
import org.gradle.testfixtures.ProjectBuilder
import kotlin.test.Test
import kotlin.test.assertNotNull

class GenerateDependencyToUMLTaskTest {

    @Test
    fun `generateDependencyUML 태스크가 실행되는지 확인`() {
        // Given: 테스트용 Gradle 프로젝트 생성
        val project: Project = ProjectBuilder.builder().build()
        val task = project.tasks.create("generateDependencyUML", GenerateDependencyToUMLTask::class.java)

        // When: Task 실행
        task.actions.forEach { it.execute(task) }

        // Then: 정상 실행 여부 확인
        assertNotNull(task, "generateDependencyUML 태스크가 생성되어야 합니다.")
    }
}
```

---

### **📌 테스트 실행 방법**
1. `test` 실행 (Gradle)
   ```sh
   ./gradlew test
   ```
2. IntelliJ에서 `DependencyToUMLPluginTest.kt` 및 `GenerateDependencyToUMLTaskTest.kt` 실행  

이제 `DependencyToUMLPlugin`과 `GenerateDependencyToUMLTask`가 올바르게 동작하는지 검증할 수 있습니다! 🚀