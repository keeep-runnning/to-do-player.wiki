## eslint의 역할

- 코드를 분석해서 문제를 찾아주는 도구이다.
- 선언한 변수를 사용하지 않은 경우 등 코드 품질이 나빠지는 것을 예방할 수 있게 도와준다.
- 버그를 예방할 수 있게 도와준다.
- 코드를 (일관적인 스타일을 유지할 수 있게) 포맷팅 해준다.

## 기본적인 사용 방법

- 공식문서를 참고해 설치하고, 설정 파일을 작성한다.
- `npx eslint yourfile.js` 형태의 명령어를 입력해 실행하면 된다.
  - 콘솔창에 검사 결과가 표시된다.
- 에디터, IDE가 제공하는 `eslint extension`을 사용하면 매번 명령어를 입력해 실행하지 않아도 된다.
  - 에디터가 밑줄로 실시간으로 오류를 표시해준다.
  - 마치 정적 언어의 에디터가 프로그래머를 도와주는 것처럼 동작한다.
  
## 설정 파일 작성

- eslint를 사용하기 위해서는 `.eslintrc` 라는 이름의 설정 파일을 작성해야 한다.
  - 확장자는 `.js`, `.json`, `.yml` 등 다양하다.

### rule

- 코드를 검사할 규칙
- 예시
  - `no-const-assign` rule: `const` 키워드로 선언된 변수 값을 변경하는지 검사하는 규칙
- 명시한 `rule`을 기반으로 `eslint`가 코드를 분석한다.
- 규칙 중 `fixable` 한 규칙들이 있다.
  - `eslint`를 실행할 때 `--fix` option을 주면 `fixable`한 규칙을 위반한 경우, 알아서 고쳐준다.

### plugin

- `rule`을 정의한 패키지
- 예시
  - `eslint-plugin-react`: 리액트와 관련된 `rule`을 정의한 패키지
- 설정 파일에 `plugin`을 추가하는 것은 `eslint`의 동작에 아무런 영향을 미치지 않는다.

  ```json
  {
    "plugins": ["react", "react-hooks"]
  }
  ```

  - `eslint-plugin-react`, `eslint-plugin-react-hooks` `plugin`을 추가했다.
  - 패키지 이름에 `eslint-plugin-` `prefix`가 붙는다.
  - `plugin`을 추가할 때, `eslint-plugin-` `prefix`는 생략할 수 있다.
- `plugin`에 의해 정의된 `rule`, `config`를 사용해야 `eslint`가 동작한다.
  - `plugin`에 정의된 `rule` 사용

    ```json
    {
      "plugins": ["react", "react-hooks"],
      "rules": {
        "react/jsx-uses-react": "off",
        "react/react-in-jsx-scope": "off",
        "react-hooks/rules-of-hooks": "error",
        "react-hooks/exhaustive-deps": "warn"
      }
    }
    ```

    - `"rules"`에 `rule`을 명시할 때는 `eslint-plugin-` `prefix`를 제외한 `plugin 이름/rule 이름` 형태로 명시한다.
      - `"react-hooks/rules-of-hooks"`
        - `eslint-plugin-react-hooks` `plugin`의 `rules-of-hooks` `rule` 사용

  - `plugin`에 정의된 `config` 사용
    - `plugin`을 추가하고, `plugin`에 정의된 `rule`을 하나씩 추가하는 것은 번거롭다.
    - 그래서 대부분 `plugin`은 `recommended`, `all` 같은 `config`(eslint 설정 파일, `shareable config`)를 제공한다.
    - 설정 파일의 `extends`에 `plugin`이 제공하는 `config`를 명시하면 된다.

      ```json
      {
        "extends": ["plugin:react/recommended"]
      }
      ```

      - `eslint-plugin-react`가 제공하는 `recommended config`, 즉 미리 설정해둔 `rule`들을 사용한다는 의미이다.
      - `eslint-plugin-react가 제공하는 recommended config` 내에 `eslint-plugin-react` `plugin`이 추가되어 있고 `rule`들이 설정되어 있기 때문에, 별도로 `eslint-plugin-react`를 추가할 필요가 없다. (`"plugins"` 없이 `"extends"`만 써도 된다.)

### config(shareable config)

- 이미 정의된 `eslint` 설정을 가져와서 사용할 수 있다.
  - `plugin`들이 추가, `rule`들이 설정되어 있다.
- `eslint-config-*` 형태의 이름을 가지는 패키지이다.
- 예시
  - `eslint-config-prettier`: `prettier`와 충돌하는 `eslint` `rule`들을 비 활성하는 설정을 담은 패키지
- `extends`를 이용해 이미 정의된 `config`를 사용할 수 있다.

  ```json
    {
      "extends": ["eslint:recommended", "plugin:react/recommended", "prettier"]
    }
  ```

- `plugin`이 제공하는 `config`는 `"plugin:plugin이름/plugin이 제공하는 config이름"` 형태로 작성한다.
  - `eslint-plugin-react`가 제공하는 `recommended config` => `"plugin:react/recommended"`
- `eslint-config-*` 형태의 config는 `"*"`를 작성한다.
  - `eslint-config-prettier` `config` => `"prettier"`
