`File` 클래스를 사용하려면 `java.io.File`을 import해야 합니다.  

### **올바른 import 문**  
```kotlin
import java.io.File
```

### **예제 코드**  
```kotlin
import java.io.File

fun main() {
    val outputPath = "output.puml"
    val plantUMLContent = """
        @startuml
        Alice -> Bob: Hello
        @enduml
    """.trimIndent()

    File(outputPath).writeText(plantUMLContent)

    println("PlantUML 파일이 생성되었습니다: $outputPath")
}
```

이 코드 실행 후 `output.puml` 파일이 생성됩니다. 🚀