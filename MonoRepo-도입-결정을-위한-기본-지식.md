# MonoRepo 도입 결정을 위한 기본 지식
이 문서는 MonoRepo가 무엇이고 왜 적용하는지 결정하기 위한 기본 지식을 다룬다.
또한, NodeJS MonoRepo 관리 툴인 lerna와 yarn workspace 기본을 다루고 각각 도입 여부를 고민한다.

## MultiRepo의 특징
### 장점
1. 개별의 접근 권한: 패키지별로 저장소가 분리되어 있기 때문에 접근 Authentication 을 개별로 정할 수 있다.
2. 빠른 CI 속도: 하나의 저장소는 비교적 작은 소스 코드로 이루어졌기 때문에 CI 처리 속도가 빠르다.
3. 패키지의 명확한 분리: 각 패키지들은 다른 패키지와 연관 관계가 없기 때문에 공통 코드간의 충돌이 없다.

### 단점
1. 중복된 설정: 공통 설정이 바뀌거나 설치할 것이 있으면 모든 저장소들을 뒤지면서 바꾸어야 한다.
2. 불편한 이슈 트래킹: 저장소들이 분리되기 때문에 패키지 A의 이슈를 분석하기 위해서 다른 패키지들의 저장소를 뒤져가며 트래킹을 해야한다.
3. 어려운 모듈 버전 관리: 패키지간 같은 버전의 같은 모듈을 사용하는 것을 고려해 Dependency 그래프를 관리해야 하며 잘못하면 모듈 버전 간의 충돌이 발생하라 수 있다.


## MonoRepo
### 장점
1. 코드 공유: MultiRepo 는 각 config 파일들을 Ctrl+C, Ctrl+V 를 해야 하지만 MonoRepo 는 환경 구성과 모듈을 재사용할 수 있게 도와준다.
2. 통합적인 CI: 한 명령어로 여러 패키지들의 스크립트를 실행시키면서 build, test, deploy 할 수 있음
3. 분산된 이슈의 통합: 하나의 큰 어플리케이션의 이슈를 하나의 저장소로 처리하기 때문에 여러 저장소에 이슈를 올리면서 논의가 분산되는 것을 막는다.
4. 버전 관리: 각 패키지들은 MultiRepo 처럼 각각의 모듈로 관리되기 때문에 버전 관리하라 수 있다.
5. 수월환 모듈 의존성 관리: 모든 패키지들의 의존 관계가 하나의 저장소에 이루어지기 때문에 lerna, yarn workspace를 사용해 관리를 더 수월하게 할 수 있다.

### 단점
1. 저장소의 거대화: 분산된 리소스를 하나의 저장소에서 관리하기 때문에 규모가 커진다.
2. 느려지는 CI 처리 속도: 통합적으로 쉽게 CI를 실행할 수 있지만 하나의 저장소에서 CI가 이루어지기 때문에 처리 속도가 보다 느리다.

### 사용하면 좋을 때
1. 서로 다른 패키지들 간의 연관 관계가 있는 경우
2. 1번을 만족하면서 패키지들의 형태와 목적이 유사한 경우

## lerna와 yarn workspace을 같이 사용하는 이유
- lerna는 모노레포로 구성된 프로젝트 전체를 관리(yarn workspace가 담당하는 의존성 관리 역할도 포함됨)
- yarn은 프로젝트들간의 의존성을 관리
    - lerna가 가지고 있는 패키지 별 병행적인 스크립트 실행, 배포 등의 기능이 없기 때문에 같이 사용하게 된다.

### lerna가 의존성 관리를 할 수 있지만 왜 yarn workspace를 같이 쓰기도 할까?
- 알아보기론 의존성 관리측면에서 yarn workspace가 lerna보다 잘 관리(lerna가 좀 더 불안정)하기 때문이라고 한다.
    - `lerna bootstrap --hoist`
        - lerna로 모노레포의 패키지들간의 의존성을 연결하고 공통된 의존성을 root에서 설치하고 관리하게 해준다.
        - 하지만 리액트로 만들어진 프로젝트에선 리액트 모듈을 중복해서 불러와 에러가 발생하는 등의 이슈가 있다.(lerna의 패키지 의존성 관리가 조금 부족하기 때문)
- 결과적인 측면의 차이로, lerna의 의존성 기능을 사용하면 각 패키지 저마다의 의존성 트리 package.lock.json 를 가지고 있다.
    - 하지만 yarn workspace를 사용하면 package.lock.json 은 루트만 가지고 있게 된다.

**정리를 하자면, lerna만 사용했을 때의 불편한 점을 모르겠지만 Native 기능인 yarn workspace가 툴인 lerna 보다 의존성 관리 측면에서 내부에서 효율적으로 관리를 해서 사용하는 것 같다.**

## Lerna
- 두개의 모드 지원
    - independent: 패키지별로 독립적인 버전으로 관리하는 경우
        - lerna pulish 하는 경우 변경된 패키지만 새 버전으로 업데이트 한다.
        - 각 버전은 패키지들 마다의 package.json 에 명시된다.
    - fixed: 모든 패키지가 하나의 버전으로 통합적으로 관리하는 경우
        - 버전은 루트에서 관리하며 lerna pulish 로 새 버전 업데이트를 한다.
        - 하지만 하나의 패키지가 수정되어도 모든 패키지를 새로운 버전으로 등록된다.
- Hoisting: 패키지들이 사용하는 node_modules를 최적화해 중복되는 모듈들을 최상위 경로로 재구성해준다.
    - 공통 종속으로 루트에서만 설치되며 패키지들은 설치되지 않는다.

### 설정
```json=
{
  "version": "independent",
  "npmClient": "yarn",
  "useWorkspaces": true,
  "workspaces": [
    "packages/*"
  ],
  "packages": [
    "packages/*"
  ],
  "private": true
}
```
- workspaces: yarn workspace에 어떤 패키지가 담길 것인지 정해주며 보통 lerna.json의 packages의 경로와 일치시킨다.
- private: true => Root가 NPM Repository로 배포되는 것을 막아준다.
- 패키지의 package.json name 속성은 `yarn workspace 패키지name start` 처럼 패키지의 스크립트 실행할 때 접근명이 된다.

### 명령어
- `lerna add`: Root 경로에 패키지를 설치하면서 각 패키지들에 의존 관계를 설정한다.
    - `lerna add module --scope=패키지name`: 패키지에만 설치한다.
        - `--scope` 옵션이 없는 경우 모든 패키지에 설치된다.
    - `lerna add 패키지name2 --scope=패키지name1`: 패키지name1을 패키지name2에 의존시킨다.
    - 모든 패키지가 공통으로 사용할 모듈은 이것보다 yarn workspace를 사용하는 것이 좋다.
    - 로컬 패키지간의 의존 관계는 lerna를 사용한다.
- `lerna bootstrap`: 각 패키지에 npm install 으로 모듈들을 설치하면서 중복된 모듈들을 정리해준다.
    - `--hoist` 옵션을 주면 root에만 모듈이 설치된다.
- `lerna publish`: 모든 패키지들을 대상으로 한 번의 명령으로 배포를 진행한다.
- `lerna run script명령 --scope=패키지name`: 패키지의 스크립트를 실행
- `lerna run script명령 --parallel`: 패키지들의 동일한 명의 스크립트 명령을 동시에 실행한다.
    - `--scope` 옵션으로 실행시킬 패키지를 필터할 수 있다.
- `lerna clean`: 루트를 제외한 모든 패키지들의 node_modules 폴더를 삭제한다.


## yarn workspace
- 패키지 별로 버전 관리하고 배포하는 기능을 갖고 있지 않아 lerna와 같이 사용되기도 함
- lerna는 패키지별 버전 관리, 패키지별 배포, npm scripts(전체 패키지 실행, 특정 패키지만 실행)을 위해 사용
- yarn workspace는 패키지 간 의존성 설치와 관리(symlink)를 위해 사용(MonoRepo의 Workflow를 용이하게 만든다.)
- 패키지별 배포가 필요 없고 의존성 관리만 하고 싶으면 yarn workspace 만 사용해도 됨
```json=
// root의 package.json
{
    "private": true,
    "workspaces": [
        "packages/*"
    ]
}
```
- hoist 를 지원하지 않는 라이브러리의 경우, nohoist 속성에 라이브러리명을 입력해 디폴트 옵션을 꺼줘야 한다.
```json=
{
    "workspaces": {
        "packages": ["packages/*"],
        "nohoist": [
            "**/react-native"
        ]
    }
}
```
- react-native는 루트에 설치되지 않고 패키지에 설치된다.

### 명령어
- `yarn`: `lerna bootstrap --hoist` 처럼 각 패키지들의 모듈을 루트에 설치하고 서로 의존하는 로컬 패키지들은 심볼릭 링크를 통해 연결된다.
- `yarn workspace package-name add typescript -D`: 패키지에 typescript 모듈을 설치하며 루트는 패키지의 typescript 모듈과 연결된다.
    - `-W` (--ignore-worksapce-root-check)옵션을 추가되면 모듈은 루트에 설치되고 패키지가 설치된 루트의 것을 의존하게 된다.
        - yarn workspace를 사용하는 경우 root에 모듈을 설치하는 경우 해당 옵션을 지정해야 한다.
        - `yarn add eslint -D --(ignore-workspace-root-check|W)`
    - `yarn workspace package-name1 add package-name2@version` 처럼 모듈 간의 의존성을 주입할 땐 의존할 패키지 이름에 버전을 입력해야 한다.
- `yarn workspace 패키지name script명령`: 패키지의 스크립트를 실행

## yarn 및 yarn workspace 가 필요할까?
MSA 구조를 위한 통합적인 CI, 스크립트 실행을 위해 lerna를 도입하기로 결정했다.
하지만 yarn workspace 를 도입할 필요가 있을까?
lerna 를 도입하면 yarn workspace 의 기능을 전부 커버할 수 있는데 yarn workspace 도입이 필요할까?
<img src="https://user-images.githubusercontent.com/40534721/109929983-73bf6480-7d0a-11eb-8eb8-60b7dceafa2d.png" alt="" width="50%">

- npm 대신 yarn 을 사용하는 경우: 노드 모듈 관리 시 npm 보다 yarn이 빠르기 때문에 yarn 을 사용하기도 하는데, 기존에 yarn 을 사용하면 yarn workspace를 도입하는게 나쁘지 않다는 것 같다.
- 즉 성능 차이 때문에 yarn workspace를 사용하는 것 같다.

**이번 프로젝트 도입에는 lerna 만 도입하기로 함. 왜냐하면 yarn workspace 없이 lerna 를 사용할 때 기능적으로 부족함이 없고 yarn workspace 없이 사용할 때의 불편한 것을 느낄 때 도입하는 것이 좋다고 판단**


## Reference
- [yarn workspace와 Lerna.js로 모노레포 만들기](https://simsimjae.tistory.com/384)
- [Lerna를 활용한 Mono-Repo 구축 완벽 가이드 - 개념 정리](https://kdydesign.github.io/2020/08/25/mono-repo-lerna/)
- [Lerna를 활용한 Mono-Repo 구축 완벽 가이드 - 예제를 통한 완벽 파악](https://kdydesign.github.io/2020/08/27/mono-repo-lerna-example/)
- [갓성동님의 마리트 프론트 MSA 전환기 - yarn workspace 사용](https://medium.com/myrealtrip-product/monorepo%EB%A1%9C-%EB%8C%80%EA%B7%9C%EB%AA%A8-react-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0-d12b65340306)
- [Why Lerna and Yarn Workspaces is a Perfect Match for Building Mono-Repos – A Close Look at Features and Performance](https://doppelmutzi.github.io/monorepo-lerna-yarn-workspaces/)
- [Monorepos in the Wild - MonoRepo의 장점과 단점](https://medium.com/@maoberlehner/monorepos-in-the-wild-33c6eb246cb9)
- [lerna 공식 문서](https://github.com/lerna/lerna#about)