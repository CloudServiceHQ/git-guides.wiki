# Git 커밋 메시지 컨벤션
* **Git 커밋 메시지 컨벤션**(Git Commit Message Convention)이란 프로젝트 참여자들이 일관된 형식의 커밋 메시지를 작성하기 위한 규칙을 말합니다.
* 간단히 줄여서 **Git 커밋 컨벤션**이라고도 합니다.

<br/>

# Git 커밋 메시지 컨벤션을 왜 지켜야 하나요?
- Git 커밋 메시지 컨벤션을 지키는 것은 프로젝트 관리와 협업에 있어서 아주 중요한 부분입니다.
- 정해진 규칙에 따라 커밋 메시지를 기재함으로써 개발자들이 서로의 작업을 이해하고 효율적으로 대처할 수 있는 프로젝트 환경을 만들 수 있습니다.

<br/>

## 👨‍👩‍👦‍👦 가독성 및 커뮤니케이션 효율성 제고
- 일관된 커밋 메시지의 형태를 유지하면 가독성을 높일 수 있습니다.
- 이에 따라 다른 개발자들의 작업 내역이나 변경 사항을 쉽게 파악할 수 있게 됩니다.
- 또한 코드 리뷰 및 버그 수정 과정에서 불필요한 의사소통 과정을 간소화하여, 프로젝트 관리에 들어가는 시간도 줄일 수 있습니다.

<br/>

## 📈 변경 이력 추적 및 문제 해결 속도 향상
- Git 커밋 컨벤션을 지키면 일관된 커밋 메시지를 통해 소스 변경 이력을 효율적으로 추적할 수 있습니다.
- 이를 통해 문제 발생 시 더 빠르게 원인을 찾아 수정할 수 있으며, 전반적인 프로젝트 안정성을 높일 수 있습니다.

<br/>

# 📌 Git 커밋 메시지 템플릿
> 클라우드 서비스 본부에서 사용하고 있는 커밋 메시지 템플릿입니다.
```
# 제목은 최대 50글자까지 아래에 작성: ex) Feat: Add Key mapping

# 본문은 아래에 작성

# 꼬릿말은 아래에 작성: ex) Resolves: Github issue #23

# --- COMMIT END ---
#   <제목>
#   제목 첫 글자를 대문자로
#   제목은 명령문으로
#   제목 끝에 마침표(.) 금지
#   제목과 본문을 한 줄 띄워 분리하기
# ------------------
#   <본문>
#   <타입> 리스트
#   Feat        : 기능 (새로운 기능)
#   Fix         : 버그 (버그 수정)
#   Refactor    : 리팩토링
#   Design      : CSS 등 사용자 UI 디자인 변경
#   Comment     : 필요한 주석 추가 및 변경
#   Style       : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   Docs        : 문서 수정 (문서 추가, 수정, 삭제, README)
#   Test        : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   Chore       : 기타 변경사항 (빌드 스크립트 수정, assets, 패키지 매니저 등)
#   Init        : 초기 생성
#   Rename      : 파일 혹은 폴더명을 수정하거나 옮기는 작업만 한 경우
#   Remove      : 파일을 삭제하는 작업만 수행한 경우

#   본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
#   본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
# ------------------
#   <꼬리말>
#   필수가 아닌 optional
#   <타입> 리스트
#   Fixes        :이슈 수정중 (아직 해결되지 않은 경우)
#   Resolves     : 이슈 해결했을 때 사용
#   Ref          : 참고할 이슈가 있을 때 사용
#   Related to   : 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
#   ex) Fixes: #47 Related to: #32, #21
```


<br/>

## `Git config`에 글로벌 커밋 템플릿 적용 방법
> 하위 설명은 `IntelliJ` IDE로 설명하였으나 `VSCode` IDE도 설정 방법이 동일합니다.
### 1. `.git` 폴더가 있는 위치에 `.gitmessage.txt` 파일 생성
- ✨ **반드시 `.gitmessage.txt` 이름으로 생성**해야 합니다.
- 위에 있는 Git 커밋 메시지 템플릿을 복사하여 붙여넣습니다.

![image](https://github.com/user-attachments/assets/338092c2-59f4-4e4b-8adf-b736d6ec47ba)

<br/>

### 2. 커밋 메시지 템플릿 설정
- 아래 명령어를 터미널에 입력합니다.

```bash
git config --global commit.template .gitmessage.txt
```

- 올바르게 설정이 완료되었다면 아래 명령어를 터미널에 입력했을 때 지정한 파일이 `vi`로 나옵니다.

```bash
git commit
```

![image](https://github.com/user-attachments/assets/6a2a2d8d-483a-4ac1-a593-0ed9926be9e2)

- 아래 명령어를 입력하여 `vi`를 빠져나갑니다.

```bash
:q!
```

<br/> 

## ✔ **IntelliJ** Git 커밋 템플릿 적용 방법
> IntelliJ에서 Git 커밋 템플릿을 적용하는 순서는 아래와 같습니다.

### 1. `Git config`에 글로벌 커밋 템플릿 적용
#### 1.1. [`Git config` 글로벌 커밋 템플릿 적용 방법](https://github.com/CloudServiceHQ/git-guides/wiki/Git-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%BB%A8%EB%B2%A4%EC%85%98/_edit#git-config%EC%97%90-%EA%B8%80%EB%A1%9C%EB%B2%8C-%EC%BB%A4%EB%B0%8B-%ED%85%9C%ED%94%8C%EB%A6%BF-%EC%A0%81%EC%9A%A9-%EB%B0%A9%EB%B2%95) 
> Wiki 문서를 참고하여 글로벌 커밋 템플릿을 적용합니다.

### 2. `Commit Message Template` 플러그인 설치 및 적용
![image](https://github.com/user-attachments/assets/2853da55-f6b4-4600-8854-ed651ae98dda)
#### 2.1. File > Settings 검색창에 `plugins` 입력
#### 2.2. Plugins 검색창에 `Commit Message Template` 입력
#### 2.3. 가장 최상단에 검색된 플러그인 Install 후 Apply 적용

<br />

### 3. `.gitmessage.txt` 템플릿 파일 적용
![image](https://github.com/user-attachments/assets/c5f40ee1-da12-4f7c-a088-07213d26f464)
#### 3.1. File > Settings 검색창에 `Commit Message Template` 입력
#### 3.2. Tools > Commit Message Template에서 `Load Template File` 버튼 클릭
#### 3.3. 우측 폴더 아이콘을 클릭하여 `.gitmessage.txt` 파일이 있는 경로 찾기
#### 3.4. OK 버튼 클릭 후 Apply 적용

<br />

### 4. 결과 확인
![image](https://github.com/user-attachments/assets/a306b7b6-79b9-4c1f-92a9-354bd20cb80b)
#### 4.1. IntelliJ 재시작
#### 4.2. IntelliJ에서 커밋 시 템플릿 적용 결과 확인

<br />

## ✔ **VSCode** Git 커밋 템플릿 적용 방법
> VSCode에서 Git 커밋 템플릿을 적용하는 순서는 아래와 같습니다.

### 1. `Git config`에 글로벌 커밋 템플릿 적용
#### 1.1. [`Git config` 글로벌 커밋 템플릿 적용 방법](https://github.com/CloudServiceHQ/git-guides/wiki/Git-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%BB%A8%EB%B2%A4%EC%85%98/_edit#git-config%EC%97%90-%EA%B8%80%EB%A1%9C%EB%B2%8C-%EC%BB%A4%EB%B0%8B-%ED%85%9C%ED%94%8C%EB%A6%BF-%EC%A0%81%EC%9A%A9-%EB%B0%A9%EB%B2%95) 
> Wiki 문서를 참고하여 글로벌 커밋 템플릿을 적용합니다.

<br />

