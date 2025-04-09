
## **Gradle `Configuration`의 최신 유형 (Gradle 8.x 기준)** 🚀  
Gradle의 `Configuration`은 **의존성을 선언하고 관리하는 방법**을 정의하는 핵심 개념입니다.  
Gradle **8.x (최신 버전)** 기준으로 사용 가능한 주요 `Configuration` 유형을 정리했습니다.  

---

## **📌 1. 기본적인 Configuration 유형**  
Gradle의 `Configuration` 유형은 크게 다음과 같이 분류됩니다.  

| **Configuration 유형** | **설명** |
|----------------------|----------|
| **Compilation Configurations (컴파일 관련)** | 프로젝트의 소스 코드와 함께 컴파일될 의존성 |
| **Runtime Configurations (실행 시점 관련)** | 애플리케이션 실행 시 필요한 의존성 |
| **Testing Configurations (테스트 관련)** | 테스트 코드를 컴파일 및 실행할 때 필요한 의존성 |
| **Annotation Processor Configurations** | 어노테이션 기반 코드 생성 도구 사용 시 필요한 의존성 |

---

## **📌 2. Compilation 관련 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `implementation` | 일반적인 컴파일 의존성 (외부 노출 X) | ❌ | ✅ |
| `api` | 모듈이 다른 모듈에 공개해야 하는 API 의존성 | ❌ | ✅ |
| `compileOnly` | 컴파일 시 필요하지만, 런타임에는 포함되지 않는 의존성 (예: Lombok, Servlet API) | ❌ | ✅ |
| `compileOnlyApi` | `api`와 `compileOnly`의 조합 (컴파일 시 노출되지만, 런타임에는 필요 없음) | ❌ | ✅ |

🔹 **`implementation` vs `api` 차이점**
- `implementation` → 내부적으로만 사용됨 (다른 모듈에서 접근 불가)
- `api` → 의존하는 다른 모듈에서도 접근 가능  

🔹 **예제 (`build.gradle.kts`)**
```kotlin
dependencies {
    implementation("org.springframework:spring-core:5.3.0")
    api("com.google.guava:guava:31.0.1-jre")
    compileOnly("org.projectlombok:lombok:1.18.22")
}
```

---

## **📌 3. Runtime 관련 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `runtimeOnly` | 런타임에만 필요한 의존성 (컴파일 시에는 포함되지 않음) | ❌ | ✅ |
| `runtimeClasspath` | 런타임 시 사용할 모든 의존성 (해결 가능) | ✅ | ❌ |

🔹 **예제 (`build.gradle.kts`)**
```kotlin
dependencies {
    implementation("org.springframework:spring-core:5.3.0")
    runtimeOnly("org.postgresql:postgresql:42.3.1")
}
```
✅ **`runtimeOnly`는 애플리케이션 실행 시에만 사용되므로, JDBC 드라이버 같은 라이브러리를 선언할 때 유용함**  

---

## **📌 4. Testing 관련 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `testImplementation` | 테스트 코드에서만 사용되는 의존성 (일반 코드에서는 접근 불가) | ❌ | ✅ |
| `testRuntimeOnly` | 테스트 실행 시 필요한 런타임 의존성 | ❌ | ✅ |
| `testRuntimeClasspath` | 테스트 실행 시 모든 런타임 의존성을 포함 | ✅ | ❌ |

🔹 **예제 (`build.gradle.kts`)**
```kotlin
dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.8.1")
    testRuntimeOnly("org.mockito:mockito-core:4.2.0")
}
```
✅ **`testImplementation`은 테스트 코드에서만 접근 가능하며, `testRuntimeOnly`는 실행 시만 포함됨**  

---

## **📌 5. Annotation Processor 관련 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `annotationProcessor` | 컴파일 시 어노테이션 기반 코드 생성을 위한 의존성 | ❌ | ✅ |
| `kapt` (Kotlin 전용) | Kotlin Annotation Processing Tool 사용 시 필요한 설정 | ❌ | ✅ |

🔹 **예제 (`build.gradle.kts`)**
```kotlin
dependencies {
    annotationProcessor("org.projectlombok:lombok:1.18.22")
    kapt("com.google.dagger:dagger-compiler:2.40.5")
}
```
✅ **`annotationProcessor`는 Java에서, `kapt`는 Kotlin에서 사용됨**  

---

## **📌 6. Gradle 8.x에서 추가된 새로운 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `implementationDependenciesMetadata` | `implementation` 의존성의 메타데이터 전용 | ✅ | ❌ |
| `runtimeDependenciesMetadata` | `runtimeOnly` 의존성의 메타데이터 전용 | ✅ | ❌ |

🔹 **메타데이터 Configuration은 BOM (Bill of Materials) 관리 시 유용**  
```kotlin
dependencies {
    implementation(platform("org.springframework.boot:spring-boot-dependencies:2.7.0"))
}
```
✅ **Gradle 8.x에서는 의존성 메타데이터를 쉽게 조회할 수 있음**

---

## **📌 7. 프로젝트 간 의존성 관련 Configuration**  
| Configuration | 설명 | `canBeResolved` | `canBeConsumed` |
|--------------|------|----------------|----------------|
| `apiElements` | `api` 의존성을 다른 모듈에서 사용할 수 있도록 노출 | ❌ | ✅ |
| `runtimeElements` | `runtimeOnly` 의존성을 다른 모듈에서 사용할 수 있도록 노출 | ❌ | ✅ |

🔹 **멀티모듈 프로젝트에서 사용 예제 (`build.gradle.kts`)**
```kotlin
java {
    withSourcesJar()
    withJavadocJar()
}
```
✅ **다른 모듈에서 `apiElements`를 통해 의존성을 가져올 수 있음**

---

## **🚀 최신 Gradle 8.x 기준 정리**
✔ `implementation`, `api`, `compileOnly` 등의 주요 Configuration 존재  
✔ `runtimeOnly`는 실행 시점에만 필요한 의존성을 선언할 때 사용  
✔ `testImplementation`, `testRuntimeOnly`는 테스트 코드 실행 시 유용  
✔ `annotationProcessor`, `kapt`는 어노테이션 프로세싱을 위한 설정  
✔ Gradle 8.x에서는 **의존성 메타데이터 Configuration** (`implementationDependenciesMetadata`) 추가  

---

Gradle의 Configuration 설정에 대해 정리해드리겠습니다:

### canBeResolved=false (선언용 Configuration)
1. **api**
   - 의존성을 선언하는 용도
   - 컴파일 및 런타임에 필요한 의존성 전파
   - 예: `api("com.example:library:1.0")`

2. **implementation**
   - 의존성을 선언하는 용도
   - 컴파일 시에만 필요한 의존성
   - 예: `implementation("com.example:library:1.0")`

3. **compileOnly**
   - 컴파일 시에만 필요한 의존성 선언
   - 런타임에는 포함되지 않음
   - 예: `compileOnly("com.example:library:1.0")`

4. **runtimeOnly**
   - 런타임에만 필요한 의존성 선언
   - 예: `runtimeOnly("com.example:library:1.0")`

### canBeResolved=true (해결용 Configuration)
1. **compileClasspath**
   - 컴파일 시 필요한 모든 의존성을 해결
   - 예: `configurations.compileClasspath`

2. **runtimeClasspath**
   - 런타임 시 필요한 모든 의존성을 해결
   - 예: `configurations.runtimeClasspath`

3. **testCompileClasspath**
   - 테스트 컴파일 시 필요한 의존성을 해결
   - 예: `configurations.testCompileClasspath`

4. **testRuntimeClasspath**
   - 테스트 런타임 시 필요한 의존성을 해결
   - 예: `configurations.testRuntimeClasspath`

### 사용 예시
```kotlin
// 선언용 Configuration
dependencies {
    api("com.example:library:1.0")        // 선언만 가능
    implementation("com.example:lib:1.0") // 선언만 가능
}

// 해결용 Configuration
tasks.register("printDependencies") {
    doLast {
        configurations.runtimeClasspath.forEach { println(it) }  // 해결 가능
    }
}
```

### 주의사항
1. `canBeResolved=false`인 Configuration은 의존성을 선언하는 용도로만 사용
2. `canBeResolved=true`인 Configuration은 의존성을 해결하는 용도로 사용
3. 잘못된 Configuration 사용 시 위와 같은 에러 발생 가능

이러한 설정들은 Gradle의 의존성 관리 시스템에서 중요한 역할을 하며, 올바른 Configuration을 선택하는 것이 빌드 성능과 정확성에 영향을 미칩니다.
