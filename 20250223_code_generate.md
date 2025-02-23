# workinkg with Cursor AI

dependency 관계를 참고해서 staruml로 package 관계를 만드는 프로그램을 만들거야.
필요한 모듈과 interface를 작성해줘

패키지 관계를 분석하고 StarUML 다이어그램을 생성하는 프로그램을 만들기 위해 다음과 같은 구조를 제안드립니다.
``` java
package org.example;

// 의존성 분석을 위한 인터페이스
public interface DependencyAnalyzer {
    List<DependencyInfo> analyzeDependencies(String projectPath);
}

// StarUML 다이어그램 생성을 위한 인터페이스
public interface DiagramGenerator {
    void generateDiagram(List<DependencyInfo> dependencies, String outputPath);
}

// 의존성 정보를 담는 클래스
public class DependencyInfo {
    private String sourcePackage;
    private String targetPackage;
    private DependencyType type;
    
    // 생성자, getter, setter 등
}

// 의존성 타입 열거형
public enum DependencyType {
    DEPENDENCY,
    IMPORT,
    INHERITANCE,
    IMPLEMENTATION
}

// 메인 클래스
public class PackageAnalyzer {
    private final DependencyAnalyzer analyzer;
    private final DiagramGenerator generator;
    
    public PackageAnalyzer(DependencyAnalyzer analyzer, DiagramGenerator generator) {
        this.analyzer = analyzer;
        this.generator = generator;
    }
    
    public void analyze(String projectPath, String outputPath) {
        List<DependencyInfo> dependencies = analyzer.analyzeDependencies(projectPath);
        generator.generateDiagram(dependencies, outputPath);
    }
}
```

주요 컴포넌트 설명:

DependencyAnalyzer:

프로젝트의 소스 코드를 분석하여 패키지 간의 의존성을 추출
AST(Abstract Syntax Tree) 파서나 바이트코드 분석 도구를 사용할 수 있음

DiagramGenerator:

StarUML API를 사용하여 실제 다이어그램을 생성
분석된 의존성 정보를 StarUML 형식으로 변환

DependencyInfo:

패키지 간의 의존성 정보를 저장하는 데이터 클래스
소스 패키지, 타겟 패키지, 의존성 타입 등의 정보 포함

DependencyType:

다양한 의존성 타입을 정의하는 열거형
일반 의존성, 임포트, 상속, 구현 등

구현을 위해 필요한 외부 라이브러리:
1. JavaParser 또는 ASM: 자바 소스 코드 또는 바이트코드 분석
2. StarUML API: 다이어그램 생성
3. Gradle/Maven API: 프로젝트 의존성 정보 추출
