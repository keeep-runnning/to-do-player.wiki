## 상황

- `react hook form`을 이용해 폼 데이터를 관리하는 중이다.
- `시간`, `분`, `초`, 3개의 폼 필드가 있다.
- **사용자가 0시간 0분 0초를 입력하는 것을 방지해야 한다.**
  - **`시간`, `분`, `초`, 총 3개의 필드를 묶어서 검증**해야 한다.

## react hook form이 제공하는 검증 기능

- `react hook form`은 `HTML이 제공하는 form 검증 API`를 기반으로 검증 기능을 제공한다.
  - `required`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `커스텀 검증 로직`을 적용할 수 있다.
- 이는 **필드 단위 검증**이다.

```jsx
export default function FormLevelValidationExample() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    defaultValues: {
      hour: "0",
      minute: "30",
      second: "0"
    },
    mode: "onChange"
  });
  
  return (
    <form onSubmit={handleSubmit(console.log)}>
      <div>
        <input 
          id="hour"
          type="number" 
          {...register("hour", {
            required: "시간을 입력해주세요.",
            min: {
              value: 0,
              message: "시간은 0 이상이어야 합니다."
            },
            max: {
              value: 2,
              message: "3시간 이상은 입력할 수 없습니다."
            }
          })}
        />
        <label htmlFor="hour">시간</label>
        <p>{errors.hour?.message}</p>
      </div>
      <div>
        <input 
          id="minute"
          type="number"
          {...register("minute", {
            required: "분을 입력해주세요.",
            min: {
              value: 0,
              message: "분은 0 이상이어야 합니다."
            },
            max: {
              value: 59,
              message: "분은 59 이하여야 합니다."
            }
          })} 
        />
        <label htmlFor="minute">분</label>
        <p>{errors.minute?.message}</p>
      </div>
      <div>
        <input 
          id="second"
          type="number"
          {...register("second", {
            required: "초를 입력해주세요.",
            min: {
              value: 0,
              message: "초는 0 이상이어야 합니다."
            },
            max: {
              value: 59,
              message: "초는 59 이하여야 합니다."
            }
          })}
        />
        <label htmlFor="second">초</label>
        <p>{errors.second?.message}</p>
      </div>
      <button type="submit">submit</button>
    </form>
  );
}
```

- `react hook form`을 이용해 각각의 필드에 `필드 단위 validation`(`field level validation`)을 지정했다.
  - useForm의 mode를 **`onChange`로 설정했기 때문에** 각각의 **필드의 값이 변경될 때마다** 검증을 수행한다.
  - 특정 필드가 유효하지 않으면, `react hook form`이 `errors` 객체의 `필드 name에 해당하는 프로퍼티`에 `에러 정보를 가진 객체`를 담아준다.
    - 예를 들면 `name`이 `"hour"`인 필드가 유효하지 않으면, `errors.hour`에 에러 정보를 담은 객체가 저장된다.
    - 이때, `hour` 필드의 에러 메시지를 조회하려면 `errors.hour.message`에 접근하면 된다.

## 문제점

`react hook form`이 제공하는 필드 단위의, 일반적인 검증 기능으로는 `hour`, `minute`, `second` 필드가 모두 `0`인지 체크하기 힘들다.

- 요구 사항 정리: `hour`, `minute`, `second` 가 변경되면 각각의 필드에 대한 검증뿐만 아니라 `0`시간 `0`분 `0`초가 아닌지 검증해야 한다. (`hour`, `minute`, `second` 중 `0`이 아닌 필드가 존재해야 한다.)

## 문제 해결 시도 1: getValues 함수를 이용해, 필드 검증 시 다른 필드 값 조회하기

- `react hook form`은 필드 값을 읽을 수 있는 `getValues` 함수를 제공한다.
- 최적화가 되어있어서 `watch`와 달리 re-render를 trigger 하지 않는다고 한다.

- 예시 코드
  
  - 커스텀 필드 검증 로직
    - `hour` 필드 값이 변경되면, `minute`, `second` 필드를 읽어서 **셋 중 `0`이 아닌 필드가 있는지(유효한지)** 체크한다.
    - `minute` 필드 값이 변경되면, `hour`, `second` 필드를 읽어서 **셋 중 `0`이 아닌 필드가 있는지(유효한지)** 체크한다.
    - `second` 필드 값이 변경되면, `hour`, `minute` 필드를 읽어서 **셋 중 `0`이 아닌 필드가 있는지(유효한지)** 체크한다.

  ```jsx
  export default function FormLevelValidationExample() {
    const { register, handleSubmit, formState: { errors }, getValues } = useForm({
      defaultValues: {
        hour: "0",
        minute: "30",
        second: "0"
      },
      mode: "onChange"
    });
    
    return (
      <form onSubmit={handleSubmit(console.log)}>
        <div>
          <input 
            id="hour"
            type="number" 
            {...register("hour", {
              required: "시간을 입력해주세요.",
              min: {
                value: 0,
                message: "시간은 0 이상이어야 합니다."
              },
              max: {
                value: 2,
                message: "3시간 이상은 입력할 수 없습니다."
              },
              validate: {
                notAllZero: hour => {
                  const time = [hour, getValues("minute"), getValues("second")];
                  return time.some(timeUnit => timeUnit != "0") || "0시간 0분 0초일 수 없습니다.";
                } 
              }
            })}
          />
          <label htmlFor="hour">시간</label>
          <p>{errors.hour?.message}</p>
        </div>
        <div>
          <input 
            id="minute"
            type="number"
            {...register("minute", {
              required: "분을 입력해주세요.",
              min: {
                value: 0,
                message: "분은 0 이상이어야 합니다."
              },
              max: {
                value: 59,
                message: "분은 59 이하여야 합니다."
              },
              validate: {
                notAllZero: minute => {
                  const time = [getValues("hour"), minute, getValues("second")];
                  return time.some(timeUnit => timeUnit != "0") || "0시간 0분 0초일 수 없습니다.";
                } 
              }
            })} 
          />
          <label htmlFor="minute">분</label>
          <p>{errors.minute?.message}</p>
        </div>
        <div>
          <input 
            id="second"
            type="number"
            {...register("second", {
              required: "초를 입력해주세요.",
              min: {
                value: 0,
                message: "초는 0 이상이어야 합니다."
              },
              max: {
                value: 59,
                message: "초는 59 이하여야 합니다."
              },
              validate: {
                notAllZero: second => {
                  const time = [getValues("hour"), getValues("minute"), second];
                  return time.some(timeUnit => timeUnit != "0") || "0시간 0분 0초일 수 없습니다.";
                }
              }
            })}
          />
          <label htmlFor="second">초</label>
          <p>{errors.second?.message}</p>
        </div>
        <button type="submit">submit</button>
      </form>
    );
  }
  ```

- 문제점(여전히 필드 단위 검증이여서 발생하는 문제점)
  - 예를 들어, `hour` 필드가 변경되면, `minute`, `second` 필드를 참조해 `0`시간 `0`분 `0`초가 아님을 검증하지만, 검증 결과는 `errors.hour`에 저장된다. **즉, 검증 결과가 특정 필드에 종속되어 저장된다.**
    - `hour, minute, second 필드 묶음`에 대한 에러 메시지를 렌더링 하기 힘들다. 필드 묶음에 대한 에러 메시지를 추출하기 위한 별도의 처리가 필요하다.
  - 필드 묶음에 대한 검증을 필드에 억지로 끼워 넣었기 때문에 올바르게 동작하지 않는 경우가 발생했다.
    - 문제가 되는 경우
      - `초기 상태`: `0`시간 `30`분 `0`초
        - 유효한 상태
      - `minute을 0으로 변경`: `0`시간 `0`분 `0`초
        - 유효하지 않은 상태: `errors.minute`에 "notAllZero" 에러 발생
      - `hour를 1로 변경`: `1`시간 `0`분 `0`초
        - 유효한 상태. but 여전히 `errors.minute`에 "notAllZero" 에러가 설정되어 있다. `minute` 필드에 대한 변경이 아니어서 `minute` 필드를 검증하지 않으며, `errors.minute`이 새로 평가되지 않는다.
    - `minute`을 `0`으로 변경해 모든 필드가 `0`이 되는 경우가 생겨 `errors.minute`에 에러를 설정한 상태에서, `hour`를 `1`로 변경해 유효한 상황이 되어도 `errors.minute`을 초기화하지 않는 문제가 발생했다.

## 문제 해결 시도 2: useFieldArray로 hour, minute, second 필드를 하나의 배열로 묶어서 검증하기

- `react hook form`은 실제 폼 구조와 다르게, 내부적으로 폼 데이터를 구조화할 수 있다.
  - 실제 폼 구조

    ```text
      시간 관련 폼
        - 시간 필드
        - 분 필드
        - 초 필드
    ```

  - `react hook form` 내부의 폼 데이터 구조
    - 필드 별로 관리(실제 폼과 같은 구조)

      ```text
        hour: "0"
        minute: "30"
        second: "0"
      ```

    - 여러 필드를 객체나 배열로 묶어서 관리

      - 시간, 분, 초 필드를 time 배열로 묶어서 관리

        ```text
          time: ["0", "30", "0"]
        ```

      - 시간, 분, 초 필드를 time 객체로 묶어서 관리

        ```text
          time: {
            hour: "0",
            minute: "0",
            second: "0"
          }
        ```
  
  - 폼 데이터를 구조화 한다고 해서 `react hook form`에 필드를 등록하는 방법이 다르지는 않다.
    - 그냥 `register` 함수를 이용해 등록하면 된다.
      - 등록시 필드 이름을 `time.0`, `time.hour`처럼 주면 된다.

- `react hook form`은 `useFieldArray` hook을 제공한다.
  - 동적으로 필드가 추가되고 삭제되는 경우에 유용하다고 한다.
  - 또, 필드 배열에 대한 검증을 등록할 수 있다. 이 기능을 활용해서 문제를 해결할 것이다.
    - `0`시간 `0`분 `0`초가 아니어야 하므로, 배열 중 `0`이 아닌 요소가 있어야 유효한 상태이다. 이 로직을 `useFieldArray`에 등록하면 된다.
    - 필드 배열에 대한 검증 결과는 필드 배열 요소에 대한 검증 결과와 별도로 저장된다.
      - 예시: 필드 배열 이름이 `time`인 경우
        - `errors.time[0]`: 인덱스가 `0`인 필드에 대한 검증 결과
        - `errors.time[1]`: 인덱스가 `1`인 필드에 대한 검증 결과
        - ...
        - `errors.time.root`: **필드 배열 자체**에 대한 검증 결과
          - `errors.time` 자체는 배열. 하지만 배열도 객체이므로 프로퍼티를 가질 수 있고, root 프로퍼티에 배열 자체에 대한 검증 결과가 저장된다.

- `useFieldArray` hook에 등록한 필드 배열에 대한 검증은 **폼 제출할 때 수행**된다. 하지만 필드 배열의 요소가 변경될 때는 **해당 필드에 대한 검증은 수행되지만, 필드 전체에 대한 검증은 수행되지 않는다.**
  - 그러므로 필드 배열 요소가 변경될 때, 필드 배열 자체에 대한 검증을 수행해야 한다.
  - `react hook form`은 `특정 필드`, `필드의 모음` 혹은 `폼 전체` 검증을 수행하는 `trigger` 함수를 제공한다.
  - 필드 배열 요소가 변경되는 시점에 필드 배열에 대한 검증을 수행하면 된다.
    - 필드 배열 요소가 변경되는 시점은 해당 필드에 `change` event가 발생하는 시점이다.
      - 즉, `change event handler`에서 `trigger`를 호출하면 된다.
    - 혹은 `react hook form`이 제공하는 `watch`를 이용해 특정 필드를 관찰할 수 있다.
      - 필드 배열을 관찰해, 내부 요소 값이 변경되면 `trigger`를 호출하면 된다.
    - 실제 구현할 때는 `watch`를 이용했다.
      - 필드의 `change event handler`로서, 이미 `register`가 반환하는 `onChange` 함수가 등록되었기 때문에 `trigger`를 호출하기 위해서는 별도의 처리가 필요하다.
      - `watch`를 이용하면 간결하게 동일한 기능을 구현할 수 있어서 선택했다.
      - `trigger`는 `단일 필드`가 아닌 `필드 묶음` 혹은 `전체 폼`을 대상으로 수행하면 전체적으로 `re rendering`이 발생한다고 한다. 그러므로 위의 두 방법의 `re rendering` trigger 관점에서는 별 차이가 없다고 생각한다.

- `문제 해결 시도 1: getValues 함수를 이용해, 필드 검증 시 다른 필드 값 조회하기`의 문제가 어떻게 해결되는가?
  - `useFieldArray`를 이용해 `필드 묶음에 대한 검증`을 `필드 단위 검증`과 분리해 별도로 정의했다.
    - 검증 결과가 `필드 단위 검증 결과`와 **별도로 분리되어 관리**된다.
      - `필드 묶음 에러 메시지`를 추출하기 편하다.
      - 잘못 동작하는 경우가 사라졌다. (필드 배열 검증 결과가 별도로 관리되기 때문에)

- 예시 코드
  
  ```jsx
  // 필드들의 label과 validation 로직을 배열로 정의
  const timeFields = [
    {
      labelText: "시간",
      validation: {
        required: "시간을 입력해주세요.",
        min: {
          value: 0,
          message: "시간은 0 이상이어야 합니다."
        },
        max: {
          value: 2,
          message: "3시간 이상은 입력할 수 없습니다."
        },
      } 
    },
    {
      labelText: "분",
      validation: {
        required: "분을 입력해주세요.",
        min: {
          value: 0,
          message: "분은 0 이상이어야 합니다."
        },
        max: {
          value: 59,
          message: "분은 59 이하여야 합니다."
        },
      } 
    },
    {
      labelText: "초",
      validation: {
        required: "초를 입력해주세요.",
        min: {
          value: 0,
          message: "초는 0 이상이어야 합니다."
        },
        max: {
          value: 59,
          message: "초는 59 이하여야 합니다."
        },
      } 
    }, 
  ];

  export default function FormLevelValidationExample() {
    const { register, handleSubmit, formState: { errors }, control, watch, trigger } = useForm({
      defaultValues: {
        // 배열 형태로 구조를 잡고, 초기값을 설정한다.
        time: ["0", "30", "0"]
      },
      // 필드 값이 변경될 때마다 검증을 수행한다.
      mode: "onChange"
    });

    /*
      useFieldArray로 배열 형태의 구조를 react hook form에 등록하면서 검증 방법을 등록할 수 있다.
      fields는 { 필드의 초기값, react key로 사용하기 위한 id }의 배열이다.
    */
    const { fields } = useFieldArray({
      control,
      name: "time", // 필드 묶음의 이름은 time, 각 필드는 time.0, time.1 같은 이름을 가질 것이다.
      rules: { // 필드 배열에 대한 검증 로직을 등록한다.
        validate: {
          /*
            커스텀 로직을 등록한다.
            반환 값이 true이면 유효한 상태라는 의미이다.
            반환 값이 문자열이면 유효하지 않은 상태라는 의미이며, 에러 메시지로 사용된다.
          */
          notAllZero: (time) => {
            const isSomeEmpty = time.some(timeUnit => timeUnit === ""); 
            // 배열에 빈 문자열인 요소가 존재하면, 검증하지 않음. 그냥 항상 유효한 상태로 처리한다.
            if (isSomeEmpty) return true;

            /*
              배열에 빈 문자열인 요소가 없는 상황. 
              숫자로 변환했을 때, 0이 아닌 요소가 존재하면 유효한 상태.
              모두가 0인 요소이면 0시간 0분 0초를 의미하므로 유효하지 않은 상태이다.
            */
            return time.some(timeUnit => Number(timeUnit) !== 0) || "0시간 0분 0초 일 수 없습니다."; 
          } 
        }
      }
    });

    // time 필드 배열을 관찰한다.
    const [hour, minute, second] = watch("time");

    // hour, minute, second가 변경될 때마다 time 전체에 대한 검증을 수행한다.
    useEffect(() => {
      trigger("time");
    }, [hour, minute, second]);

    /*
      필드 배열에 대한 검증 결과는 필드 배열의 root 프로퍼티에 저장된다.
      즉, 필드 배열에 대한 검증 결과가 각각의 필드에 저장되지 않고, 필드 배열 자체를 의미하는 객체에 저장된다.
    */
    const timeErrorMessage = errors.time?.root?.message;

    return (
      <form onSubmit={handleSubmit(console.log)}>
        {fields.map(({ id }, index) => {
          const fieldName = `time.${index}`;
          const { labelText, validation: fieldValidation } = timeFields[index];
          const fieldErrorMessage = errors.time?.[index]?.message;

          return (
            <div key={id}>
              <label>
                <input type="number" {...register(fieldName, fieldValidation)} />
                {labelText}
              </label>
              <p>{fieldErrorMessage}</p>
            </div>
          );
        })}
        <p>{timeErrorMessage}</p>
        <button type="submit">submit</button>
      </form>
    );
  }
  ```
