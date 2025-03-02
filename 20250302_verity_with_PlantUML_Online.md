verify with [plantUML Online](https://plantuml.online/)

generated uml file : 
```uml
@startuml
package com.example {
    class libraryA {
        version : 1.0.0
    }
}
package com.example.utils {
    class libraryB {
        version : 1.2.0
    }
}
package org.example {
    class libraryC {
        version : 2.0.0
    }
}
com.example.libraryA --> com.example.utils.libraryB
com.example.libraryA --> org.example.libraryC
@enduml
```

![image](https://github.com/user-attachments/assets/9d751cd8-a29d-4355-95af-798b59c72864)
