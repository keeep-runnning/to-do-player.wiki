# 시간, 분, 초를 입력받는 폼(form) 작성하기

## 요구사항

- 할 일을 추가하거나 변경할 때, 시간, 분, 초 필드로 이루어진 계획 시간을 입력받는다.

- `0` 시간 `0` 분 `1` 초 이상 `23` 시간 `59` 분 `59` 초 이하의 계획 시간만 허용한다.
  - 시간은 `0` 이상 `23` 이하의 정수다.
  - 분은 `0` 이상 `59` 이하의 정수다.
  - 초는 `0` 이상 `59` 이하의 정수다.

- `0` 시간 `0` 분 `0` 초는 허용하지 않는다.

## 구현

react hook form을 이용해 폼 데이터를 관리했다.

계획 시간을 나타내는 시간, 분, 초 입력 필드를 표현하기 위해 Chakra UI의 NumberInput 컴포넌트를 사용했다.

### react hook form과 Chakra UI가 제공하는 컴포넌트 함께 사용하기

Chakra UI가 제공하는 NumberInput을 react hook form과 함께 사용하기 위해 react hook form이 제공하는 Controller 컴포넌트를 이용해 NumberInput을 rendering 했다.
  
- react hook form을 사용하는 기본적인 방법은, `input` 같은 컴포넌트를 `uncontrolled component`로 등록해서 사용하는 방법이다.
  
- UI 라이브러리가 제공하는 `controlled component`를(예를 들면 Chakra UI의 NumberInput) react hook form과 함께 사용하기 위해서는 Controller 컴포넌트를 사용해야 한다.

```tsx
<Controller
  name="time.hour"
  render={({ field }) => (
    <NumberInput {...field}>
      <NumberInputField />
      <NumberInputStepper>
        <NumberIncrementStepper />
        <NumberDecrementStepper />
      </NumberInputStepper>
    </NumberInput>
  )}
  control={control}
/>
```

- `name` prop에 필드 이름을 전달했다.
- `control` prop에 useForm hook으로부터 얻은 control 객체를 전달했다.
  - control 객체는 컴포넌트를 react hook form에 등록하기 위한 method를 가지는 객체라고 한다.
- `render` prop에 NumberInput을 render 하는 함수를 작성했다.
  - field 객체는 onChange, onBlur, value, name, ref 프로퍼티를 가진다.
  - field.onChange는 등록된 컴포넌트(NumberInput)의 값, 상태를 react hook form에 전달하는 역할을 한다.

### 시간, 분, 초 필드에 정수 입력만 허용하기

시간, 분, 초 필드에 정수만 허용하기 위해(**react hook form이 시간, 분, 초 데이터로 `정수인 number 타입 값`만 관리하도록 만들기 위해**), NumberInput 컴포넌트에 field.onChange를 감싸는 change event handler를 등록한다.

```tsx
<Controller
  name="time.hour"
  render={({ field }) => (
    <NumberInput
      {...field}
      onChange={(hourAsString) => {
        const hourAsInteger = Number(hourAsString.replace(/\D/g, ""));
        field.onChange(hourAsInteger);
      }}
    >
      <NumberInputField />
      <NumberInputStepper>
        <NumberIncrementStepper />
        <NumberDecrementStepper />
      </NumberInputStepper>
    </NumberInput>
  )}
  control={control}
/>
```

- NumberInput 컴포넌트는 `type=number`인 input이므로, 유효한 숫자값을 표현하기 위해 `0-9` 뿐만 아니라 `.`, `e`, `+`, `-` 등도 입력할 수 있다.

- NumberInput에 **사용자가 값을 직접 입력**하거나 **위-아래 화살표를 이용해 값을 변경**한 경우 change event가 발생한다.
  
- 시간 필드의 입력값(문자열, `hourAsString`)에서 `0-9`가 아닌, 의미 없는 문자는 `""`로 치환한다. 치환된 문자열은 `""` 이거나 `0-9`로만 이루어진 문자열이다. 이 문자열을 `Number` 함수를 이용해 **정수인 number 타입의 값**으로 변환한다. 이때 `""`의 경우 자연스럽게 `0`으로 변환된다. (`Number("")`의 반환값은 `0` 이므로)

- 변환된 정수값을 field.onChange를 통해 react hook form에 전달한다.

### 시간, 분, 초 필드 범위 지정하기

NumberInput 컴포넌트는 `min`, `max` props를 제공한다. `min`, `max` props를 사용하면, **위-아래 화살표를 클릭**하거나 **방향키를 이용하는 경우**, min-max 범위를 벗어날 수 없게 만든다.

또한, 사용자가 직접 min-max 범위를 벗어나는 값을 입력하고 focus가 이동해 blur event가 발생하면, 범위를 벗어나는 값을 min-max 범위 내로 고쳐준다.

```tsx
<Controller
  name="time.hour"
  render={({ field }) => (
    <NumberInput
      min={MIN_HOUR}
      max={MAX_HOUR}
      {...field}
      onChange={(hourAsString) => {
        const hourAsInteger = Number(hourAsString.replace(/\D/g, ""));
        field.onChange(hourAsInteger);
      }}
    >
      <NumberInputField />
      <NumberInputStepper>
        <NumberIncrementStepper />
        <NumberDecrementStepper />
      </NumberInputStepper>
    </NumberInput>
  )}
  control={control}
/>
```

### 시간, 분, 초 필드 각각 검증하기

NumberInput 컴포넌트의 `min`, `max` props를 통해 최솟값과 최댓값을 정했다. 하지만 `min`이 `0`, `max`가 `23`이더라도 사용자는 **`0` 미만의 값** 또는 **`23` 초과의 값**을 필드에 직접 입력할 수 있다. 그리고 그 상태에서 `enter` 키를 누르면, 폼이 제출된다.

이러한 상황을 막기 위해 react hook form이 제공하는 field level validation을 사용한다.

```tsx
<Controller
  name="time.hour"
  render={({ field }) => (
    <NumberInput
      min={MIN_HOUR}
      max={MAX_HOUR}
      {...field}
      onChange={(hourAsString) => {
        const hourAsInteger = Number(hourAsString.replace(/\D/g, ""));
        field.onChange(hourAsInteger);
      }}
    >
      <NumberInputField />
      <NumberInputStepper>
        <NumberIncrementStepper />
        <NumberDecrementStepper />
      </NumberInputStepper>
    </NumberInput>
  )}
  control={control}
  rules={{
    max: {
      value: MAX_HOUR,
      message: `시간을 ${MAX_HOUR}이하로 입력해주세요`,
    },
  }}
/>
```

- 정수만 입력할 수 있게 만드는 과정에서, 입력된 문자열에 `-`가 포함되었더라도 `""`로 치환해서 제거해 버리기 때문에 음수를 입력할 수 없다.

- 따라서 `rules` prop에 `max` 관련 검증만 작성했다.

- react hook form이 제공하는 field level validation에 실패하면 폼이 제출되지 않는다.

### 시간, 분, 초 필드 묶어서 검증하기

계획 시간은 `0` 시간 `0` 분 `0` 초일 수 없다는 요구 사항을 지키기 위해 시간, 분, 초 필드를 **묶어서 검증**해야 한다.

react hook form은 watch라는 함수를 제공한다.

watch를 이용해 react hook form이 관리하는 폼 필드의 값을 조회할 수 있고, 조회한 필드 값을 기반으로 적절한 UI를 화면에 표시할 수 있다.

watch는 폼 필드의 값을 화면에 rendering 하거나 그 값을 기반으로 어떤 UI를 그릴지 결정할 때, 유용한 기능이라고 한다.

watch를 이용해 시간, 분, 초 필드 값을 읽고, 시간, 분, 초를 묶어서 초로 변환한 뒤, `0`인 경우 폼 제출을 막고 에러 메시지를 표시했다.

```tsx
// watch 함수로 react hook form이 관리하는 시간, 분, 초 필드를 읽을 수 있다.
const timeFieldSet = watch("time");

// 시간, 분, 초를 묶어서 초로 변환한 후, 0이면, 0시간 0분 0초를 입력한 경우이다.
const isTimeFieldSetZero =
  convertHourMinuteSecondIntoSecond(timeFieldSet) === 0;

/*
  react hook form이 제공하는 handleSubmit 함수에 전달될 함수.
  react hook form이 제공하는 검증을 성공했고, 폼이 제출되었을 때 수행될 함수이다.
*/
const handleValid = (data: AddTaskFormData): void => {
  // 0시간 0분 0초를 입력한 경우이면 아무것도 하지 않는다.
  if (convertHourMinuteSecondIntoSecond(data.time) === 0) {
    return;
  }

  // 정상적인 폼 제출 시, 수행할 일들
  dispatch({
    type: "tasks/taskAdded",
    payload: {
      task: {
        id: nanoid(),
        name: data.name,
        hour: data.time.hour,
        minute: data.time.minute,
        second: data.time.second,
      },
    },
  });
  onClose();
};
```

```tsx
{isTimeFieldSetZero ? (
  <FormErrorMessage>
    계획 시간은 00:00:00일 수 없습니다
  </FormErrorMessage>
) : null}
```

- `0`시간 `0`분 `0`초를 입력한 경우, 에러 메시지를 표시한다.
