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


`ResolvedDependency`는 Gradle이 의존성을 해결한 후 제공하는 객체로, 프로젝트에서 의존성 관련 정보를 분석하는 데 유용합니다.  
이제 `ResolvedDependency`의 주요 **메서드(methods)**에 대해 자세히 설명하겠습니다.  

---

## **📌 ResolvedDependency 주요 메서드**
### 1️⃣ **의존성의 기본 정보 조회**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getModuleGroup()` | `String` | 의존성의 그룹 ID |
| `getModuleName()` | `String` | 의존성의 이름 |
| `getModuleVersion()` | `String` | 의존성의 버전 |

🔹 **예제 코드**
```kotlin
println("Group: ${resolvedDependency.moduleGroup}")
println("Name: ${resolvedDependency.moduleName}")
println("Version: ${resolvedDependency.moduleVersion}")
```
✅ **출력 예시**
```
Group: org.springframework
Name: spring-core
Version: 5.3.0
```
---

### 2️⃣ **의존성의 전이(Transitive) 관계 조회**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getChildren()` | `Set<ResolvedDependency>` | 현재 의존성이 포함하는 하위 의존성 목록 |

📌 **이 메서드는 특정 의존성이 직접적으로 의존하는 하위 의존성(Transitive Dependencies)을 반환합니다.**  
즉, `children`을 호출하면 해당 의존성에 의해 추가된 다른 라이브러리 목록을 확인할 수 있습니다.

🔹 **예제 코드**
```kotlin
resolvedDependency.children.forEach { child ->
    println("Transitive Dependency: ${child.moduleGroup}:${child.moduleName}:${child.moduleVersion}")
}
```
✅ **출력 예시**
```
Transitive Dependency: org.springframework:spring-context:5.3.0
Transitive Dependency: org.springframework:spring-aop:5.3.0
```
---

### 3️⃣ **의존성 계층 트리 탐색**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getParents()` | `Set<ResolvedDependency>` | 현재 의존성을 포함하는 상위 의존성 목록 |

📌 **이 메서드는 특정 의존성이 포함된 상위 의존성을 확인하는 데 사용됩니다.**  
즉, `parents`를 호출하면 해당 의존성이 어떤 라이브러리에 의해 추가되었는지 확인할 수 있습니다.

🔹 **예제 코드**
```kotlin
resolvedDependency.parents.forEach { parent ->
    println("Parent Dependency: ${parent.moduleGroup}:${parent.moduleName}:${parent.moduleVersion}")
}
```
✅ **출력 예시**
```
Parent Dependency: org.springframework:spring-boot-starter-web:2.5.2
```
➡ **의존성 트리를 탐색할 때 사용하면 유용합니다.**

---

### 4️⃣ **라이브러리의 모든 종속 의존성 조회**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getAllModuleArtifacts()` | `Set<ResolvedArtifact>` | 현재 의존성에서 가져온 모든 아티팩트(파일 목록) |
| `getModuleArtifacts()` | `Set<ResolvedArtifact>` | 특정 의존성의 아티팩트 목록 |

📌 **이 메서드는 특정 의존성이 가져온 JAR 파일이나 기타 아티팩트 파일을 가져오는 데 사용됩니다.**

🔹 **예제 코드**
```kotlin
resolvedDependency.moduleArtifacts.forEach { artifact ->
    println("Artifact File: ${artifact.file}")
}
```
✅ **출력 예시**
```
Artifact File: /path/to/.gradle/caches/modules-2/files-2.1/org.springframework/spring-core/5.3.0/abc123456789.jar
```
➡ **어떤 파일이 다운로드되었는지 확인할 때 유용합니다.**

---

### 5️⃣ **의존성에 대한 상세 정보 조회**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getConfiguration()` | `String` | 현재 의존성이 속한 Gradle 구성(configuration) |
| `getModule()` | `ModuleVersionIdentifier` | 현재 의존성의 식별자(그룹, 이름, 버전 포함) |

📌 **의존성이 어떤 Gradle 구성(`implementation`, `api` 등)에 속해 있는지 확인할 수 있습니다.**

🔹 **예제 코드**
```kotlin
println("Configuration: ${resolvedDependency.configuration}")
println("Module Identifier: ${resolvedDependency.module}")
```
✅ **출력 예시**
```
Configuration: implementation
Module Identifier: org.springframework:spring-core:5.3.0
```
➡ **특정 라이브러리가 `implementation`인지, `api`인지 등을 확인할 때 유용합니다.**

---

## **📌 실전 예제: 의존성 트리 출력**
📌 **Gradle 프로젝트에서 모든 의존성을 출력하는 예제**
```kotlin
fun printDependencyTree(dependency: ResolvedDependency, depth: Int = 0) {
    println("${"  ".repeat(depth)}└── ${dependency.moduleGroup}:${dependency.moduleName}:${dependency.moduleVersion}")
    dependency.children.forEach { child -> printDependencyTree(child, depth + 1) }
}
```
✅ **출력 예시**
```
└── org.springframework:spring-core:5.3.0
    └── org.springframework:spring-context:5.3.0
        ├── org.springframework:spring-aop:5.3.0
        ├── org.springframework:spring-beans:5.3.0
        └── org.springframework:spring-expression:5.3.0
```

---

## **🚀 정리**
✔ `ResolvedDependency`는 **Gradle이 해결한(Resolved) 의존성 정보를 제공하는 객체**  
✔ **메서드를 활용하여 의존성 트리를 탐색하고, 전이 의존성을 확인** 가능  
✔ **특정 라이브러리의 다운로드된 파일과 구성을 파악할 수 있음**  
✔ **순환 참조 탐색, 전이 의존성 검사, 라이브러리 파일 경로 확인 등에 활용 가능**  

**필요하면 추가적으로 더 설명해줄 수도 있어!** 🚀

