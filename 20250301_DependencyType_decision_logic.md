## commit
https://github.com/chaehwanli/DependencyToUml/commit/4daaa8f2d10392f9510af1eceb6bb874d174c9f9

## SourceCode
DependencyToUml\dependency_to_uml\src\main\kotlin\com\meteroid\dep2uml\analyzer\DefaultGradleDependencyAnalyzer.kt

### As-is
``` kotlin
    private fun analyzeDependency(
...
            DependencyInfo(
                group = dependency.moduleGroup,
                name = dependency.moduleName,
                version = dependency.moduleVersion,
                type = DependencyType.IMPLEMENTATION
            )
...
    }
```

### TestCodes
dependency_to_uml\src\test\kotlin\com\meteroid\dep2uml\DefaultGradleDependencyAnalyzerTest.kt

``` kotlin
@Test
    fun `should analysis of various dependency types`() {
...
        // Then
        assertEquals(4, result.size)
        with(result.first()) {
            assertEquals("com.fasterxml.jackson.core", group)
            assertEquals("jackson-databind", name)
            assertEquals("2.15.2", version)
            assertEquals(DependencyType.API, type)
        }
        with(result.last()) {
            assertEquals("org.logback", group)
            assertEquals("logback-classic", name)
            assertEquals("1.1.2", version)
            assertEquals(DependencyType.RUNTIME, type)
        }
...
    }
```

### To-Be
DependencyType 을 configuration.name 에 따라서 지정되도록 하는 코드로 수정

### How to
1. configurationName 매개변수 추가: analyzeDependency 함수에 configurationName 매개변수를 추가하여 현재 분석 중인 의존성이 속한 configuration의 이름을 전달합니다.
2. when 문 사용: configurationName에 따라 DependencyType을 설정합니다. api, implementation, runtime 등의 키워드를 포함하는지 확인하고, 해당하는 타입을 반환합니다.
3. 기본값 설정: 만약 어떤 타입에도 해당하지 않는 경우, 기본값으로 DependencyType.COMPILE_ONLY를 설정합니다.

``` Kotlin
private fun analyzeDependency(
    dependency: ResolvedDependency,
    processed: MutableSet<String> = mutableSetOf(),
    configurationName: String
): List<DependencyInfo> {
    val key = "${dependency.moduleGroup}:${dependency.moduleName}"
    if (key in processed) {
        return emptyList() // 순환 참조 감지
    }

    processed.add(key)

    // DependencyType을 configuration.name에 따라 설정
    val type = when {
        configurationName.contains("api", ignoreCase = true) -> DependencyType.API
        configurationName.contains("implementation", ignoreCase = true) -> DependencyType.IMPLEMENTATION
        configurationName.contains("runtime", ignoreCase = true) -> DependencyType.RUNTIME
        else -> DependencyType.COMPILE_ONLY // 기본값
    }

    return listOf(
        DependencyInfo(
            group = dependency.moduleGroup,
            name = dependency.moduleName,
            version = dependency.moduleVersion,
            type = type
        )
    ) + dependency.children.flatMap { analyzeDependency(it, processed, configurationName) }
}
```

### 호출 부분 수정
``` kotlin
override fun analyzeProject(project: Project): List<DependencyInfo> {
    return project.configurations
        .filter { it.isCanBeResolved }
        .flatMap { configuration ->
            configuration.resolvedConfiguration
                .firstLevelModuleDependencies
                .flatMap { analyzeDependency(it, mutableSetOf(), configuration.name) } // configuration.name 전달
        }
}

```
