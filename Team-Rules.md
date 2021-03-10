# Branch Template
- Part + Subject number + Content number (이하 **pNum**으로 통칭)
    - ![ex](https://img.shields.io/badge/Ex\)-black) **1-1** / **1-1**

- taskcard가 없는 경우, temp로 브랜치를 생성합니다.
    - ![ex](https://img.shields.io/badge/Ex\)-black) **temp**

# Commit Rules
- **git commit -m "[pNum] info"** <br>
 Detail: Detail Text
    - ![ex](https://img.shields.io/badge/Ex\)-black)  <br>
git commit -m "[1-1] Update Login page leftSide

        Login.js를 통해 Login page의 leftSide를 구축. <br>
Login.css를 통해 leftSide 기초 CSS 설정.  <br>
a tag에 link 연결 주소가 들어가지 않음으로  <br>
esLint에서 error로 잡기에  <br>
a tag가 error로 잡히지 않도록  <br>
.eslintrc.js에 rules 추가"  <br>

- taskcard에 포함 되있지 않은 내용이면, [pNum]을 제외하고 기록합니다.
    - ![ex](https://img.shields.io/badge/Ex\)-black) **Add meta tag**

- 이슈 내용은 커밋 메세지를 미리 작성해 넣는 것을 원칙으로 합니다.
- info은 작업 내용에 대해 간단히 작성합니다. 이때, 첫 어휘는 동사원형으로 기록합니다.
- Detail은 한국어로 작성합니다.


### Commit에 사용하는 주요 메세지 동사

| 이름 |  내용  |  주의사항  |
|:--:|:--:|:--:|
|Install|모듈설치|  |
|Create|파일추가|  |
|Modify|기능수정|기존 코드에서 필요없는 내용을 삭제|
|Fix|버그수정|기존 코드에서 오탈자 수정|
|Update|기능 업데이트|기존 코드에서 기능 보완을 위해 코드 추가|
|Delete|파일 삭제| |
|Add|파일 생성| |
|Apply|css나 함수를 적용| |

# Pull Request Rules
- **[pNum] info** 
    - ![ex](https://img.shields.io/badge/Ex\)-black) [1-1] Update Login page leftSide

# Clean Code Rules
## 변수 이름 
- **Camel-case**
    - ![ex](https://img.shields.io/badge/Ex\)-black) clientLogin

## 파일 & 생성자 이름
- **Pascal-case**
    - ![ex](https://img.shields.io/badge/Ex\)-black) ClientSide

## Table 이름
- **Camel-case**
    - ![ex](https://img.shields.io/badge/Ex\)-black) userLikes

## 상수 관련 변수
- UPPERCASE

## ESLint
- no-console: error
- semi: [error, always]
- quotes: [error, double]
- jsx-a11y/anchor-is-valid: off
- @typescript-eslint/no-inferrable-types: off,

## Prettier
- parser: typescript,
- printWidth: 80,
- tabWidth: 2,
- semi: true,
- singleQuote: true,
- quoteProps: consistent,
- trailingComma: all,
- bracketSpacing: true,
- endOfLine: lf

## TypeScript
- target: ESNEXT,
- module: commonJs,
- moduleResolution: node,
- outDir: ./dist,
- rootDir: ./src

# Version Settings
- ![Node](https://img.shields.io/badge/Node-v15.10.0-black?logo=node.js)
- ![NPM](https://img.shields.io/badge/NPM-v7.5.3-black?logo=NPM)
- ![typescript](https://img.shields.io/badge/TypeScript-v4.1.5-black?logo=typescript)
- ![React](https://img.shields.io/badge/React-v16.8.6-black?logo=react)
- ![eslint](https://img.shields.io/badge/esLint-v7.19.0-black?logo=eslint)
- ![MySQL](https://img.shields.io/badge/MySQL-v8.0.23-black?logo=mysql)

# NPM Install
- npm install --legacy-peer-deps (react-scroll과 use-state-with-callback의 버젼이 현재 react 버전이 맞지 않아 다음과 같은 방법으로 설치 부탁드립니다)
