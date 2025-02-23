# Gradle API를 사용하여 의존성을 분석하는 구조

## code

``` java
package org.example;

import org.gradle.api.Project;
import org.gradle.api.artifacts.Configuration;
import org.gradle.api.artifacts.Dependency;
import org.gradle.api.artifacts.ResolvedDependency;

// Gradle 의존성 분석기
public interface GradleDependencyAnalyzer {
    List<DependencyInfo> analyzeProject(Project project);
}

// Gradle 의존성 분석 구현체
public class DefaultGradleDependencyAnalyzer implements GradleDependencyAnalyzer {
    @Override
    public List<DependencyInfo> analyzeProject(Project project) {
        List<DependencyInfo> dependencies = new ArrayList<>();
        
        // 모든 configuration 순회
        for (Configuration configuration : project.getConfigurations()) {
            if (configuration.isCanBeResolved()) {
                Set<ResolvedDependency> resolvedDependencies = configuration
                    .getResolvedConfiguration()
                    .getFirstLevelModuleDependencies();
                
                analyzeDependencies(resolvedDependencies, dependencies);
            }
        }
        return dependencies;
    }
    
    private void analyzeDependencies(Set<ResolvedDependency> resolvedDeps, 
                                   List<DependencyInfo> dependencies) {
        for (ResolvedDependency dep : resolvedDeps) {
            dependencies.add(new DependencyInfo(
                dep.getModuleGroup(),
                dep.getModuleName(),
                dep.getVersion(),
                DependencyType.DEPENDENCY
            ));
            
            // 재귀적으로 하위 의존성 분석
            analyzeDependencies(dep.getChildren(), dependencies);
        }
    }
}

// StarUML 다이어그램 생성기
public interface StarUMLGenerator {
    void generatePackageDiagram(List<DependencyInfo> dependencies, String outputPath);
}

// 의존성 정보 클래스
public class DependencyInfo {
    private final String group;
    private final String name;
    private final String version;
    private final DependencyType type;
    
    public DependencyInfo(String group, String name, String version, DependencyType type) {
        this.group = group;
        this.name = name;
        this.version = version;
        this.type = type;
    }
    
    // getters
    public String getGroup() { return group; }
    public String getName() { return name; }
    public String getVersion() { return version; }
    public String getType() { return type; }
}

// 의존성 타입
public enum DependencyType {
    DEPENDENCY,
    IMPLEMENTATION,
    API,
    RUNTIME
}

// Gradle 플러그인 메인 클래스
public class GradlePackageAnalyzerPlugin implements Plugin<Project> {
    @Override
    public void apply(Project project) {
        GradleDependencyAnalyzer analyzer = new DefaultGradleDependencyAnalyzer();
        StarUMLGenerator generator = new DefaultStarUMLGenerator(); // 구현 필요
        
        project.getTasks().register("generatePackageDiagram", task -> {
            task.doLast(t -> {
                List<DependencyInfo> dependencies = analyzer.analyzeProject(project);
                generator.generatePackageDiagram(dependencies, 
                    project.getBuildDir().toString() + "/package-diagram.mdj");
            });
        });
    }
}
```

## 이 구조는 다음과 같은 특징이 있습니다:

1. GradleDependencyAnalyzer:
- Gradle Project API를 사용하여 프로젝트의 의존성을 분석
- Configuration과 ResolvedDependency를 통해 실제 의존성 정보 추출
- 재귀적으로 하위 의존성까지 분석 가능

2. StarUMLGenerator:
- 분석된 의존성 정보를 StarUML 형식(.mdj)으로 변환
- 패키지 다이어그램 생성

3. DependencyInfo:
- group (예: org.springframework)
- name (예: spring-core)
- version
- 의존성 타입 정보 포함

4. GradlePackageAnalyzerPlugin:
- Gradle 플러그인으로 구현
- generatePackageDiagram 태스크 제공

## 사용 방법:
1. 플러그인을 프로젝트에 적용
2. ./gradlew generatePackageDiagram 실행
3. build 디렉토리에 package-diagram.mdj 파일 생성

## 추가로 필요한 작업:
- StarUML 다이어그램 생성 로직 구현
- 의존성 필터링 기능
- 다이어그램 스타일 커스터마이징 옵션
- 에러 처리 및 로깅