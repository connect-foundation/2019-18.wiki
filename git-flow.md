# git flow





Main repo: [connect-foundation](https://github.com/connect-foundation?type=source)

Origin repo: Main repo를 자기 계정으로 fork한 repo

------

Main repo를 Origin repo로 fork 

Origin repo를 로컬로 clone

- develop branch만 가져옴 (Main repo  에 deveop branch 가 있다고 가정)

```shell
git clone <Origin repo 주소> -b develop --single-branch
```

로컬에서 upstream 추가

```shell
# in develop branch
git remote add upstream <Main repo 주소>
```

upstream add 된거 확인하기

```shell
# in develop branch
git remote -v
```

------

로컬에서 `feature/login` 브랜치 생성

```shell
# in develop branch
git branch feat/login
git checkout feat/login
or
git checkout -b feat/login
```

feature/login` 브랜치에서 기능 개발 후 Origin repo의  ` feature/login` 에 push

```shell
#  in feature/login branch
git add .
git commit
git push origin feature/login
```

`develop` 으로 checkout 후 머지

```shell
# in feature/login branch
git checkout develop
# in develop branch
git merge feature/login
```

Origin의 `develop`에서 Main의 `develop` 로  PR 날림

------

만약 내 PR이 `conflict` 났다면, Origin 의 `develop` 에서 Main repo 의 최신상태를 pull해야함

```shell
# in develop branch
git pull upstream develop
```

conflict를 해결후

```shell
# in develop branch
git status
git add .
git commit
# 자동으로 merge message 생성해줌
git push origin develop
```

------

존재하는 모든  PR이 머지된 후 최신소스를 받고 개발을 시작하고 싶다면

```shell
# in develop branch
git checkout -b upstream-develop
# in upstream-develop branch
git pull --rebase upstream develop
git checkout develop
# in develop branch
git reabse upstream-develop

git checkout -b featrue/jmj/uploadimage
# in feature/jmj/uploadimage
개발 시작.
```