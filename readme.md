# git bash로 터미널 연다
pwd: 현재 디렉토리
ls -a: .파일 다 볼 수 있음
rm -rf .git: 지우는 명령어

# git 가입
git config --global user.name user.name=joonmo
git config --global user.email user.email=joonmo95@gmail.com
$ git config -l (설정 잘 되었는지 확인) + q (나가려면 무조건 q 입력)  

# 초기 세팅(1번만)
$ git init
Initialized empty Git repository in C:/Users/JoonMoPark/Desktop/git_prac/.git/
$ ls -a (.git: 저장하려는 폴더 내 생성 확인)
./  ../  .git/  readme.md  test.py  //.git: 코드 변경점 추적하고 있음

# 저장하는 방법
$ git add test.py (지정/ 아니면 . 하면 전부: git add .)
$ git commit -m "first"
    [master (root-commit) 6792a29] first
    1 file changed, 1 insertion(+)
    create mode 100644 test.py

$ git status (현재 저장되었는지 확인)
    On branch master
    Untracked files:
    (use "git add <file>..." to include in what will be committed)
            readme.md

    nothing added to commit but untracked files present (use "git add" to track)

# 레포에 업로드
$ git remote add origin https://github.com/jmpark981/git_prac.git   (연결부위 만들기: 주소 -> origin이라고 하겠다)
$ git branch -M main         (브랜치 설정)
$ git push -u origin main    (실질적으로 추가하는 함수)

# 새로운 파일 추가 시
git add 파일 -> git commit -> git push만 하면 됨

# 저장 내역 확인
$ git log
    commit 6792a29659bda0dc998885efdc579282c21f9c3d (HEAD -> master)
    Author: joonmo <joonmo95@gmail.com>
    Date:   Mon Nov 30 21:37:22 2026 +0900

        first (커밋 메세지)

# 브랜치 만들기
$ git branch pjm    (새로운 브랜치 파기)
$ git branch
    * main  (현재 위치)
    pjm

$ git checkout pjm  (브랜치 변경)
Switched to branch 'pjm'

=>  git checkout -b pjm (브랜치 파기 + 변경 한 번에: 만들어져 있으면 에러남)

- pjm 브랜치에서 코드 작성 후 다시 main으로 넘어가면 작성한 코드 안 보임 (브랜치는 서로 독립적)

# 합치기(실무에서는 안 쓰임)
$ git checkout main (여기에 저장)
$ git merge pjm (합칠 브랜치 이름)
    Updating 8423851..ba64abf
    Fast-forward
    index.html | 3 ++-
    1 file changed, 2 insertions(+), 1 deletion(-)

# pull
$ git push origin pjm (pjm -> main으로 합침)
=>github 가서 pull request (코드 리뷰 후 merge)

$ git switch main (main에서 pjm 추가분 코드로 댕겨온다)
    Switched to branch 'main'
    Your branch is up to date with 'origin/main'.

$ git pull origin main
    remote: Enumerating objects: 1, done.
    remote: Counting objects: 100% (1/1), done.
    remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
    Unpacking objects: 100% (1/1), 888 bytes | 444.00 KiB/s, done.
    From https://github.com/jmpark981/git_prac
    * branch            main       -> FETCH_HEAD
    8423851..1c95b4b  main       -> origin/main
    Updating 8423851..1c95b4b
    Fast-forward
    index.html | 3 ++-
    1 file changed, 2 insertions(+), 1 deletion(-)

# pull (반대 케이스)
main -> pjm으로 땡겨올때 (합쳐진거)
$ git switch pjm 
$ git pull origin main  (그냥 메인에서 해당 브랜치로 땡겨오면 됨)
    From https://github.com/jmpark981/git_prac
    * branch            main       -> FETCH_HEAD
    Updating ba64abf..5c2baff
    Fast-forward
    example.html | 1 +
    1 file changed, 1 insertion(+)
    create mode 100644 example.html


# clone 
git clone https://github.com/jmpark981/git_prac.git . (여기서 . 이 있어야 현재 디렉토리에 복제됨)

# 충돌
$ git pull origin main  (여기서 노란색 충돌 경고 뜬다)
$ git config.pull.rebase false
$ git pull origin main