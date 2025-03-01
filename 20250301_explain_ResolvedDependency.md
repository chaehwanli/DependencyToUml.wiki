### **🔍 ResolvedDependency란?**

`ResolvedDependency`는 Gradle의 종속성 해결 과정에서 특정 모듈(라이브러리)이 어떻게 해석되었는지를 나타내는 인터페이스입니다.  
Gradle에서 빌드 시점에 의존성을 확인하고, 트랜스포트 계층을 통해 종속성을 다운로드한 후, 이를 프로젝트에서 사용할 수 있도록 해석(resolution)하는 과정에서 생성됩니다.  

즉, **Gradle이 특정 의존성을 해결한 결과를 나타내는 객체**입니다.

---

## **📌 주요 기능 및 속성**

### 1️⃣ **모듈 정보**
`ResolvedDependency` 객체는 특정 의존성 모듈의 **그룹, 이름, 버전**을 포함합니다.

```kotlin
val dependency: ResolvedDependency = // ...
println("Group: ${dependency.moduleGroup}")
println("Name: ${dependency.moduleName}")
println("Version: ${dependency.moduleVersion}")
```
✅ **예시 출력**
```
Group: org.springframework
Name: spring-core
Version: 5.3.0
```
---

### 2️⃣ **전이(Transitive) 의존성**
모든 `ResolvedDependency` 객체는 해당 의존성에 의해 **자동으로 포함된 하위 의존성(전이 의존성)**을 가지고 있습니다.

```kotlin
val dependencies: Set<ResolvedDependency> = dependency.children
dependencies.forEach { child ->
    println("${child.moduleGroup}:${child.moduleName}:${child.moduleVersion}")
}
```
✅ **예시 출력**
```
org.springframework:spring-context:5.3.0
org.springframework:spring-aop:5.3.0
```
**🔹 `dependency.children`을 호출하면 해당 의존성이 직접적으로 참조하는 다른 의존성 목록을 확인할 수 있습니다.**  
이렇게 Gradle은 **트리 구조로 의존성을 표현**합니다.

---

### 3️⃣ **의존성 계층 구조 확인**
의존성은 트리 구조(Tree Structure)로 표현되며, `ResolvedDependency`를 통해 **트리 구조를 순회(traversal)**할 수 있습니다.

```kotlin
fun printDependencyTree(dependency: ResolvedDependency, depth: Int = 0) {
    println("${"  ".repeat(depth)}└── ${dependency.moduleGroup}:${dependency.moduleName}:${dependency.moduleVersion}")
    dependency.children.forEach { child -> printDependencyTree(child, depth + 1) }
}
```
✅ **예시 실행 결과**
```
└── org.springframework:spring-core:5.3.0
    └── org.springframework:spring-context:5.3.0
        ├── org.springframework:spring-aop:5.3.0
        ├── org.springframework:spring-beans:5.3.0
        └── org.springframework:spring-expression:5.3.0
```
📌 **즉, `ResolvedDependency.children`을 이용하면 프로젝트의 전체적인 의존성 계층 구조를 탐색할 수 있습니다.**

---

### 4️⃣ **순환 참조(Circular Dependency)**
때때로 의존성 트리에서 **A → B → C → A**와 같은 순환 참조가 발생할 수 있습니다.  
Gradle은 일반적으로 이런 문제를 감지하고 오류를 발생시키지만, 직접 탐색해야 할 경우 아래처럼 구현할 수 있습니다.

```kotlin
fun detectCircularDependency(dependency: ResolvedDependency, visited: MutableSet<String>): Boolean {
    val key = "${dependency.moduleGroup}:${dependency.moduleName}:${dependency.moduleVersion}"
    
    if (key in visited) return true  // 순환 참조 발견

    visited.add(key)
    return dependency.children.any { detectCircularDependency(it, visited) }
}
```
✅ **이 함수는 특정 의존성이 이미 방문한 목록에 있는 경우 순환 참조를 감지합니다.**

---

### **📌 ResolvedDependency 활용 예제**
아래는 **Gradle 프로젝트에서 `ResolvedDependency`를 활용하여 모든 의존성을 출력하는 예제**입니다.

```kotlin
import org.gradle.api.Project
import org.gradle.api.artifacts.Configuration
import org.gradle.api.artifacts.ResolvedDependency

fun printAllDependencies(project: Project) {
    val configurations: Set<Configuration> = project.configurations

    configurations.filter { it.isCanBeResolved }.forEach { config ->
        val resolvedConfiguration = config.resolvedConfiguration
        resolvedConfiguration.firstLevelModuleDependencies.forEach { dependency ->
            printDependencyTree(dependency)
        }
    }
}
```
✅ **이 함수는 Gradle 프로젝트 내의 모든 의존성을 `ResolvedDependency`를 사용해 탐색하고 출력합니다.**  

---

## **🚀 결론**
✔ `ResolvedDependency`는 **Gradle이 해결한(Resolved) 의존성 정보를 표현하는 객체**입니다.  
✔ 프로젝트에서 **의존성 트리 탐색, 전이 의존성 확인, 순환 참조 감지** 등을 수행할 때 사용됩니다.  
✔ 이를 활용하면 **Gradle 빌드 시스템에서 보다 정교한 의존성 분석 기능을 개발**할 수 있습니다.  




