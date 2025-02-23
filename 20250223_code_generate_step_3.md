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

