## 1. install [Cursor Ai](https://www.cursor.com/)

1.1 download for macoc

1.2 cursor-darwin-universal.dmg

<img width="437" alt="image" src="https://github.com/user-attachments/assets/414645ec-a3f6-44df-8a13-02077c981b15" />

## 2. clone [https://github.com/chaehwanli/DependencyToUml.git](https://github.com/chaehwanli/DependencyToUml.git)

## 3. mac에서 github 개발 환경 설정 방법 알려줘

1. install homebrew
``` bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
<img width="950" alt="image" src="https://github.com/user-attachments/assets/8c2ba269-7642-4394-a94b-726cd2b01980" />

2. install git
``` bash
brew install git
```
<img width="713" alt="image" src="https://github.com/user-attachments/assets/8838cd62-7905-4c3d-b8f6-d0c688efe810" />

<img width="727" alt="image" src="https://github.com/user-attachments/assets/0d58da29-c68a-4264-88f4-9c6a1a2cb7c7" />

<img width="949" alt="image" src="https://github.com/user-attachments/assets/bf48b649-62cf-41b0-8cb0-8388aa0d67a8" />

2.1 check version of git
``` bash
> git --version
git version 2.39.2 (Apple Git-143)
```

2.2 Configure git
``` bash
git config --global user.name "당신의 이름"
git config --global user.email "당신의 이메일"
```
<img width="539" alt="image" src="https://github.com/user-attachments/assets/1f3a54a1-ee19-424c-abb4-6b854d3eef6d" />

2.3 Account github

- make account (if you have not)
- generate SSH Key
``` bash
ssh-keygen -t ed25519 -C "당신의 이메일"
```
- register generated key
``` bash
cat ~/.ssh/id_ed25519.pub
```
<img width="777" alt="image" src="https://github.com/user-attachments/assets/40a40ee6-9d76-48fb-ad17-93ce2a2fa985" />

copy printed text to SSH Key section

3. install gh
``` bash
> brew install gh
==> Downloading https://formulae.brew.sh/api/formula.jws.json
==> Downloading https://formulae.brew.sh/api/cask.jws.json
==> Downloading https://ghcr.io/v2/homebrew/core/gh/manifests/2.69.0
################################################################################################################################ 100.0%
==> Fetching gh
==> Downloading https://ghcr.io/v2/homebrew/core/gh/blobs/sha256:f7b1fb2a0267f7a2fb91c4f5089484e9131b9ac11dd168cb752d59727953f493
################################################################################################################################ 100.0%
==> Pouring gh--2.69.0.arm64_ventura.bottle.tar.gz
==> Caveats
zsh completions have been installed to:
  /opt/homebrew/share/zsh/site-functions
==> Summary
🍺  /opt/homebrew/Cellar/gh/2.69.0: 212 files, 42.8MB
==> Running `brew cleanup gh`...
Disable this behaviour by setting HOMEBREW_NO_INSTALL_CLEANUP.
Hide these hints with HOMEBREW_NO_ENV_HINTS (see `man brew`).
```

4. install gradle
``` bash
> brew install gradle

> gradle --version
Welcome to Gradle 8.13!

Here are the highlights of this release:
 - Daemon JVM auto-provisioning
 - Enhancements for Scala plugin and JUnit testing
 - Improvements for build authors and plugin developers

For more details see https://docs.gradle.org/8.13/release-notes.html


------------------------------------------------------------
Gradle 8.13
------------------------------------------------------------

Build time:    2025-02-25 09:22:14 UTC
Revision:      073314332697ba45c16c0a0ce1891fa6794179ff

Kotlin:        2.0.21
Groovy:        3.0.22
Ant:           Apache Ant(TM) version 1.10.15 compiled on August 25 2024
Launcher JVM:  23.0.2 (Homebrew 23.0.2)
Daemon JVM:    /opt/homebrew/Cellar/openjdk/23.0.2/libexec/openjdk.jdk/Contents/Home (no JDK specified, using current Java home)
OS:            Mac OS X 13.2 aarch64

> whereis gradle
gradle: /opt/homebrew/bin/gradle
```

5. install jdk
``` bash
brew install openjdk
==> Downloading https://formulae.brew.sh/api/cask.jws.json
Warning: openjdk 23.0.2 is already installed and up-to-date.
To reinstall 23.0.2, run:
  brew reinstall openjdk
```

``` bash
brew install openjdk
==> Downloading https://formulae.brew.sh/api/cask.jws.json
Warning: openjdk 23.0.2 is already installed and up-to-date.
To reinstall 23.0.2, run:
  brew reinstall openjdk
```
Java가 설치되어 있지만 PATH에 설정되어 있지 않은 것 같습니다. OpenJDK의 설치 위치를 확인해보겠습니다.
``` bash
/opt/homebrew/opt/openjdk/bin/java -
-version
openjdk 23.0.2 2025-01-21
OpenJDK Runtime Environment Homebrew (build 23.0.2)
OpenJDK 64-Bit Server VM Homebrew (build 23.0.2, mixed mode, sharing)
```
Java가 설치되어 있지만 PATH에 설정되어 있지 않아서 발생하는 문제입니다. Java를 PATH에 추가하기 위해 다음 명령어를 실행해보겠습니다:
``` bash
> echo 'export PATH="/opt/homebrew/opt/openjdk/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
> java --version
openjdk 23.0.2 2025-01-21
OpenJDK Runtime Environment Homebrew (build 23.0.2)
OpenJDK 64-Bit Server VM Homebrew (build 23.0.2, mixed mode, sharing)
```

## 4. build

1. build
``` bash
> ./gradlew
./gradlew
Downloading https://services.gradle.org/distributions/gradle-8.12.1-bin.zip
.............10%.............20%.............30%.............40%.............50%.............60%.............70%.............80%.............90%.............100%

Welcome to Gradle 8.12.1!

Here are the highlights of this release:
 - Enhanced error and warning reporting with the Problems API
 - File-system watching support on Alpine Linux
 - Build and test Swift 6 libraries and apps

For more details see https://docs.gradle.org/8.12.1/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)
Calculating task graph as no cached configuration is available for tasks: 

> Task :help

Welcome to Gradle 8.12.1.

To run a build, run gradlew <task> ...

To see a list of available tasks, run gradlew tasks

To see more detail about a task, run gradlew help --task <task>

To see a list of command-line options, run gradlew --help

For more detail on using Gradle, see https://docs.gradle.org/8.12.1/userguide/command_line_interface.html

For troubleshooting, visit https://help.gradle.org

BUILD SUCCESSFUL in 48s
1 actionable task: 1 executed
Configuration cache entry stored.
```