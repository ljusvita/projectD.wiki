# Git

## submodule track 이 이상할때 대처방법

### 수순
1. submodule 디렉토리의 `.git` 파일 삭제
2. `git rm -rf --cached {track 하고싶은 대상}`
3. 다시 git add/commit 

### 참고
- [How to track untracked content?](https://stackoverflow.com/questions/4161022/how-to-track-untracked-content)
- [[How to fix "modified content, untracked content" in git?]](https://stackoverflow.com/questions/50167969/how-to-fix-modified-content-untracked-content-in-git)