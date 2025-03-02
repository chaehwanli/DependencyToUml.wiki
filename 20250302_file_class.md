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

---
아래는 **텍스트 파일을 읽어서 `String`으로 반환하는 함수**를 Kotlin과 Java로 각각 구현한 코드입니다.  

---

## **📌 Kotlin 코드 예제**
```kotlin
import java.io.File

fun readTextFile(filePath: String): String {
    return File(filePath).readText()
}

fun main() {
    val filePath = "sample.txt" // 파일 경로를 입력하세요
    val content = readTextFile(filePath)
    println(content)
}
```
### **📌 설명**
- `File(filePath).readText()` → 주어진 파일의 내용을 `String`으로 읽어옵니다.
- UTF-8 인코딩을 기본적으로 사용합니다.

---

## **📌 Java 코드 예제**
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;

public class FileUtil {
    public static String readTextFile(String filePath) throws IOException {
        return new String(Files.readAllBytes(Paths.get(filePath)));
    }

    public static void main(String[] args) {
        try {
            String filePath = "sample.txt"; // 파일 경로를 입력하세요
            String content = readTextFile(filePath);
            System.out.println(content);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
### **📌 설명**
- `Files.readAllBytes(Paths.get(filePath))` → 파일의 모든 바이트를 읽어 `String`으로 변환합니다.
- `IOException`을 처리해야 합니다.

---

### **📝 추가 사항**
- 파일이 존재하지 않으면 `NoSuchFileException` 또는 `IOException`이 발생할 수 있습니다.
- UTF-8이 아닌 인코딩이 필요하면 Kotlin에서는 `File(filePath).readText(Charsets.ISO_8859_1)`을 사용할 수 있습니다.
- Java에서는 `Files.readString(Paths.get(filePath), StandardCharsets.UTF_8)`을 사용할 수도 있습니다.

이제 위 함수들을 사용하면 파일을 `String`으로 쉽게 변환할 수 있습니다! 🚀