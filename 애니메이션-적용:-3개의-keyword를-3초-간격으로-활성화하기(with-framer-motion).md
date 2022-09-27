## 목표

- 홈페이지에 애플리케이션을 표현하는 3개의 `keyword`(Focus, Plan, Start)를 나열한다.
- `keyword`가 활성화되면 글자 색을 gradient 색깔로 표시하고, 비활성화되면 글자 색을 검은색으로 표시한다.
- `9`초를 간격으로 애니메이션을 반복한다.
  - 첫 번째 `3`초간은 첫 번째 키워드 Focus를 활성화한다.
  - 두 번째 `3`초간은 두 번째 키워드 Plan을 활성화한다.
  - 세 번째 `3`초간은 세 번째 키워드 Start를 활성화한다.

## framer-motion을 활용한 구현

### framer-motion?

React에서 애니메이션과 모션을 편하게 다룰 수 있게 도와주는 라이브러리이다.

### framer-motion을 사용해 애니메이션을 구현하기로 한 이유

- 애니메이션을 사용하기 위해서는 그냥 `CSS`를 사용해도 된다.
- 이미 `chakra-ui`라는 `css-in-js` 라이브러리를 사용하고 있기 때문에 별도의 `CSS`를 작성하기보다 `js`내에서 애니메이션을 구현하는 것이 일관성있다고 생각했다.
- `chakra-ui`도 `transition`을 제공하는 컴포넌트를 구현하기 위해 `framer-motion`을 사용하고 있었다.
  - 그래서 이미 프로젝트에 `framer-motion`이 설치되어 있다.
  - 별도의 `CSS`를 작성해 애니메이션을 구현하기보다 `framer-motion`을 사용하기로 했다.

### framer-motion을 이용해 애니메이션 적용하기

- `framer-motion`이 제공하는 `motion` 컴포넌트를 이용하면 애니메이션을 적용할 수 있다.
- `animate prop`으로 어떤 속성을 애니메이션 할 것인지 선언한다.
- `transition prop`으로 어떻게 애니메이션 할 것인지 선언한다.

#### 일반적인 애니메이션

- `<motion.div animate={{ rotate }} />` 형태로 작성한다.
- rotate의 값을 react 상태로 관리할 때, rotate 값이 변경되면, 알아서 변경된 상태로 애니메이션한다.
- 한 상태에서 다른 상태로 애니메이션 할 때, 어떻게 애니메이션 할지는 `transition prop`을 이용해 정의하면 된다.

#### keyframe 애니메이션

- 예시

  ```jsx
  <motion.div
    animate={{
      color: ["rgba(0,0,0,1)", "rgba(0,0,0,0)", "rgba(0,0,0,0)", "rgba(0,0,0,1)"],
    }}
    transition={{
      delay: 3 * index,
      repeat: Infinity,
      repeatDelay: 6,
      duration: 3,
      times: [0, 0.15, 0.85, 1],
    }}
  >
    {keyword.text}
  </motion.div>
  ```

- `animate prop`의 `color`를 **배열**로 정의했다.(`keyframe` 을 정의)
  - 정의한 순서대로 애니메이션 된다.
- `transition prop`에서 `keyframe` 애니메이션의 세부 정보를 선언했다.

### 구현 상세

```jsx
const keywords = [
  {
    text: "Focus.",
    backgroundGradient: "linear(to-r, #6300ff, #ff0086)",
  },
  {
    text: "Plan.",
    backgroundGradient: "linear(to-r, #00beff, #0027ff)",
  },
  {
    text: "Start.",
    backgroundGradient: "linear(to-r, #ff8f00, #feff00)",
  },
];

<VStack spacing={0}>
  {keywords.map((keyword, index) => (
    <Box
      key={keyword.text}
      bgGradient={keyword.backgroundGradient}
      bgClip="text"
      fontSize={{ base: "7xl", lg: "8xl", xl: "9xl" }}
      fontWeight="extrabold"
    >
      <motion.div
        animate={{
          // 텍스트 색깔을 검은색 -> 투명색 -> 투명색 -> 검은색으로 변경하는 keyframe 을 선언한다.
          color: ["rgba(0,0,0,1)", "rgba(0,0,0,0)", "rgba(0,0,0,0)", "rgba(0,0,0,1)"],
        }}
        transition={{
          /* 
            첫 애니메이션이 실행되기까지의 delay를 초 단위로 정의한다.
            첫 번째 키워드는 0초, 두 번째 키워드는 3초, 세 번째 키워드는 6초의 delay를 가진다.
          */
          delay: 3 * index,
          // keyframe 애니메이션을 계속 반복한다.
          repeat: Infinity,
          // 애니메이션을 반복할 때, 다음 애니메이션을 반복하기까지 기다리는 시간을 초로 정의한다.
          repeatDelay: 6,
          // 애니메이션 기간. 3초 동안 애니메이션을 진행한다.
          duration: 3,
          /* 
            0~1 사이의 값의 나열.
            0 지점에서 검은색
            0.15 지점에서 투명색
            0.85 지점에서 투명색
            1 지점에서 검은색임을 의미한다.
          */
          times: [0, 0.15, 0.85, 1],
        }}
      >
        {keyword.text}
      </motion.div>
    </Box>
  ))}
</VStack>
```

- `background`의 `gradient`를 설정하고, `background-clip: text;`, `color: transparent;`로 설정해 `텍스트`에 `gradient`가 나타나도록 설정했다.
  - `chakra-ui`를 이용해 스타일링했다.

- 애니메이션 구현 로직
  - 각 키워드마다 `3`초간 애니메이션 하고, `6`초간 대기하는 것을 반복한다.
    - 애니메이션 하는 `3`초를 `4`개의 `keyframe`로 구성한다.
      - 텍스트 `색`: 검은색(0 지점) -> 투명색(0.15 지점) -> 투명색(0.85 지점) -> 검은색(1 지점)
  - `delay`(첫 애니메이션 실행 전까지 대기하는 시간)을 첫 번째 키워드는 `0`초, 두 번째 키워드는 `3`초, 세 번째 키워드는 `6`초 준다.
