# Git 브랜치 전략은 무엇인가요?
- 브랜치 전략이란 **여러 개발자가 하나의 저장소(`원격 repository`)를 사용하는 환경에서 저장소를 효과적으로 활용**하기 위한 work-flow 입니다.
- 브랜치의 생성, 삭제, 병합 등 git의 유연한 구조를 활용해서, 각 개발자들의 혼란을 최대한 줄이며 다양한 방식으로 소스를 관리하는 역할을 합니다.
- 즉, **브랜치 생성에 규칙을 만들어서 협업을 유연하게 하는 방법론**을 말합니다.

<br/>

## 만일 브랜치 전략이 없으면 어떨까요?
- 브랜치 전략이 없을 때 단점은 `Git`을 사용한지 얼마 안됐던 개발자라면 모두 겪어본 상황들일 것입니다.
  - 🤔 어떤 브랜치가 최신 브랜치지?
  - 🤔 어떤 브랜치를 끌고와서 개발을 시작해야 하지?
  - 🤔 어디에 Push를 보내야 하지?   
  - 🤔 핫픽스를 해야하는데 어떤 브랜치를 기준으로 수정해야할까?
  - 🤔 배포 버전은 어떤 걸 골라야하지?
- 이런 상황을 최소화하기 위해 사용되는 것이 바로 **브랜치 전략**입니다.

<br/>

# Git-Flow 전략
![image](https://github.com/user-attachments/assets/cb216c6b-ae1e-4393-9326-c031e91aa712)
> 클라우드 서비스 본부는 Git-Flow 전략은 채택하여 사용하고 있습니다.


- 기본적인 가지의 이름은 아래의 5가지로 구분하곤 합니다.
- **feature > develop > release > hotfix > master**
- 5가지 중, **항시 유지되는 메인 브랜치 master, develop** 2가지와 **merge가 되면 사라지는 보조 브랜치 feature, release, hotfix** 3가지로 구성됩니다.

<br/>

## Git-Flow 브랜치 구조
![image](https://github.com/user-attachments/assets/ef998e68-883f-427e-925b-fd9e74c7b8b8)
- **master** : 라이브 서버에 제품으로 **출시**되는 브랜치
- **develop** : 다음 출시 버전을 대비하여 **개발**하는 브랜치
- **feature** : **추가 기능** 개발 브랜치. develop 브랜치에 들어간다.
- **release** : **다음 버전** 출시를 준비하는 브랜치. develop 브랜치를 release 브랜치로 옮긴 후 QA, 테스트를 진행하고 master 브랜치로 합친다.
- **hotfix** : master 브랜치에서 발생한 **버그를 수정**하는 브랜치

<br/>

### 메인 브랜치 (master branch & develop branch)
- 메인 브랜치는 **master 브랜치**와 **develop 브랜치** 두 종류를 말합니다.

![image](https://github.com/user-attachments/assets/19f53b4e-8949-4362-abc9-966bed3bbeee)

- master 브랜치는 **배포 가능한 상태**만 관리하는 브랜치
- develop 브랜치는 **다음에 배포할 것을 개발**하는 브랜치
- 즉 **develop 브랜치**는 통합 브랜치의 역할을 하며, ✨**평소에는 이 브랜치를 기반으로 개발을 진행**✨합니다.

<br/>

### 피처 브랜치(feature branch)
![image](https://github.com/user-attachments/assets/ae08a211-6a93-4941-9f68-83d0cfce179a)

- **가지가 뻗어나오는 곳** : develop
- **뻗어나갔던 가지가 다시 합쳐지는 곳** : develop
- **이름 설정**
  - `feature/` + [기능명], ✨**반드시 feature 브랜치명의 prefix는 `feature/`로 시작**해야합니다.
  - feature 브랜치명은 ✨**소문자를 사용**하여 작성합니다.
  - 단어별 구분을 위해 ✨**하이픈(`-`)을 사용**합니다. 언더스코어(`_`)를 섞지 않습니다.
  - 전혀 ✨ **의미를 알 수 없는 브랜치명은 사용하지 않습니다.**
  - 개발자 본인만 인지하고 있는 축약어라면 사용하지 않고, ✨**가능한 풀네임을 사용**합니다.
  - `master`, `develop`, `release-*`, `hotfix-*`와 같은 이름은 사용할 수 없습니다.

     _나쁜 예_
     ```java
     // 잘못된 prefix
     Feature/common-button-component

     // 대문자 사용
     feature/Common-Button-Component

     // 단어별 구분 X
     feature/commonbuttoncomponent

     // 언더 스코어 사용
     feature/common_button-component

     // 의미를 알 수 없음
     feature/branch-v1
     feature/temp

     // 축약 
     feature/tbl-compo
     ```  

       _좋은 예_
       ```java
       feature/common-button-component
       feature/table-component
      ```  
> 📌 **새로운 기능을 추가할 때 주로 사용하는 가지**입니다.  
  📌 **develop 브랜치에는 기존에 잘 작동하는 개발코드**가 담겨있으며, **보조 브랜치는 새로 변경될 개발코드를 분리하고 각각 보존하는 역할**을 합니다.  
  📌 즉, 보조 브랜치는 **기능을 다 완성할 때까지 유지하고, 다 완성되면 develop 브랜치로 merge 하고 결과가 좋지 못하면 버리는 방향**을 취합니다.  

<br/>

### 릴리즈 브랜치(release branch)
- **릴리즈 브랜치**는 **배포를 위한 최종적인 버그 수정** 등의 개발을 **수행**하는 브랜치를 말합니다.

![image](https://github.com/user-attachments/assets/b5ee1d59-c31f-45e2-bd71-60326fa3e7fe)


- **가지가 뻗어나오는 곳** : develop
- **뻗어나갔던 가지가 다시 합쳐지는 곳** : develop, master
- **이름 설정** : release-*
- 새로운 **제품을 배포**하고자 할 때 사용하는 가지입니다.
> 📌 develop 브랜치에 버전에 포함되는 기능이 merge 되었다면 QA를 위해 develop 브랜치에서부터 release 브랜치를 생성합니다.  
  📌 **배포가 가능한 상태가 되면 master 브랜치로 병합**시키고, **출시된 master 브랜치에 버전 태그(ex. v1.0, v0.2)를 추가**합니다.  
  📌 release 브랜치에서 기능을 점검하여 발견한 버그 수정 사항은 develop 브랜치에도 적용해줘야 합니다.  
  📌 그러므로 배포 완료 후 develop 브랜치에 대해서도 merge 작업을 수행해야 합니다.  

<br/>

### 핫픽스 브랜치(hotfix branch)
- **핫픽스 브랜치**는 **배포한 버전에서 긴급하게 수정**할 필요가 있을 때 master 브랜치에서 분리하는 브랜치를 말합니다.

![image](https://github.com/user-attachments/assets/6f9c8b88-abe5-4c9c-84a4-e7b4a320fa7b)

- **가지가 뻗어나오는 곳** : master
- **뻗어나갔던 가지가 다시 합쳐지는 곳** : develop, master
- **이름 설정** : hotfix-*
- 제품에서 버그가 발생했을 경우에는 처리를 위해 이 가지로 해당 정보들을 모아줍니다. 
- 버그에 대한 수정이 완료된 후에는 develop, master에 곧장 반영해주며 tag를 통해 관련 정보를 기록해둡니다.

> 📌 버그를 잡는 사람이 일하는 동안에도 다른 사람들은 develop 브랜치에서 하던 일을 계속 할 수 있습니다.  
  📌 이 때 만든 hotfix 브랜치에서의 변경 사항은 develop 브랜치에도 merge 하여 문제가 되는 부분을 처리해줘야 합니다.  
  📌 release 가지가 생성되어 관리되고 있는 상태라면 해당 가지 hotfix 정보를 병합시켜 다음번 배포 시 반영이 정상적으로 이루어질 수 있도록 해줍니다.  
  📌 hotfix는 보통 다급하게 버그를 고치기 위해 생성되는 가지이기 때문에 버그를 해결하면 보통 제거하는 **일회성** 가지입니다.

<br/>

## Git-Flow 흐름
- 위에서 설명한 기본 구조 5개 중 **가장 많이 사용되는 가지는 master와 develop**이 되며 정상적인 프로젝트를 진행하기 위해서는 둘 모두 운용해야합니다.
- 나머지 feature, release, hotfix 브랜치는 사용하지 않는다면 지우더라도 오류가 발생하지 않기 때문에 깔끔한 프로젝트 진행을 위해 master와 develop 브랜치에 merge되면 지워집니다.
  - 지워진 가지를 다시 활용해야 할 상황이 왔을 때 다시 만듭니다.
- **대부분의 작업은 develop에서 취합한다 생각**하면 되며 테스트를 통해 정말 확실하게 더 이상 변동사항이 없다 싶을 때 master로의 병합을 진행하게 됩니다.

<br/>

### 1. 신규 기능 개발
![image](https://github.com/user-attachments/assets/98d9ecbe-b152-4d63-bc1d-46632e410ed9)
1. 개발자는 **develop 브랜치**로부터 본인이 신규 개발할 기능을 위한 **feature 브랜치**를 생성합니다.
2. **feature 브랜치**에서 기능을 완성하면 **develop 브랜치**에 merge를 진행하게 됩니다.

<br/>

### 2. 라이브 서버로 배포
![image](https://github.com/user-attachments/assets/99826251-f575-4f55-9ed0-d51b6b8502fc)
1. feature 브랜치들이 모두 develop 브랜치에 merge 되었다면 QA를 위해 **release 브랜치**를 생성합니다.
2. release 브랜치를 통해 오류가 확인된다면 release 브랜치 내에서 수정을 진행합니다.
3. QA와 테스트를 모두 통과했다면, 배포를 위해 **release 브랜치**를 **master 브랜치** 쪽으로 merge 하며,
4. 만일 release 브랜치 내부에서 오류 수정이 진행되었을 경우 동기화를 위해 **develop 브랜치** 쪽에도 merge를 진행합니다.

<br/>

### 3. 배포 후 관리
![image](https://github.com/user-attachments/assets/5030e344-cb8f-4e23-a6b3-b514012d5b23)
1. 만일 배포된 라이브 서버(master)에서 버그가 발생한다면, **hotfix 브랜치**를 생성하여 버그 픽스를 진행합니다.
2. 그리고 종료된 버그 픽스를 **master**와 **develop** 양 쪽에 merge하여 동기화 시킵니다.

<br/>

# Git 브랜치 Naming 규칙
- 팀에서 작업할 때 일관된 `Git 브랜치 Naming 규칙`은 특정 브랜치에서 수행된 작업에 대한 명확성을 제공합니다.

<br/>

## 브랜치 목적에 따라 `Prefix` 지정
### 기능
- 새로운 **기능을 개발**할 때 사용한다.
- `Prefix`를 `feature/`로 지정한다.

_좋은 예_
```java
feature/login-page
```  

<br />

### 버그 수정
- 코드의 **버그를 수정**할 때 사용한다.
- `Prefix`를 `bugfix/`로 지정한다.

_좋은 예_
```java
bugfix/axios-config
```  

<br />

### 핫픽스 브랜치
- **배포한 버전에서 긴급하게 수정**할 필요가 있을 때 사용한다.
- `Prefix`를 `hotfix/`로 지정한다.

_좋은 예_
```java
hotfix/null-exception-handling
```  

<br />

### 릴리즈 브랜치
- 새로운 **제품을 배포**하고자 할 때 사용한다.
- `Prefix`를 `release/`로 지정한다.


_좋은 예_
```java
release/v1.0.1
```  

<br />

### 문서 브랜치
- 문서를 작성, 업데이트 또는 수정하는 데 사용한다.
- `Prefix`를 `docs/`로 지정한다.

_좋은 예_
```java
docs/git-flow
```  

<br />

## 브랜치명은 영어 소문자/숫자만 허용
- 브랜치명에는 영어 소문자와 숫자만을 사용한다. 
- 단어 사이의 구분을 위하여 하이픈(`-`)을 사용한다.
- 릴리즈 브랜치명인 경우 마침표(`.`)사용이 가능하다.
- 정규표현식 `[a-z0-9-.]`에 부합해야 한다.

_나쁜 예_
```java
// 대문자 사용
feature/Common-Button-Component

// 단어별 구분 X
feature/commonbuttoncomponent


// 언더 스코어 사용
feature/common_button-component
```  

_좋은 예_
```java
feature/common-button-component
release/v1.0.1
```

<br />

## 연속 하이픈 사용 금지
- 브랜치명에 연속해서 하이픈을 사용하지 않는다.

_나쁜 예_
```java
feature/custom---alert
```

_좋은 예_
```java
feature/custom-alert
```