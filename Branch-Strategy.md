## Git-flow
<p align="center">
<img src="https://user-images.githubusercontent.com/87891581/172742582-95aa4be9-696c-44a5-b212-542958e7d3e0.png" width="750px" height="1000px"/>
</p>

- 브랜치는 `main`, `develop`, `feature`, `release`, `hotfix`로 구성된다.
- `main`과 `develop` 브랜치는 상시 존재하며, 필요한 경우 `feature`, `release`, `hotfix` 브랜치를 분기하여 사용한다.
- 브랜치명
  - `main`, `develop`, `release` : 브랜치 명과 동일
  - `hotfix` : `hotfix/작업할 내용(영어)`
  - `feature` : `type/작업할 내용(영어)`
    - ex) `feat/member-registration`, `chore/backend-setting`, 
    - [Git Convention - type 참고](https://github.com/great-sprout/PyeonSool/wiki/Commit-Convention#type)
- 브랜치 병합은 [Pull Request Convention](https://github.com/great-sprout/PyeonSool/wiki/Pull-Request-Convention)을 참고한다.
- 참고자료
  - [우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)
  - [Git branch 전략(Git-Flow, Github-Flow, Gitlab-Flow)](https://velog.io/@kw2577/Git-branch-%EC%A0%84%EB%9E%B5)
