> react hook form을 사용하면서 알게 된 점을 정리. 나중에 잊어버렸을 때 참고하기 위함.

## 기본적인 사용 방법

- `react hook form`은 `form element`(`<input>`, `<select>` 등)를 `controlled 컴포넌트`로 사용하지 않고, `uncontrolled 컴포넌트`로 사용한다.
  - `controlled` 컴포넌트 vs. `uncontrolled` 컴포넌트
    - `controlled 컴포넌트`
      - `form element`의 `value`를 `부모 React 컴포넌트`에서 `state`로 관리할 때, `value`를 관리받는 `form element`를 `controlled 컴포넌트`라고 부른다.
      - `<input>` 같은 `form element`는 `React`가 있든 없든, 유저가 값을 입력하면 내부적으로 자체적인 상태를 관리한다. 그럼에도, `부모 React 컴포넌트`에서 `form element`의 `value`를 `state`로 관리하게 되면 `single source of truth`를 가진다는 장점이 있다.
    - `uncontrolled 컴포넌트`
      - `form element`의 `value`를 `부모 React 컴포넌트`에서 `state`로 관리하지 않고, `form element` **자체의 상태**를 이용해 폼 데이터를 관리할 수 있다. 이러한 `form element`를 `uncontrolled 컴포넌트`라고 부른다.
      - `부모 React 컴포넌트`에서 폼 데이터를 관리하지 않기 때문에, 각각의 `form element`의 `ref`를 알고 있어야 `DOM 요소`에 접근해 현재 상태 값을 얻어 올 수 있다.

- `register` 함수를 이용해 `<input>` 같은 `form element`를 `react hook form`에 등록해 사용하면 된다.

- 예시

  ```jsx
  function App() {
    // register: 폼 필드를 react hook form에 등록할 때 사용하는 함수.
    // handleSubmit: form submit event handler를 생성하는 함수.
    const { register, handleSubmit } = useForm({
      // 필드의 기본값을 설정할 수 있다.
      defaultValues: {
        username: ""
      }
    });
    
    return (
      <form onSubmit={handleSubmit(formData => console.log(formData))}>
        <label>
          username: 
          <input type="text" {...register("username")} />
        </label>
        <button type="submit">submit</button>
      </form>
    );
  }
  ```

  - `<input />` 같은 `form element`를 `uncontrolled 컴포넌트`로 사용하기 때문에 `username` 필드의 값을 별도의 `React` `state`로 관리하지 않는다.
  - `useForm`을 통해 얻은 `register` 함수를 이용해 `필드`를 `react hook form`에 등록해서 사용한다.
  - `register` 함수는 `onChange`, `onBlur`, `name`, `ref` 프로퍼티를 갖는 `객체`를 반환한다. 반환받은 객체를 `spread` 해 `input` `form element`에 `props`으로 넘긴다. 이때, 넘긴 `ref`를 이용해 `input` `DOM element`의 레퍼런스를 `react hook form`에 등록한다.
  - `handleSubmit`은 `form submit event handler`를 생성하는 함수이다.
    - 첫 번째 인자로, 제출된 form이 유효할 때(validation을 통과했을 때) 수행할 callback 함수를 넘긴다.
    - 두 번째 인자로, 제출된 form이 유효하지 않을 때 수행할 callback을 넘긴다.
    - `handleSubmit`을 사용하면 폼 제출 시, `event.preventDefault`를 별도로 호출하지 않아도 된다.

## 필드 validation 사용하기

- `react hook form`은 **필드 단위의 validation**을 제공한다.
- `HTML`이 기본적으로 제공하는 form validation 기능을 이용해 필드 validation을 수행한다.
- `register` 함수를 이용해 필드를 `react hook form`에 등록할 때, validation 로직도 함께 등록하면 된다.
  - validation 로직을 작성하는 방법은 공식문서를 참조하면 된다.
    - 필수 여부, 최소/최대 길이, 최소/최댓값, 패턴, 커스텀 검증 로직 등을 검사할 수 있다.

- 예시
  
  ```jsx
  function App() {
    // errors: validation 결과를 담고 있는 객체
    // getValues: 폼 필드의 값을 조회하는 함수
    const { register, handleSubmit, formState: { errors }, getValues } = useForm({
      defaultValues: {
        password: "",
        passwordCheck: ""
      },
      /* 
        validation을 수행하는 시점을 선언. onChange 이므로, 필드 값이 변경될 때마다 해당 필드를 validate 한다. 
      */
      mode: "onChange"
    });

    return (
      <form onSubmit={handleSubmit(formData => console.log(formData))}>
        <div>
          <label>
            비밀번호:
            <input type="password" {...register("password", {
              required: "비밀번호를 입력해주세요.",
              minLength: {
                value: 3,
                message: "비밀번호를 3자 이상 5자 이하로 입력해주세요."
              },
              maxLength: {
                value: 5,
                message: "비밀번호를 3자 이상 5자 이하로 입력해주세요."
              }
            })} />
          </label>
          <p>{errors.password?.message}</p>
        </div>
        <div>
          <label>
            비밀번호 확인:
            <input type="password" {...register("passwordCheck", {
              validate: {
                equalsToPassword: (passwordCheck) => passwordCheck === getValues("password") || "비밀번호와 비밀번호 확인이 다릅니다."
              }
            })} />
          </label>
          <p>{errors.passwordCheck?.message}</p>
        </div>
        <button type="submit">submit</button>
      </form>
    );
  }
  ```

  - `register` 함수를 이용해 필드를 등록하면서 해당 필드를 검사할 로직을 선언했다.
    - validation을 통과하지 못한 경우, 표시할 `에러 메시지`도 함께 선언한다.
  - `react hook form`에서 기본적으로 제공하는 `required`, `maxLength`, `minLength`, `max`, `min`, `pattern` 이외의 검증을 수행하기 위해서는 `validate`를 이용하면 된다.
    - `validate`에는 `함수` 혹은 여러 메서드를 가지는 `객체`를 명시할 수 있다.
    - 객체를 넘기는 경우, 객체 메서드 이름이 `에러 타입`이 된다.
    - 함수, 메서드의 `반환 값`은 `true` 혹은 `문자열`이다.
      - 반환 값이 `true` 라면 `validation`을 통과했다는 의미이다.
      - 반환 값이 `문자열`이라면 유효하지 않다는 의미이며, `문자열`은 `에러 메시지`가 된다.
  - validation 수행 시점은 `useForm` `hook`에서 선언할 수 있다.
    - 위의 예시는 `mode: onChange;` 이므로 필드의 값이 변경될 때마다 해당 필드를 검증한다.
  - validation 결과는 `errors` 객체가 보관하고 있다.
    - 기본적으로 `errors`는 빈 객체(`{}`)이다.
    - 모든 필드가 validation을 통과했다면, `errors`는 빈 객체(`{}`)이다.
    - 만약 `password` 필드에 문제가 발생했다면, `errors.password`에 validation 결과(`에러 타입`, `에러 메시지`)가 담겨있다.
