# Gradle 플러그인 개발 단계

## 1. Gradle 태스크 구현
  - 목표: 플러그인을 통해 사용자가 의존성 다이어그램을 생성할 수 있도록 Gradle 태스크를 구현합니다.
  - 접근 방법:
    - 태스크 클래스 생성: GenerateDependencyDiagramTask라는 클래스를 생성하여 DefaultTask를 상속받습니다.
    - 태스크 실행 로직 구현: @TaskAction 어노테이션을 사용하여 태스크가 실행될 때 수행할 작업을 정의합니다. 이 작업은 GradleDependencyAnalyzer를 사용하여 의존성을 분석하고, PlantUMLGenerator를 사용하여 다이어그램을 생성합니다.
    - 태스크 등록: 플러그인 클래스에서 project.tasks.register("generateDependencyDiagram", GenerateDependencyDiagramTask::class)를 사용하여 태스크를 등록합니다.

``` kotlin
class GenerateDependencyDiagramTask : DefaultTask() {
    @TaskAction
    fun generateDiagram() {
        // 의존성 분석 및 다이어그램 생성 로직
        val project = project
        val analyzer = DefaultGradleDependencyAnalyzer()
        val generator = DefaultPlantUMLGenerator()

        // 의존성 분석
        val dependencies = analyzer.analyzeProject(project)

        // 다이어그램 생성
        generator.generateDiagram(dependencies, "${project.buildDir}/dependency-diagram.puml")
    }
}
```

## 2. 플러그인 설정 옵션 추가
  - 목표: 사용자가 플러그인을 통해 다이어그램 생성 시 다양한 설정을 할 수 있도록 옵션을 추가합니다.
  - 접근 방법:
    - Extension 클래스 생성: 플러그인 설정을 위한 DependencyDiagramExtension 클래스를 생성합니다. 이 클래스에서 출력 파일 경로, 다이어그램 스타일, 의존성 필터링 옵션 등을 정의합니다.
    - 프로퍼티 정의: 각 설정 옵션에 대한 프로퍼티를 정의하고, 기본값을 설정합니다.

```kotlin
open class DependencyDiagramExtension {
    var outputPath: String = "build/dependency-diagram.puml"
    var diagramStyle: String = "default" // 예: "default", "detailed"
    var filterDependencies: List<String> = emptyList() // 필터링할 의존성 리스트
}
```

## 3. 출력 파일 경로
  - 목표: 사용자가 다이어그램을 생성할 때 출력 파일 경로를 설정할 수 있도록 합니다.
  - 접근 방법:
    - Extension에서 경로 설정: DependencyDiagramExtension 클래스의 outputPath 프로퍼티를 사용하여 출력 파일 경로를 설정합니다.
    - 태스크에서 경로 사용: GenerateDependencyDiagramTask에서 outputPath를 읽어 다이어그램을 생성할 때 사용합니다.

```kotlin
val outputPath = project.extensions.getByType(DependencyDiagramExtension::class.java).outputPath
generator.generateDiagram(dependencies, outputPath)
```

## 4. 다이어그램 스타일 설정
  - 목표: 사용자가 다이어그램의 스타일을 설정할 수 있도록 합니다.
  - 접근 방법:
    - Extension에서 스타일 설정: DependencyDiagramExtension 클래스의 diagramStyle 프로퍼티를 사용하여 다이어그램 스타일을 설정합니다.
    - 스타일 적용 로직: DefaultPlantUMLGenerator에서 스타일에 따라 다이어그램을 생성하는 로직을 추가합니다. 예를 들어, 스타일에 따라 클래스의 색상이나 모양을 변경할 수 있습니다.

```kotlin
private fun buildPlantUMLContent(dependencies: List<DependencyInfo>, style: String): String {
    val sb = StringBuilder()
    sb.append("@startuml\n")
    if (style == "detailed") {
        sb.append("skinparam classAttributeIconSize 0\n") // 예시 스타일 설정
    }
    // 나머지 다이어그램 생성 로직
    sb.append("@enduml")
    return sb.toString()
}
```

## 5. 의존성 필터링 옵션
  - 목표: 사용자가 특정 의존성을 필터링하여 다이어그램에 포함할 수 있도록 합니다.
  - 접근 방법:
    - Extension에서 필터링 설정: DependencyDiagramExtension 클래스의 filterDependencies 프로퍼티를 사용하여 필터링할 의존성 리스트를 설정합니다.
    - 필터링 로직 추가: GenerateDependencyDiagramTask에서 의존성을 분석할 때, 필터링 옵션에 따라 포함할 의존성을 결정합니다.

```kotlin
val filterDependencies = project.extensions.getByType(DependencyDiagramExtension::class.java).filterDependencies
val filteredDependencies = dependencies.filter { dep -> 
    filterDependencies.isEmpty() || dep.name in filterDependencies
}
generator.generateDiagram(filteredDependencies, outputPath)
```

## 요약
이러한 접근 방법을 통해 Gradle 플러그인을 개발할 수 있으며, 사용자가 다이어그램 생성 시 다양한 설정을 할 수 있도록 옵션을 추가할 수 있습니다. 각 단계에서 발생할 수 있는 문제를 사전에 예방하고, 최종 결과물의 품질을 높일 수 있습니다.