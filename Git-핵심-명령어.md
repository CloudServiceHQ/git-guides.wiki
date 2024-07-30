# Git 핵심 명령어 
* 자주 사용하는 Git 명령어를 정리합니다.

<br/>

## git 초기 설정
```bash
🔰 # 현재 위치에서 지역 저장소를 생성
$ git init

🔰 # 깃 환경에서 사용자 이름을 [사용자명]으로 지정
$ git config --global user.name "[사용자명]"

🔰 # 깃 환경에서 사용자 이메일을 [사용자이메일명]으로 지정
$ git config --global user.email "[사용자이메일명]"
```

<br/>

## git 스테이징
```bash
🔰 # [파일명.확장자명]을 스테이지에 올림
$ git add [파일명.확장자명]

🔰 # 상태를 확인
$ git status

🔰 # 파일 add 취소
$ git restore --staged 파일명

🔰 # 전체 add 취소
$ git reset HEAD
```

<br/>

## git 커밋
```bash
🔰 # 커밋 메시지 [메시지명]을 붙여 커밋
$ git commit -m "[메시지명]"
$ git commit -am "[메시지명]" # 스테이징과 커밋을 동시에 진행


🔰 # 최근 순서대로 커밋을 취소
$ git reset HEAD^ # 현재 HEAD의 이전 커밋으로 되돌리기
$ git reset HEAD~n # 현재로 부터 n 번째 이전 커밋으로 되돌리기


🔰 # 롤백할 커밋을 지정
$ git reset [커밋 해시]

# - reset의 3가지 옵션
$ git reset --soft [커밋ID]  # head 만 바뀜
$ git reset --mixed [커밋ID] # staging 도 그 때로 바뀜
$ git reset --hard [커밋ID] # working디렉토리/staging 모두 그 때로 바꿈 


🔰 # 커밋을 삭제하지않고 이전 커밋을 새로 복사 추가하는 식으로 롤백
$ git revert [커밋 해시] # 해당 커밋 이전상태로 되돌린다라는 명령


🔰 # 커밋 수정하는 법
# ... 파일 수정 한 뒤
$ git add .
$ git commit --amend # 최신 커밋 수정
```

<br/>

## git 이력 확인
```bash
🔰 # 커밋 내역 확인
$ git log           # 전체 이력을 보여준다.
$ git shortlog     
$ git log --oneline # 커밋과 커밋 메시지를 조회

$ git log -p        # 이력을 보여줄 때, 변경된 데이터도 보여준다.
$ git log [filename] # 특정 파일에 대한 이력을 보여준다.
$ git log -p [filename] # 특정 파일의 이력과 변경된 데이터를 보여준다.

$ git log --stat    # 커밋마다 파일의 추가/삭제된 통계데이터를 보여줌
$ git log --graph   # 브랜치 분기 및 병합내용을 아스키 그래프로 보여줌


🔰 # 특정 커밋 내역 확인
$ git show [커밋 id]


🔰 # 최근 버전과 작업 폴더의 수정 파일 사이의 차이를 출력
$ git diff               # modified 상태의 file과 마지막 commit 비교
$ git diff --staged      # staged 상태의 file과 마지막 commit 비교
$ git diff --color-words # 변경사항을 color 풀하게 비교
$ git diff [브랜치이름]    # 현재브랜치와 선택된 브랜치와 차이점 비교
$ git diff [이전커밋 id] [이후커밋 id] # 커밋 비교
```
| git log 명령어 예시             | 설명                                                                |
| ----------------- | ------------------------------------------------------------------ |
| git log | HEAD와 관련된 commit들이 자세하게 나옴 |
| git log --oneline | 간단히 commit 해시와 제목만 보고 싶을 때 |
| git log --oneline --graph --decorate  | HEAD와 관련된 commit들을 조금 더 자세히 보고 싶을 때 |
| git log --oneline --graph --all --decorate | 모든 branch들을 보고 싶을 때 사용하는 명령어|
| git log --oneline -n7 | 내 branch의 최신 commit을 7개만 보고 싶을 때 사용|

