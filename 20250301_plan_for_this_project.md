
Gradle 의존성을 분석하여 StarUML 다이어그램을 생성하는 프로젝트의 개발 계획

## 1단계: [기본 구조 설정 및 의존성 분석](https://github.com/chaehwanli/DependencyToUml/wiki/20250301_dependency_analysis) 
- [x] 프로젝트 기본 구조 설정
- [x] GradleDependencyAnalyzer 인터페이스 및 테스트 작성
- [x] DefaultGradleDependencyAnalyzer 구현
- [x] 직접 의존성 분석
- [x] 전이 의존성 분석
- [x] 순환 의존성 처리

~~## 2단계: StarUML 다이어그램 생성~~

~~- [ ] StarUMLGenerator 구현 완성~~

~~- [ ] MDJ 파일 포맷 연구~~

~~- [ ] 패키지 다이어그램 생성~~

~~- [ ] 의존성 관계 표현~~

~~- [ ] 레이아웃 최적화~~

## 2단계: [PlantUML 변환 구현](https://github.com/chaehwanli/DependencyToUml/wiki/20250301_convert_to_plantuml)
- [x] PlantUML 라이브러리 선택
- [x] PlantUMLGenerator 인터페이스 정의
- [x] DefaultPlantUMLGenerator 구현
- [x] 의존성 관계 표현
- [x] 테스트 및 검증
## 🏃‍♂️ 3단계: [Gradle 플러그인 개발](https://github.com/chaehwanli/DependencyToUml/wiki/20250301_plugin_development)
- [x] Gradle 태스크 구현
- [ ] 플러그인 설정 옵션 추가
- [x] 출력 파일 경로
- [ ] 다이어그램 스타일 설정
- [ ] 의존성 필터링 옵션
## 4단계: 기능 개선 및 최적화
- [ ] 성능 최적화
- [ ] 대규모 프로젝트 처리
- [ ] 캐시 구현
- [ ] 추가 기능
- [ ] 다양한 다이어그램 타입 지원
- [ ] 의존성 그룹화
- [ ] 커스텀 스타일링
## 5단계: 문서화 및 배포
- [x] README 작성
- [x] 사용 예제 추가
- [x] Gradle Plugin Portal 배포
- [ ] 버전 관리 전략 수립

