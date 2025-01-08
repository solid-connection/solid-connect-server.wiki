# 개요

api 문서에 수정사항이 있을 때 PR을 작성하는 방법을 정리한 글입니다. <br>
기본적으로 자바 코드에 변경사항이 있을 때 PR하는 방법과 동일한데요, bruno는 git UI를 사용하려면 유료 결제를 해야해서.. 💸  <br>
인텔리제이에서 git UI로 편하게 하셨더라면 어려움을 겪으실 수 있을 것 같아 정리해봅니다.  <br> <br>

⚠️ 주의 ⚠️
- [api-docs](https://github.com/solid-connection/api-docs) 레포지토리를 로컬에 클론했다는 가정하에 작성했습니다.
- git CLI를 기준으로 작성했습니다만, 다른 git 툴로도 동일하게 동작합니다.

 <br>

# 튜토리얼

## 0. 최신 내용 반영
```bash
# 원격 저장소 확인 : api-docs 레포지토리 주소가 등록되어있어야 함
git remote -v

# 최신 내용 반영
git fetch origin
git pull origin
```

 <br>

## 1. 새로운 브랜치 생성, 체크아웃
```bash
# git checkout -b 는 새로운 브랜치를 생성하고, 전환하는 명령어
git checkout -b {새로운 브랜치 이름}
```

 <br>

## 2. api 수정
bruno에서 수정해도 되고, bruno 코드 자체를 수정해도 됩니다.
개인적으로 bruno에서 수정하는게 실수를 더 적게 한다 생각해서 이 방법을 추천합니다😊
![image](https://github.com/user-attachments/assets/fddaf2af-8374-4180-a211-92821db8590d)

 <br>

## 3. 커밋
```bash
git commit -m "커밋 메세지"
```

 <br>

## 4. 푸쉬
```bash
git push {원격저장소 이름} {브랜치 이름}
```
