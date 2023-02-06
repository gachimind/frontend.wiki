

## Prettier 설정

```
{
  "singleQuote": true, // 작은 따옴표 사용
  "semi": true, // 세미콜론을 코드 끝에 붙임
  "tabWidth": 2, // 들여쓰기 너비는 2
  "trailingComma": "all", // 객체 마지막에 콤마 붙여줌
  "printWidth": 120, // 한 줄 최대 문자 수 120글자
  "arrowParens": "always", // 화살표 함수 단일 파라미터일 때 괄호 생략 금지
  "bracketSpacing": true, // 중괄호 안에 공백 사용
}
```


<br>

## ESlint 설정 with Typescript

**설치**

```
eslint 
prettier
@typescript-eslint/eslint-plugin  // Typescript 관련 린팅규칙을 설정
@typescript-eslint/parser // Typescript 를 파싱
eslint-config-prettier // prettier와 충돌을 일으키는 ESLint 규칙들을 비활성화 시키는 config
eslint-plugin-prettier // Prettier에서 인식하는 코드상의 포맷 오류를 ESLint 오류로 출력
```

**부가적인 완화 설정**

```
    "react/react-in-jsx-scope": "off",
    "react/function-component-definition": "off",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "@typescript-eslint/no-explicit-any": "off",
    "@typescript-eslint/strict-boolean-expressions": "off"
```


## Import Order 지정

> 이전 프로젝트의 경험들에서 하나의 컴포넌트가 많은 것들을 import해서 사용할 때 규칙없이 아무렇게나 꼬여있어 무엇을 활용하고 있는지 식별하기 어려웠던 점에 대해 이야기 했고 개선하기 위해 eslint에서 import order 설정을 했다.

`eslint-plugin-import` 사용

**순서**

- 내부모듈(또는 리액트 관련) EX) react, react-router, react-router-dom
- 외부 라이브러리 모듈
- 내부 파일 모듈 (type-alias)
- 내부 컴포넌트 모듈 (type-alias)
- 내부 타입 모듈 (type-alias)
- sibiling 등 내부 모듈 (non - type-alias)


