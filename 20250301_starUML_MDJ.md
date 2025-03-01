### **StarUML의 MDJ 파일이란?**  

**MDJ (Model JSON) 파일**은 **StarUML**에서 사용하는 **모델링 데이터 파일**입니다.  
StarUML은 UML 다이어그램을 작성할 수 있는 도구이며, UML 모델을 저장할 때 **MDJ 형식**을 사용합니다.  

---

### **1. MDJ 파일의 특징**  
✅ **JSON 기반**  
- MDJ 파일은 **JSON(JavaScript Object Notation)** 형식으로 되어 있어 사람이 읽고 수정할 수 있음  
- 텍스트 기반이라 Git과 같은 **버전 관리 시스템(VCS)**에 적합  

✅ **UML 모델 저장**  
- **클래스 다이어그램, 시퀀스 다이어그램, 패키지 다이어그램 등** 모든 UML 요소 저장  
- UML 요소들의 **속성, 관계, 다이어그램 정보** 포함  

✅ **StarUML 전용 포맷**  
- StarUML에서 모델링한 데이터를 저장할 때 기본적으로 `.mdj` 확장자로 저장됨  

---

### **2. MDJ 파일 예제 (JSON 구조)**  
아래는 간단한 MDJ 파일의 일부 예제입니다.
```json
{
  "id": "123456",
  "name": "MyUMLModel",
  "type": "UMLClassDiagram",
  "ownedElements": [
    {
      "id": "c1",
      "name": "User",
      "type": "UMLClass",
      "attributes": [
        {
          "id": "a1",
          "name": "name",
          "type": "UMLAttribute",
          "visibility": "public"
        }
      ]
    }
  ]
}
```
✅ `id`: UML 요소의 고유 ID  
✅ `name`: 요소의 이름 (예: "User")  
✅ `type`: 요소의 유형 (예: `UMLClass`, `UMLClassDiagram`)  
✅ `attributes`: 클래스가 가지는 속성  

---

### **3. MDJ 파일을 다루는 방법**  

✅ **StarUML에서 열기**  
1. **StarUML 실행**  
2. **File → Open**을 선택  
3. `.mdj` 파일 선택 후 열기  

✅ **MDJ 파일을 JSON으로 수정**  
- JSON 파일이므로 **텍스트 편집기 (VS Code, Sublime Text, Notepad++)**로 열어서 직접 수정 가능  
- 다이어그램 요소를 직접 추가/삭제할 수 있음  

✅ **다른 형식으로 내보내기**  
- StarUML에서 **PNG, PDF, XMI, JSON 등 다양한 포맷으로 Export 가능**  
- `File → Export As`를 통해 변환  

✅ **Git과 연동 가능**  
- MDJ 파일은 JSON 기반이라 Git을 이용한 **버전 관리(VCS)**가 가능  
- 다이어그램의 변경 이력을 관리할 수 있음  

---

### **4. MDJ 파일을 활용한 자동화 가능성**  
MDJ는 JSON이기 때문에 **자동화 스크립트**를 사용해서 특정 모델을 자동 생성하거나 분석할 수 있음.  
예를 들어:  
✅ **Gradle 의존성을 분석하고 StarUML에서 패키지 다이어그램 생성**  
✅ **자동화 스크립트(Python, Node.js 등)로 UML 모델을 JSON 형태로 변환하여 MDJ 파일 생성**  
✅ **CI/CD에서 MDJ 파일을 분석하여 UML 모델 변경 사항 검토**  

---

### **📌 결론**  
- **MDJ 파일은 StarUML에서 UML 모델을 저장하는 JSON 기반의 데이터 파일**  
- **텍스트 기반이라 Git을 이용한 형상 관리 가능**  
- **JSON 형식이므로 자동화 및 프로그래밍적으로 처리 가능**  
- **UML 다이어그램을 내보내거나 불러올 때 유용함**  
