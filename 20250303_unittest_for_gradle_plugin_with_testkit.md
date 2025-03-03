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

---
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
  - 요약
    - final 클래스는 상속할 수 없으므로, Gradle이 인스턴스를 생성할 수 없습니다.
    - 클래스를 open으로 선언하여 상속이 가능하도록 수정하면 이 오류를 해결할 수 있습니다.

---
## Test Fail #2
- java.io.FileNotFoundException 오류
```
Caused by: java.io.FileNotFoundException: C:\GitHubRepo\dep2uml\DependencyToUml\dependency_to_uml\build\tmp\test\work\gradle8356277557070608612projectDir\build\dependency-diagram.puml (지정된 경로를 찾을 수 없습니다)
	at java.base/java.io.FileOutputStream.open0(Native Method)
	at java.base/java.io.FileOutputStream.open(FileOutputStream.java:289)
	at java.base/java.io.FileOutputStream.<init>(FileOutputStream.java:230)
	at java.base/java.io.FileOutputStream.<init>(FileOutputStream.java:179)
	at kotlin.io.FilesKt__FileReadWriteKt.writeText(FileReadWrite.kt:141)
	at kotlin.io.FilesKt__FileReadWriteKt.writeText$default(FileReadWrite.kt:140)
	at com.meteroid.dep2uml.generator.DefaultPlantUMLGenerator.generateDiagram(DefaultPlantUMLGenerator.kt:27)
	at com.meteroid.dep2uml.plugin.GenerateDependencyToUMLTask.generateDiagram(GenerateDependencyToUMLTask.kt:35)
	at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at org.gradle.internal.reflect.JavaMethod.invoke(JavaMethod.java:125
```
    - java.io.FileNotFoundException 오류는 지정된 경로에 파일을 생성하려고 할 때 해당 경로가 존재하지 않거나, 접근할 수 없을 때 발생합니다. 
    - 이 경우, C:\GitHubRepo\dep2uml\DependencyToUml\dependency_to_uml\build\tmp\test\work\gradle8356277557070608612projectDir\build\dependency-diagram.puml 경로에서 문제가 발생하고 있습니다.

  - 원인
    - 상위 디렉토리 미존재: build 디렉토리 내에 dependency-diagram.puml 파일을 생성하려고 하지만, 그 상위 디렉토리인 build가 존재하지 않거나, 그 경로가 잘못되었을 수 있습니다.
    - 파일 경로 문제: 경로가 잘못 설정되어 있거나, Gradle이 작업 디렉토리를 잘못 인식하고 있을 수 있습니다.
    - 권한 문제: 해당 경로에 파일을 생성할 수 있는 권한이 없을 수 있습니다.
  - 해결 방법
    - 디렉토리 생성 확인: generateDiagram 메서드에서 파일을 생성하기 전에 필요한 디렉토리가 존재하는지 확인하고, 없으면 생성합니다.
```kotlin
import java.io.File

@TaskAction
fun generateDiagram() {
    val project: Project = project
    val dependencies = analyzer.analyzeProject(project)

    // 출력 파일 경로
    val outputFile = File("${project.buildDir}/dependency-diagram.puml")

    // 필요한 디렉토리 생성
    outputFile.parentFile.mkdirs() // 부모 디렉토리 생성

    // 다이어그램 생성
    generator.generateDiagram(dependencies, outputFile.absolutePath)
}
```
    - 경로 확인: buildDir이 올바르게 설정되어 있는지 확인합니다. Gradle의 기본 buildDir은 프로젝트 루트의 build 디렉토리입니다. 필요에 따라 buildDir을 명시적으로 설정할 수 있습니다.
```
project.buildDir = File("${project.rootDir}/build")
```
    - 권한 확인: 해당 경로에 파일을 생성할 수 있는 권한이 있는지 확인합니다. Windows에서는 파일 시스템 권한이 문제를 일으킬 수 있습니다.

  - 요약
    - 필요한 디렉토리를 생성하는 코드를 추가하여 FileNotFoundException을 방지합니다.
    - Gradle 캐시를 정리하고, 경로 및 권한을 확인하여 문제를 해결합니다.

---
