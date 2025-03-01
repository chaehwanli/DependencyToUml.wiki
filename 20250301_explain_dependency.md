
## **Gradle의 Dependency 개념과 메서드 설명**  

### **1. Dependency란?**  
**Dependency(의존성)** 는 Gradle 프로젝트에서 필요한 라이브러리, 프레임워크, 모듈 등을 의미합니다.  
프로젝트가 정상적으로 빌드되려면 필요한 외부 또는 내부 라이브러리를 가져와야 하며, 이를 **Gradle이 자동으로 관리** 합니다.  

💡 **Gradle의 Dependency 특징**  
- **빌드 스크립트에서 선언** 하면 자동 다운로드 및 관리  
- **의존성 트리(Dependency Graph) 분석 가능**  
- **전이(transitive) 의존성 지원** (하위 의존성도 자동 추가)  
- **다양한 저장소(Repository)에서 가져오기 가능** (Maven, JCenter, Local 등)  

---

### **2. Dependency 주요 메서드**  
Gradle에서 `Dependency` 관련 클래스를 활용하면 프로젝트의 의존성을 쉽게 조회하고, 조작할 수 있습니다.  

### **2.1 Dependency 관련 주요 클래스**
Gradle에서 의존성을 다룰 때 사용되는 주요 클래스는 다음과 같습니다:

| **클래스**                   | **설명** |
|-----------------------------|---------|
| **`Dependency`**            | Gradle에서 모든 의존성을 표현하는 인터페이스 |
| **`ResolvedDependency`**    | 전이(transitive) 의존성을 포함한 실제 의존성 정보 제공 |
| **`Configuration`**         | 의존성의 그룹을 정의하고, 빌드 과정에서 적용되는 설정을 관리 |
| **`DependencyHandler`**     | 새로운 의존성을 추가하는 역할 |
| **`ResolvedConfiguration`** | 특정 Configuration의 최종적으로 해결된(Resolved) 의존성 정보 제공 |

---

### **2.2 주요 메서드 및 설명**  

| **메서드** | **설명** | **예제** |
|------------|---------|---------|
| `project.getDependencies()` | 프로젝트의 `DependencyHandler`를 가져옴 | `val dependencies = project.dependencies` |
| `dependencies.add(configurationName, notation)` | 특정 Configuration에 의존성을 추가 | `dependencies.add("implementation", "org.jetbrains.kotlin:kotlin-stdlib:1.8.0")` |
| `configuration.getDependencies()` | 특정 Configuration의 직접 추가된 의존성 목록 가져오기 | `val dependencies = configuration.dependencies` |
| `configuration.isCanBeResolved` | 해당 Configuration이 의존성 해석이 가능한지 여부 반환 | `if (configuration.isCanBeResolved) { ... }` |
| `configuration.getResolvedConfiguration()` | 현재 Configuration에 대해 해결된(Resolved) 의존성 정보를 가져옴 | `val resolvedConfig = configuration.resolvedConfiguration` |
| `resolvedConfiguration.getFirstLevelModuleDependencies()` | 최상위(직접 선언된) 의존성 목록 반환 | `val firstLevelDeps = resolvedConfig.firstLevelModuleDependencies` |
| `resolvedDependency.getModuleGroup()` | 의존성의 그룹(group ID) 반환 | `resolvedDependency.moduleGroup` |
| `resolvedDependency.getModuleName()` | 의존성의 이름(artifact ID) 반환 | `resolvedDependency.moduleName` |
| `resolvedDependency.getModuleVersion()` | 의존성의 버전 반환 | `resolvedDependency.moduleVersion` |
| `resolvedDependency.getChildren()` | 하위(transitive) 의존성 목록 반환 | `resolvedDependency.children` |

---

### **3. 예제 코드**
#### **3.1 프로젝트의 의존성 목록 조회 (MockK 사용)**
다음은 `Project` 객체를 MockK로 모킹하여 `ResolvedDependency`를 조회하는 코드입니다.

```kotlin
import io.mockk.every
import io.mockk.mockk
import org.gradle.api.Project
import org.gradle.api.artifacts.Configuration
import org.gradle.api.artifacts.ConfigurationContainer
import org.gradle.api.artifacts.ResolvedConfiguration
import org.gradle.api.artifacts.ResolvedDependency

fun main() {
    val project = mockk<Project>()
    val configurations = mockk<ConfigurationContainer>()
    val configuration = mockk<Configuration>()
    val resolvedConfiguration = mockk<ResolvedConfiguration>()
    val resolvedDependency = mockk<ResolvedDependency>()

    // Mock 설정
    every { project.configurations } returns configurations
    every { configurations.iterator() } returns mutableSetOf(configuration).iterator()
    every { configuration.isCanBeResolved } returns true
    every { configuration.resolvedConfiguration } returns resolvedConfiguration
    every { resolvedConfiguration.firstLevelModuleDependencies } returns setOf(resolvedDependency)
    every { resolvedDependency.moduleGroup } returns "org.springframework"
    every { resolvedDependency.moduleName } returns "spring-core"
    every { resolvedDependency.moduleVersion } returns "5.3.0"
    every { resolvedDependency.children } returns setOf()

    // 의존성 정보 출력
    val dependencies = resolvedConfiguration.firstLevelModuleDependencies
    dependencies.forEach {
        println("Dependency: ${it.moduleGroup}:${it.moduleName}:${it.moduleVersion}")
    }
}
```

💡 **MockK를 활용하여 Gradle 의존성을 테스트할 때 유용**  
- `ResolvedDependency` 객체를 모킹하여 전이 의존성 탐색 가능  
- `Configuration` 객체를 활용해 의존성 그래프 탐색  

---

### **4. 실전 활용 - 의존성 그래프 출력**
다음은 Gradle의 `DependencyGraphPlugin`을 사용하여 **현재 프로젝트의 의존성 트리** 를 출력하는 코드입니다.

#### **4.1 Kotlin 기반 플러그인**
```kotlin
import org.gradle.api.Plugin
import org.gradle.api.Project

class DependencyGraphPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        project.tasks.register("generateDependencyGraph") {
            it.doLast {
                project.configurations.forEach { config ->
                    if (config.isCanBeResolved) {
                        val resolvedConfig = config.resolvedConfiguration
                        println("Configuration: ${config.name}")
                        resolvedConfig.firstLevelModuleDependencies.forEach { dep ->
                            printDependencyTree(dep, "")
                        }
                    }
                }
            }
        }
    }

    private fun printDependencyTree(dependency: ResolvedDependency, indent: String) {
        println("$indent- ${dependency.moduleGroup}:${dependency.moduleName}:${dependency.moduleVersion}")
        dependency.children.forEach { printDependencyTree(it, "$indent  ") }
    }
}
```

✅ **Gradle Task 실행:**  
```sh
./gradlew generateDependencyGraph
```

🛠 **출력 예시:**  
```
Configuration: implementation
- org.springframework:spring-core:5.3.0
  - org.springframework:spring-context:5.3.0
    - org.springframework:spring-beans:5.3.0
```

---

### **5. 결론**
1️⃣ **Gradle Dependency는 프로젝트에서 필요한 라이브러리를 자동으로 관리**  
2️⃣ **`Configuration`과 `ResolvedDependency`를 활용해 의존성 트리를 탐색 가능**  
3️⃣ **MockK를 사용하여 Gradle API를 모킹하여 테스트 가능**  
4️⃣ **의존성 그래프를 출력하는 플러그인을 개발하면 유용**  