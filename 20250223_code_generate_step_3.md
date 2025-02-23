# condition
모듈들은 kotlin 으로 작성할거고 소스 코드 파일도 적당히 분리해줘 
test code도 같이 작성해줘. TDD 방식으로 개발할거야

## Kotlin으로 TDD 방식의 구현을 위해 파일 구조를 제안
```
src/
├── main/
│   └── kotlin/
│       └── com/
│           └── meteroid/
│               └── dep2uml/
│                   ├── analyzer/
│                   │   ├── GradleDependencyAnalyzer.kt
│                   │   └── DefaultGradleDependencyAnalyzer.kt
│                   ├── generator/
│                   │   ├── StarUMLGenerator.kt
│                   │   └── DefaultStarUMLGenerator.kt
│                   ├── model/
│                   │   ├── DependencyInfo.kt
│                   │   └── DependencyType.kt
│                   └── plugin/
│                       └── GradlePackageAnalyzerPlugin.kt
└── test/
    └── kotlin/
        └── com/
            └── meteroid/
                └── dep2uml/
                    ├── analyzer/
                    │   └── DefaultGradleDependencyAnalyzerTest.kt
                    └── generator/
                        └── DefaultStarUMLGeneratorTest.kt
```

## Commit codes
[commit](https://github.com/chaehwanli/DependencyToUml/commit/a152551ec2f57a35b093e82c5f96babfaca74d87)

## fix to build errors
### add dependency for Junit5 
build.gradle.kts
``` gradle
// ... existing code ...

dependencies {
// ... existing code ...
    testImplementation("org.junit.jupiter:junit-jupiter-api:5.11.1")
    testImplementation("org.junit.jupiter:junit-jupiter-engine:5.11.1")
    testImplementation("org.junit.jupiter:junit-jupiter-params:5.11.1")
    testImplementation("org.junit.jupiter:junit-jupiter-migrationsupport:5.11.1")
// ... existing code ...
}
```

### add dependency for Gradle API
build.gradle.kts
``` gradle
// ... existing code ...

dependencies {
    implementation(gradleApi())  // Gradle API 의존성 추가
// ... existing code ...
}
```

### add dependency for Kotlin DSL
build.gradle.kts
``` gradle
plugins {
    `kotlin-dsl`  // Kotlin DSL 플러그인 추가
// ... existing code ...
}

repositories {
// ... existing code ...
    gradlePluginPortal()  // Gradle 플러그인 저장소 추가
}
// ... existing code ...
```

### add dependency for JUnit kotlin-test (@Test annotation)
build.gradle.kts
``` gradle
// ... existing code ...
dependencies {
    // Kotlin Test 의존성 추가
    testImplementation(kotlin("test"))
    testImplementation(kotlin("test-junit5"))

// ... existing code ...    
}

tasks.test {
    useJUnitPlatform()  // JUnit 5 사용 설정
}
// ... existing code ...
```

### bin folder 아래의 파일 git 제외
.gitignore

``` 
# Gradle
.gradle/
build/
bin/

# IDE
.idea/
*.iml
.project
.classpath
.settings/

# Kotlin
*.class
*.jar
*.war
*.ear
*.log

# OS specific
.DS_Store
Thumbs.db
```
