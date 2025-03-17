# Error Screen in Android studio
![image](https://github.com/user-attachments/assets/3f31354f-e30b-4e6f-816d-21089b4d8bc3)

# what is GPG
Gpg4win (GNU Privacy Guard for Windows)

# 왜 갑자기 gpg key를 요구하는가?
- [x] 재현 경로 확인
``` 
DependencyToUml 프로젝트에서 branch 변경시 에러 발생함 (3/15)
발생 안함. (3/16)
```
- [x] repository의 branch 설정은?
gpg key를 요청하는 설정 없음.
경로 : [github - settings - branches](https://github.com/chaehwanli/DependencyToUml/settings/branches) - Branch protection rules
![image](https://github.com/user-attachments/assets/41f963ac-baf9-4c9b-b5ef-1375a1854669)

- [x] 왜 갑자기 GPG 키를 요구할까?
   - Git 설정 변경 (commit.gpgsign=true 설정됨)
   - GitHub/GitLab이 GPG 서명을 요구하는 정책을 강화
   - Git 설정 파일 (~/.gitconfig) 변경됨
   - Git 업데이트 후 기본 보안 정책 변경
   - 리모트 저장소 정책 변경 (Protected Branch 적용)
   ✅ 해결 방법 요약
   ✔ git config --global --unset commit.gpgsign로 해제
   ✔ 또는 GPG 키를 생성하고 git config --global user.signingkey ABCD1234 설정
   ✔ GitHub/GitLab의 보안 정책 확인 후 서명된 커밋으로 푸시

💡 현재 환경을 확인하고, 필요에 따라 GPG 서명 기능을 설정하거나 비활성화하면 문제를 해결할 수 있습니다. 🚀

# git config
``` bash
chaeh@DESKTOP-SHVOE9L MINGW64 ~
$ git config --list
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
http.sslbackend=openssl
http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
core.autocrlf=true
core.fscache=true
core.symlinks=false
pull.rebase=false
credential.helper=manager-core
credential.https://dev.azure.com.usehttppath=true
init.defaultbranch=master
core.editor="C:\Users\chaeh\AppData\Local\Programs\Microsoft VS Code\Code.exe" --wait
filter.lfs.required=true
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
user.name=chaehwanli
user.email=chaehwan.li@gmail.com
credential.helper=store

chaeh@DESKTOP-SHVOE9L MINGW64 ~
$ git config --global --list
core.editor="C:\Users\chaeh\AppData\Local\Programs\Microsoft VS Code\Code.exe" --wait
filter.lfs.required=true
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
user.name=chaehwanli
user.email=chaehwan.li@gmail.com
credential.helper=store
```

# GPG setup guide
[gpg setup guide](https://www.jetbrains.com/help/idea/2024.2/set-up-GPG-commit-signing.html?Set_up_GPG_commit_signing&keymap=Windows#set-up-gpg-keys)
gpg4win 설치하긴 했지만 문제 발생 안함. (03/16)