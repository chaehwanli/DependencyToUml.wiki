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