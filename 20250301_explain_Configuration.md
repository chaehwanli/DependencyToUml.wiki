
## **📌 Gradle의 `Configuration`이란?**  
`Configuration`은 Gradle에서 **의존성을 선언하고 관리하는 방법** 을 정의하는 핵심 개념입니다.  
즉, 특정한 목적을 가진 **의존성 그룹** 을 나타냅니다.  

### **1️⃣ Configuration의 역할**  
- 의존성을 다운로드하고 관리하는 역할  
- Gradle 플러그인과 빌드 스크립트에서 특정 의존성 스코프를 정의  
- 특정 Configuration에 포함된 의존성만 특정 Task에서 사용하도록 제한  

---

## **📌 주요 Configuration 종류**
| Configuration | 설명 |
|--------------|------|
| `implementation` | 컴파일할 때 사용되지만, 소비하는 프로젝트에서는 보이지 않음 |
| `api` | 컴파일 시 사용되며, 의존하는 프로젝트에도 노출됨 |
| `compileOnly` | 컴파일할 때만 사용하고, 런타임 시에는 포함되지 않음 |
| `runtimeOnly` | 런타임 시에만 사용하고, 컴파일 시에는 포함되지 않음 |
| `testImplementation` | 테스트 코드를 컴파일할 때 필요한 의존성 |
| `testRuntimeOnly` | 테스트 실행 시 필요한 의존성 |
| `annotationProcessor` | 어노테이션 프로세싱을 위한 의존성 |

---

## **📌 Configuration의 주요 메서드**
### **1️⃣ 의존성 관리 관련 메서드**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getDependencies()` | `DependencySet` | 해당 Configuration에 등록된 의존성 목록 |
| `getAllDependencies()` | `DependencySet` | 현재 Configuration뿐만 아니라 포함된 모든 의존성 |
| `add(String, Object)` | `boolean` | 특정 의존성을 Configuration에 추가 |
| `remove(Dependency)` | `boolean` | 특정 의존성을 Configuration에서 제거 |

**🔹 예제 코드 (의존성 목록 출력)**
```kotlin
project.configurations.getByName("implementation").dependencies.forEach { dep ->
    println("Dependency: ${dep.group}:${dep.name}:${dep.version}")
}
```
✅ **출력 예시**
```
Dependency: org.springframework:spring-core:5.3.0
Dependency: com.fasterxml.jackson.core:jackson-databind:2.12.3
```

---

### **2️⃣ Configuration의 속성 관련 메서드**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getName()` | `String` | Configuration의 이름 반환 |
| `getDescription()` | `String?` | 해당 Configuration의 설명 반환 |
| `getCanBeResolved()` | `boolean` | 현재 Configuration이 의존성을 해결할 수 있는지 여부 |
| `getCanBeConsumed()` | `boolean` | 현재 Configuration이 다른 프로젝트에서 사용할 수 있는지 여부 |

**🔹 예제 코드 (Configuration의 속성 확인)**
```kotlin
val config = project.configurations.getByName("implementation")
println("Name: ${config.name}")
println("Description: ${config.description ?: "No description"}")
println("Can be resolved: ${config.isCanBeResolved}")
println("Can be consumed: ${config.isCanBeConsumed}")
```
✅ **출력 예시**
```
Name: implementation
Description: No description
Can be resolved: false
Can be consumed: true
```
➡ `implementation`은 보통 `canBeResolved = false`, `canBeConsumed = true` 설정을 가짐.

---

### **3️⃣ 의존성 해결 관련 메서드**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getResolvedConfiguration()` | `ResolvedConfiguration` | 해당 Configuration의 해결된(Resolved) 의존성 반환 |
| `getIncoming()` | `ResolvableDependencies` | 현재 Configuration을 통해 들어오는 의존성 목록 |
| `getOutgoing()` | `ConfigurationPublications` | 현재 Configuration을 통해 나가는 아티팩트 목록 |

**🔹 예제 코드 (해결된 의존성 가져오기)**
```kotlin
val resolvedConfig = project.configurations.getByName("runtimeClasspath").resolvedConfiguration
resolvedConfig.resolvedArtifacts.forEach { artifact ->
    println("Resolved Artifact: ${artifact.file}")
}
```
✅ **출력 예시**
```
Resolved Artifact: /path/to/.gradle/caches/modules-2/files-2.1/org.springframework/spring-core/5.3.0/abc123456789.jar
```
➡ `resolvedConfiguration`을 사용하면 **실제 다운로드된 파일의 경로** 를 확인할 수 있음.

---

### **4️⃣ Configuration의 부모/자식 관계**
| 메서드 | 반환 타입 | 설명 |
|--------|----------|------|
| `getExtendsFrom()` | `Set<Configuration>` | 현재 Configuration이 상속하는 부모 Configuration 목록 |
| `setExtendsFrom(Set<Configuration>)` | `void` | 특정 Configuration을 부모로 설정 |

**🔹 예제 코드 (상속 관계 확인)**
```kotlin
val config = project.configurations.getByName("testImplementation")
config.extendsFrom.forEach { parentConfig ->
    println("Parent Configuration: ${parentConfig.name}")
}
```
✅ **출력 예시**
```
Parent Configuration: implementation
```
➡ `testImplementation`은 `implementation`을 상속하므로, `implementation`의 의존성도 함께 사용됨.

---

## **📌 실전 예제: 프로젝트의 모든 Configuration 출력**
📌 **현재 Gradle 프로젝트에서 사용되는 모든 Configuration을 출력하는 코드**
```kotlin
project.configurations.forEach { config ->
    println("Configuration: ${config.name}")
    println("  - Can be resolved: ${config.isCanBeResolved}")
    println("  - Can be consumed: ${config.isCanBeConsumed}")
    println("  - Dependencies:")
    config.dependencies.forEach { dep ->
        println("    * ${dep.group}:${dep.name}:${dep.version}")
    }
}
```
✅ **출력 예시**
```
Configuration: implementation
  - Can be resolved: false
  - Can be consumed: true
  - Dependencies:
    * org.springframework:spring-core:5.3.0
    * com.fasterxml.jackson.core:jackson-databind:2.12.3

Configuration: runtimeClasspath
  - Can be resolved: true
  - Can be consumed: false
  - Dependencies:
    * org.springframework:spring-core:5.3.0
    * com.fasterxml.jackson.core:jackson-databind:2.12.3
```
➡ **어떤 Configuration이 의존성을 해결할 수 있고(`canBeResolved`), 사용할 수 있는지(`canBeConsumed`) 쉽게 확인 가능**

---

## **🚀 정리**
✔ `Configuration`은 **의존성을 선언하고 관리하는 역할**  
✔ `implementation`, `api`, `runtimeOnly` 등의 다양한 타입 존재  
✔ `getDependencies()`, `getResolvedConfiguration()` 등의 메서드를 활용해 의존성 분석 가능  
✔ `canBeResolved`, `canBeConsumed` 속성을 확인하여 사용 목적 파악 가능  
