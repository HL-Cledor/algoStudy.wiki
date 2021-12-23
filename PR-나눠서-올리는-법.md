0. 자신의 repository에서 fetch and merge 되었는지 확인

1. main branch로 checkout 및 pull (최신 내용 반영)

    `git checkout main`

    `git pull`


2. PR로 올릴 내용이 반영 될 branch 생성

    `git branch -m "BranchName"`

3. 변경 내용을 commit 및 push, PR 생성

    `git commit`

    `git push origin BranchName`

4. 다른 PR을 만들 경우, 1(또는 0)으로 돌아가서 시작
    - 이걸 안하고, 3의 commit이 들어가있는 branch에서 신규 Branch를 만드니
      이전 commit이 자꾸 섞여들어가는 것임.