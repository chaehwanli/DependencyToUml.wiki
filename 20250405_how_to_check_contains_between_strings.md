## targetName 의 내용이 sourceName의 내용에 포함된건지 확인하는 코드
## Code to check if the content of targetName is included in the content of sourceName

example)
- sourceName = "abc.def.ghi"
- targetName = "abc.def"

이런 상황이면 sourceName 에 targetName이  포함되어 있는 거야. 

## Codes
``` kotlin

val processedRelations = mutableSetOf<String>()
dependencies.forEach { dep ->
    dep.dependencies.forEach { dependencyName ->
        val sourceName = dep.group + "." + dep.name
        val targetName = dependencyName
        
        // sourceName에 targetName이 포함되어 있는지 확인
        val sourceParts = sourceName.split(".")
        val targetParts = targetName.split(".")
        val isContained = targetParts.zip(sourceParts).all { (target, source) -> target == source }
        
        if (!isContained) {
            val relation = "$sourceName --> $targetName : ${dep.type}"
            
            if (processedRelations.add(relation)) {
                sb.append("    $relation\n")
            }
        }
    }
} 
```

## Explain
1. try to seperate with "." both sourceName and targetName
``` kotlin
   val sourceParts = sourceName.split(".")  // ["abc", "def", "ghi"]
   val targetParts = targetName.split(".")  // ["abc", "def"]
```

2. Use the zip function to pair elements of two lists:
``` kotlin
   // zip 결과: [("abc", "abc"), ("def", "def")]
```

3. Use the all function to check if all pairs are equal.
``` kotlin
   val isContained = targetParts.zip(sourceParts).all { (target, source) -> target == source }
```

4. test 
``` kotlin
// example 1
sourceName = "abc.def.ghi"
targetName = "abc.def"
// isContained = true (targetName이 sourceName의 시작 부분과 일치)

// example 2
sourceName = "abc.def.ghi"
targetName = "def.ghi"
// isContained = false (targetName이 sourceName의 시작 부분과 일치하지 않음)

// example 3
sourceName = "abc.def.ghi"
targetName = "abc.def.ghi.jkl"
// isContained = false (targetName이 sourceName보다 길어서 zip이 불완전)
```
