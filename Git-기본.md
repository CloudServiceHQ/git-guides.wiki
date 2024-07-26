# Git 기본
* 본격적으로 Git을 사용하기 전 **필수로 알아야 하는 Git의 기본**입니다.

<br/>

## Git 작동 구조
<p align="center">
  <img src = "https://github.com/user-attachments/assets/7ebce074-daf4-478a-82f6-bb55df43b497">
</p>

### Git 기본 용어
> Git 작동 구조를 알기 전 Git 기본 용어를 먼저 알아야합니다.

<br/>

#### Repository
* `스테이지`에서 대기하고 있던 파일들을 버전으로 만들어 저장하는 곳입니다.
* `Git`은 **원격 저장소**와 **로컬 저장소** 두 종류의 저장소를 제공합니다.

#### 원격 저장소 (Remote Repository)
* 파일이 원격 저장소 전용 서버에서 관리되며 **여러 사람이 함께 공유하기 위한 저장소**입니다.
* 프로젝트 상황에 따라서 원격 저장소가 `Github`, `Gitlab`, `Bitbucket` 등이 될 수 있습니다.

#### 로컬 저장소 (Local Repository)
* 내 PC에 파일이 저장되는 **개인 전용 저장소**입니다.
* 로컬 저장소는 내가 원하는 디렉터리에 아예 저장소를 새로 만들 수 있습니다.
* 이미 만들어져 있는 원격 저장소를 로컬 저장소로 복사해 올 수 있습니다.
  * 이 작업을 개발자들은 `git clone 받는다` 라고도 부릅니다.
<br/>

![image](https://github.com/user-attachments/assets/4067262a-1a96-4ada-aee5-4d5ee8b017ba)
* `스테이지` 내용은 `.git/index` 파일에 저장되고, `저장소`의 내용은 `.git/HEAD` 파일에 저장됩니다.

#### Working Tree (Working Directory)
* 저장소를 어느 한 시점을 바라보는 **작업자의 현재 시점**입니다.
* 파일 수정, 저장 등의 작업을 하는 디렉터리로, `작업 디렉터리(working directory)`라고 합니다.
