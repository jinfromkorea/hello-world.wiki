`git`은 SCM 툴이라고 함. 
> 지금까지 SVN, PVCS, CVS 를 사용해 봤음. 

github(https://github.com) 에서만 작업할 수는 없고.
local 에서 작업해서 github에 올려야 할듯함. 

저장소에 대한 것은 'http://ndpsoftware.com/git-cheatsheet.html' 을 참고해서 구분
* workspace
* local repository
* upstream repository

***

https://git-scm.com/ <-- 여기서 download 

![git-scm](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_001_download_01_site.png?raw=true)


# 설치
**Git-2.14.1-64-bit.exe** 를 설치했음. default로 설치했음. 

시작메뉴에 다음과 같이 나타남. `Git Bash`와 `Git Gui`를 사용하면 됨. 

![git-shortcut-menu](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_002_install_13.png?raw=true)

## git config
`Git Bash` 를 실행해서.. version, config 정보를 확인해 봄. 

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

## Git Gui 를 사용해서 upstream repository에서 소스 가져오기

1. `Git Gui`를 실행해서 `Clone Existing Repository` 를 클릭한다.
> ![clone existing repository](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_01.png?raw=true)

2. `Source Location` 과 `Target Directory` 를 입력한다. 
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_02.png?raw=true)
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_04.png?raw=true)
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_06.png?raw=true)

## `Git Gui`를 사용해서 upstream repository에서 소스 올리기
1. `Git Gui`를 실행해서 `Open Recent Repository`에 나타난 것을 클릭한다.
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_10.png?raw=true)

2. workspace의 변경사항이 `Unstaged Changes` 영역에 나타난다.
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_01_clone_10.png?raw=true)

3. `Staged Changed` 버튼을 클릭하면, `Staged Changes` 영역에 반영된다.
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_03_open_04.png?raw=true)

4. `Commit Message` 영역을 작성하고, `Commit` 버튼을 클릭해서 local repository에 반영한다. 
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_03_open_05.png?raw=true)

5. `Push` 버튼을 클릭해서, upstream repository에 반영한다. https://github.com 의 username과 password가 필요하다.
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_03_open_10.png?raw=true)
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_03_open_11.png?raw=true)
> ![git-bash](https://github.com/jinfromkorea/hello-world/blob/master/docs/git_005_git_gui_03_open_13.png?raw=true)
