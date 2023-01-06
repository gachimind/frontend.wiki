
<br>

## Common

- 불필요한 코드 주석처리는 커밋하지 않기

- 읽는 사람 생각하며 코드 작성하기

<br>

## 주석으로 소통해요

- `TODO` 주석을 활용해 나중에 반드시 해야할 일을 명시  `// TODO: 추후 회원 인증 상태를 반영하여 인증된 사용자만 접근할 수 있게 하는 처리 필요`

- `FIXME` 주석을 활용해 반드시 고쳐져야 하는 부분(버그같은)을 명시 `// FIXME: typescript 무시하여 임시로 작성한 부분 수정 필요`

- `XXX` 주석을 활용해 내가 느끼기에 위험한 코드를 공유 `// XXX: 해당 부분 무한 렌더링 가능성이 있을 수 있음`

<br>

## 변수명

- camelCase

- 상수: SNAKE_CASE_RO_JAK_SUNG

- boolean: `is` + `대상` + `상태` => `isUploadSuccess`

- 변수의 이름이 의도를 잘 드러내나 고민해볼 것

<br>

## 함수명

- camelCase

- 동사로 시작할 것.

- 함수 이름이 본인의 책임을 잘 대표하는지 고민해볼 것

- 함수 하나가 너무 많은 책임을 가지고 있지는 않은지 고민해볼 것

<br>

## 컴포넌트

- PascalCase

- 반드시 컴포넌트에는 `tsx` 확장자를 사용할 것

- 하나의 파일에는 하나의 컴포넌트만 만들 것


**컴포넌트 코드 구성 순서**

- import
- 컴포넌트
- styled-component
- export

<br>

## Import Rule

🔥 TODO: ESLINT 설정하기!!

- [reference](https://manurana.medium.com/organizing-imports-in-react-and-react-native-faf982a3a3b5)

1. 시스템 라이브러리, 외부 라이브러리, 내부 프로젝트 import로 그룹화한다. (각 그룹 사이에 빈 줄로 시각적인 분리)
2. 그룹 내에선 import의 source 별로 다시 sort 해준다.
3. 2번에서 source별 import를 다시 sort 해준다.


<br>

## Styled-component naming


**Styled~~ 붙이기 금지, ~~Wrapper 금지**

> 예시

```
div 태그: '컴포넌트명'Box
section 태그: '컴포넌트명'Section
ul 태그: '컴포넌트명'List
li 태그: '컴포넌트명'Item
p 태그: '컴포넌트명'Paragraph
span 태그: '컴포넌트명'Span
```

**`div`는 반드시 지키도록 하며** 그 외에는 역할과 의미만 잘 부여되면 됨

- `wrapper`, `wrap`, `div` 등 일관적이지 않은 사용으로 가독성을 저해하는 상황을 막아보고자함입니다.
- 컴포넌트에서 무슨 역할을 하는 styled-component인지 명확하게 나타내줄수만 있다면 OK!

**최상위 컴포넌트에는 `컴포넌트명`+`layout`을 붙임**

- 최상위 컴포넌트의 경우 네이밍 하기가 애매한데 `Styled`, `St`, `Wrapper` 등 일관적이지 않은 사용을 막기 위함입니다.


<br>

## 파일

- 컴포넌트가 아닌 `자바스크립트 파일`은 `camelCase`로 작성
- `폴더` 이름은 `소문자`로 작성할 것

<br>

## 디렉터리

> 폴더는 필요하다면 우선 생성하여 사용하고 추후 필요 시 리팩터링, 구조 재조정


**핵심 디렉터리 구조 예시**

```bash
├── root
│   ├── public # public
│   └── src
│       ├── components # components
│       ├── hooks # custom hooks
│       ├── assets # 정적 파일 넣기
│       ├── apis # axios apis, axios instance
│       ├── redux # redux store 관리
│       ├── pages # page
│       ├── types # 공공재 타입 관리
│       ├── styles # 공공재 스타일
│       ├── utils # 두루 사용될 공공재 함수
│       └── constants # 두루 사용될 공공재 상수
``` 

**components 디렉터리 구조 예시**

```bash
├── components
│   ├── common # 2개 이상의 페이지에서 사용되는 공공재 컴포넌트
│       ├── modal # 필요시 중첩 폴더 구조도 괜찮다.
│       ├── layout # 공통 레이아웃 컴포넌트 같이 역할별로 분리해도 괜찮다.
│   ├── game # 도메인 별로 분리해도 괜찮다.
│   ├── post # ex) 게시물 전용 컴포넌트
│   ├── comment # ex) 댓글 전용 컴포넌트
``` 

구조에 얽매이지 말고 자유롭게 생성하여 구성하되 비슷한 것들 끼리 모여있나 잘 생각해볼 것!


<br>

## Type

- 컴포넌트 `props` 타입을 커스텀해 정의할 때는 `Props` 를 뒤에 붙입니다.

`EX) Button 컴포넌트의 props 타입 이름은 ButtonProps`

- Api Request, Response 에 대응되는 타입을 커스텀하여 정의할 때는 `Request`, `Response`를 뒤에 붙입니다.




