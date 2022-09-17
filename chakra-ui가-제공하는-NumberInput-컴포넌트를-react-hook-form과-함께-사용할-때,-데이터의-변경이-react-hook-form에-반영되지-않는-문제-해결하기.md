## 문제 상황

### 상황

- `react hook form`을 이용해 폼 데이터를 관리하고 있었다.
- 시간, 분, 초를 입력받기 위해 `chakra-ui`가 제공하는 `NumberInput` 컴포넌트(`type`이 `number`인 `input`)를 사용했다.
- `chakra-ui`는 step 크기만큼 필드 값을 증감시킬 수 있는 `위-아래 화살표 버튼`(`NumberInputStepper`)을 제공한다.
- 예시 코드

  ```jsx
  export default function NumberInputHookFormTest() {
    const { register, handleSubmit } = useForm({
      defaultValues: {
        hour: "1"
      }
    });
    
    return (
      <form onSubmit={handleSubmit(console.log)}>
        <NumberInput>
          <NumberInputField {...register("hour")} />
          <NumberInputStepper>
            <NumberIncrementStepper />
            <NumberDecrementStepper />
          </NumberInputStepper>
        </NumberInput>
        <Button type="submit">Submit</Button>
      </form>
    );
  }
  ```

  - `chakra-ui`의 number type input 관련 컴포넌트들
    - `NumberInput`
      - `NumberInputField`
      - `NumberInputStepper`
        - `NumberIncrementStepper`
        - `NumberDecrementStepper`
  - `chakra-ui` 문서에 따르면, `NumberInputField`가 실제 `input` 태그 그 자체라고 했다.
  - 그래서 `register` 함수를 이용해 해당 필드를 `react hook form`이 관리할 수 있도록 등록했다.
    - `react hook form`은 `uncontrolled form` 형태이므로, 폼 필드(DOM 요소)의 레퍼런스를 `react hook form` 자체에 등록해야 한다. 폼 필드의 레퍼런스를 통해 실제 폼 데이터를 조회할 수 있다.
    - `react hook form`이 `uncontrolled form` 형태라는 것은, 별도의 react state를 이용해 폼 데이터를 관리하지 않고, 폼 필드(input 태그) 자체의 상태를 이용해 폼 데이터를 관리하겠다는 의미이다.
    - `react hook form`이 제공하는 `register` 함수는 `onChange`, `onBlur`, `name`, `ref`를 프로퍼티로 가지는 객체를 반환한다. 관리하려는 폼 필드에 이 `ref`를 전달해 `react hook form`에 등록하면 된다.
    - `react hook form`을 사용하는 일반적인 방법은, 관리하려는 폼 필드에 `register` 함수가 반환하는 `ref`를 전달해 해당 폼 필드의 레퍼런스를 `react hook form`에 등록하는 것이다.

### 문제

- **`NumberInputStepper`를 이용해 시간 필드 값을 변경 후 폼을 제출하면, 변경 사항이 `react hook form`에 반영되지 않고 제출되는 문제가 발생했다.**
  - `NumberInputStepper`를 이용해 값을 변경시킨 후, 포커스를 잃지 않은 상태에서 `Enter` 키를 통해 폼을 제출한 경우, 변경된 값이 반영되지 않은 상태로 제출되었다.
  - 반면, `NumberInputStepper`를 이용해 값을 변경시킨 후, submit 버튼을 이용해 제출한 경우는 값의 변경이 잘 반영되었다.

## 문제 원인을 알아내는 과정

1. `react hook form`이 제공하는 `DevTools`를 이용해, 사용자와 인터랙션이 발생할 때 시간 필드 값의 변경을 관찰했다.
     - 직접 시간 필드에 값을 입력할 때는 `react hook form`이 변경을 알아차리고 있었다.
     - `NumberInputStepper`를 눌러 시간 값을 증감시킬 때는 `react hook form`이 변경을 알아차리지 못했다.
2. `react developer tools`를 통해 `NumberInputStepper`를 눌렀을 때, 어떤 값이 변화하는지 살펴봤는데, `NumberInput` 컴포넌트 내부에 input 값을 별도의 상태로 저장하고 있었고, `NumberInputStepper`를 누르면 그 상태가 변경되고 있었다.
3. 현재 설정으로는 `react hook form`에 `register` 함수로 등록한 `NumberInputField`(진짜 input 태그)의 변경 사항만 알 수 있다. 그러므로, `NumberInputStepper`가 `NumberInput` 내부의 상태를 바꾸든 말든, `react hook form`은 해당 변경 사항을 알 수가 없다.
4. `NumberInputStepper`가 변경한 값은 `NumberInput` 컴포넌트가 관리한다. 또한 사용자가 입력한 `NumberInputField` 컴포넌트의 값도 `NumberInput` 컴포넌트가 관리한다.
5. 결론적으로, 실제 input 태그인 `NumberInputField` 컴포넌트가 아니라, `NumberInput` 컴포넌트 자체를 `react hook form`에 등록해야 한다.

### 정리

- `NumberInput` 컴포넌트는 `chakra-ui`가 제공하는 `controlled` 컴포넌트이다.
  - 폼 필드(`NumberInputField`)의 값을 `NumberInput` 컴포넌트 내에서 `react의 상태`로 별도 관리한다.
  - 사용자가 폼 필드에 입력하면, 폼 필드(DOM 요소)의 자체적인 상태도 변경되고, `NumberInput`이 관리하는 상태도 변경된다.
  - `NumberInputStepper`를 눌러 값을 변경하면, 폼 필드(DOM 요소)의 자체적인 상태는 변경되지 않고, `NumberInput`이 관리하는 상태만 변경된다.
- `react hook form`에 `NumberInputField`(=`input 폼 필드`)를 등록했었다.
  - 사용자의 입력에 의한 변경 사항은 파악할 수 있다.
  - `NumberInputStepper`에 의한 변경 사항은 파악할 수 없다.
- 그러므로 `NumberInputField`(=`input 폼 필드`)가 아닌 `NumberInput`(=`controlled` 컴포넌트) 자체를 `react hook form`과 함께 사용할 수 있는 방법을 찾아야 한다.

## 문제 해결

- `react hook form`에서 일반적인 html 폼 필드를 등록하기 위해서는 `register` 함수를 이용했었다.
- 반면, `chakra-ui` 같은 `UI library`가 제공하는 폼 관련 컴포넌트를 `react hook form`과 함께 사용하기 위해서는 `react hook form`이 제공하는 **`Controller` 컴포넌트를 사용하면 된다.**
- 예시 코드

  ```jsx
  export default function NumberInputHookFormTest() {
    const { handleSubmit, control } = useForm({
      defaultValues: {
        hour: "1"
      }
    });

    return (
      <form onSubmit={handleSubmit(console.log)}>
        <Controller
          control={control}
          name="hour"
          render={({ field }) => (
            <NumberInput {...field}>
              <NumberInputField />
              <NumberInputStepper>
                <NumberIncrementStepper />
                <NumberDecrementStepper />
              </NumberInputStepper>
            </NumberInput>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    );
  }
  ```

  - `react hook form`이 제공하는 `Controller` 컴포넌트로 감싸서 `react hook form`에 `NumberInput`을 등록했다.
  - 이제, `NumberInput`이 내부적으로 관리하는 input 데이터(내부 상태)를 `react hook form`도 알 수 있다.
  - `control`은 `react hook form`에 컴포넌트를 등록하는 방법을 알고 있는 객체라고 한다.
  - `Controller` 컴포넌트는 `render prop` 함수의 매개변수에 `field` 프로퍼티를 가지는 객체를 전달한다.
    - `field` 객체는 `onChange`, `onBlur`, `value`, `name`, `ref` 프로퍼티를 가진다.
      - `onChange` 메서드가 등록된 컴포넌트의 내부 상태를 `react hook form`으로 전달하는 역할을 한다.
        - `onChange` 메서드에 의해 `NumberInput`의 내부 상태를 `react hook form`이 알 수 있다.
      - `ref`는 에러 발생 시, 필드 요소 focus 등을 하기 위해 등록한다.
    - `field` 객체의 프로퍼티를 `NumberInputField`가 아닌, `NumberInput` 컴포넌트에 `props`로 전달한다.
