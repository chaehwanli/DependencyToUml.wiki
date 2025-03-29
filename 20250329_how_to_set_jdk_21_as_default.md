## jdk 23 was installed at first

- check java version
``` bash
> java --version 
openjdk 23.0.2 2025-01-21
OpenJDK Runtime Environment Homebrew (build 23.0.2)
OpenJDK 64-Bit Server VM Homebrew (build 23.0.2, mixed mode, sharing)

> echo $PATH
/opt/homebrew/opt/openjdk/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/Library/Frameworks/Python.framework/Versions/3.12/bin:/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Frameworks/Python.framework/Versions/3.12/bin

```

- java 23 installed path
/opt/homebrew/opt/openjdk/bin

## install jdk 21 via homebrew

- install
``` bash
brew install openjdk@21
==> Downloading https://formulae.brew.sh/api/formula.jws.json
==> Downloading https://formulae.brew.sh/api/cask.jws.json
==> Downloading https://ghcr.io/v2/homebrew/core/openjdk/21/manifests/21.0.6
############################################################################################ 100.0%
==> Fetching openjdk@21
==> Downloading https://ghcr.io/v2/homebrew/core/openjdk/21/blobs/sha256:94aa699d0af1fe3c167f767e3e
############################################################################################ 100.0%
==> Pouring openjdk@21--21.0.6.arm64_ventura.bottle.tar.gz
==> Caveats
For the system Java wrappers to find this JDK, symlink it with
  sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk

openjdk@21 is keg-only, which means it was not symlinked into /opt/homebrew,
because this is an alternate version of another formula.

If you need to have openjdk@21 first in your PATH, run:
  echo 'export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"' >> /Users/moon-shinui/.zshrc

For compilers to find openjdk@21 you may need to set:
  export CPPFLAGS="-I/opt/homebrew/opt/openjdk@21/include"
==> Summary
🍺  /opt/homebrew/Cellar/openjdk@21/21.0.6: 600 files, 330.6MB
==> Running `brew cleanup openjdk@21`...
Disable this behaviour by setting HOMEBREW_NO_INSTALL_CLEANUP.
Hide these hints with HOMEBREW_NO_ENV_HINTS (see `man brew`).
```

## set PATH

- java path 
``` bash
> which java
/opt/homebrew/opt/openjdk/bin/java
```

- openjdk@21
``` bash
ls -l /opt/homebrew/opt/openjdk@21
lrwxr-xr-x  1 moon-s***  admin  27 Mar 29 15:08 /opt/homebrew/opt/openjdk@21 -> ../Cellar/openjdk@21/21.0.6
```
JDK 21의 실제 설치 경로는 /opt/homebrew/Cellar/openjdk@21/21.0.6 

- set
```
> export PATH="opt/homebrew/opt/openjdk@21/bin:$PATH"
> echo $PATH
opt/homebrew/opt/openjdk@21/bin:/opt/homebrew/opt/openjdk/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/Library/Frameworks/Python.framework/Versions/3.12/bin:/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Frameworks/Python.framework/Versions/3.12/bin

```