git

git은 SCM 툴이라고 함. 
난 지금까지 SVN, PVCS를 사용해 봤음. 
그리고 앞으로 command을 통해 git을 사용할까 함. 

https://git-scm.com/ <-- 여기서 download 

![git-scm](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_001_download_01_site.png?raw=true)

# 설치
Git-2.14.1-64-bit.exe 를 설치했음. default로 설치했음. 
시작메뉴에 다음과 같이 나타남. 

![git-shortcut-menu](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_002_install_13.png?raw=true)

# GIT CONFIG
Git Bash 를 실행해서.. version, config 정보를 확인해 봄. 

```
git --version
git config --global user.name
git config --global user.email
git config --global core.autocrlf
git config --global color.ui
```

user.name과 같은 config 정보를 설정한다.

```
git --version
git config --global user.name "Jin"
git config --global user.email "user@poscocit.com"
git config --global core.autocrlf true
git config --global color.ui auto
```

![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_004_git_bash_01_config_01.png?raw=true)
