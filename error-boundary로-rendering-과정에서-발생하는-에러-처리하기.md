## error boundary

### 필요성

- rendering 하는 동안 에러가 발생하면, React는 빈 화면을 표시한다.
- rendering 과정에서 에러가 발생했을 때, 빈 화면 대신 fallback UI를 표시하려면 error boundary 컴포넌트를 사용하면 된다.

### rendering이란?

컴포넌트를 화면에 표시하기 위해서 React는 render와 commit 과정을 수행한다.

#### render

- 화면에 무엇을 표시해야 할지 알기 위해서 React가 컴포넌트를 호출하는 과정이다.
- 즉, rendering이란 컴포넌트 호출을 의미한다.

- initial render라면, 화면에 필요한 DOM node를 생성한다.
- re-render라면, 이전 render와 비교했을 때 달라진 property 들을 계산한다.

#### commit

- rendering 이후, React가 DOM을 수정하는 과정이다.

- initial render라면, appendChild 같은 DOM API를 이용해 render 과정에서 만든 DOM node를 화면에 추가한다.
- re-render라면, 최근의 rendering output 결과를 반영할 수 있도록 DOM을 수정한다.

### 예시 코드

```tsx
import { Component, ErrorInfo, ReactNode, useState } from "react";

type ErrorBoundaryProps = {
  children?: ReactNode;
  fallback: ReactNode;
};

type ErrorBoundaryState = {
  hasError: boolean;
};

/* 
   error boundary 컴포넌트를 작성하려면, 
   static getDerivedStateFromError 메서드를 추가해야 한다.
   
   선택적으로 componentDidCatch 메서드도 추가할 수 있다.
*/
class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState;

  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = {
      hasError: false,
    };
  }

  /*
    ErrorBoundary 컴포넌트의 child 컴포넌트에서 에러가 발생하면,
    React가 이 메서드를 호출한다.

    에러가 발생했을 때, ErrorBoundary 컴포넌트의 상태를 변경해
    유저에게 에러 메시지를 표시할 수 있게 해 준다.
  */
  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true };
  }

  /*
    마찬가지로 ErrorBoundary 컴포넌트의 child 컴포넌트에서 에러가 발생하면,
    React가 이 메서드를 호출한다.
    
    static getDerivedStateFromError 메서드가 순수함수여야 하므로,
    에러를 기록하는 외부 서비스를 활용하는 side effect를 수행하기 위해서
    componentDidCatch 메서드를 작성한다.
  */
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.log("error:", error);
    console.log("errorInfo:", errorInfo);
  }

  render() {
    if (this.state.hasError) {
      // 에러가 발생한 상태라면, prop으로 전달받은 fallback UI를 표시한다.
      return this.props.fallback;
    }

    return this.props.children;
  }
}

type DivisionResultProps = {
  dividend: number;
  divisor: number;
};

function DivisionResult({ dividend, divisor }: DivisionResultProps) {
  if (divisor === 0) {
    throw new Error("Not divisible by zero.");
  }
  const result = dividend / divisor;
  return <p>{`${dividend} / ${divisor} = ${result}`}</p>;
}

export default function App() {
  const [number, setNumber] = useState(1);

  const handleClickToggleButton = (): void => {
    setNumber((prevNumber) => (prevNumber + 1) % 2);
  };

  return (
    <ErrorBoundary fallback={<p>Something went wrong</p>}>
      <DivisionResult dividend={10} divisor={number} />
      number toggle button:
      <button type="button" onClick={handleClickToggleButton}>
        {number}
      </button>
    </ErrorBoundary>
  );
}
```

- ErrorBoundary 컴포넌트를 class 컴포넌트로 작성했다.

  - 아직 error boundary 역할을 하는 컴포넌트를 function 컴포넌트로 작성하는 방법은 없다.
  - react-error-boundary 패키지를 사용하면 class 컴포넌트 형태의 error boundary를 직접 작성하지 않아도 된다.

- 나누어지는 수 dividend와 나누는 수 divisor를 prop으로 받아서 나누기 결과를 표시하는 DivisionResult 컴포넌트를 정의했다.

  - JavaScript에서는 `0`으로 나누어도 `Infinity`라는 결과를 얻을 수 있지만, 일부러 에러를 던지도록 만들었다.

- 작성한 ErrorBoundary 컴포넌트로 rendering 과정에서 에러가 발생할 수 있는 DivisionResult 컴포넌트를 감쌌다.
  - divisor에 `0`이 전달되어 DivisionResult 컴포넌트가 render(호출) 될 때 에러가 발생하면, ErrorBoundary의 fallback prop에 전달한 UI가 표시된다.

## react-error-boundary 패키지 사용

class 컴포넌트 형태로 error boundary를 작성하기 싫다면, react-error-boundary 패키지를 사용해도 된다.

### 예시 코드

```tsx
import { useState } from "react";
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";

type DivisionResultProps = {
  dividend: number;
  divisor: number;
};

function DivisionResult({ dividend, divisor }: DivisionResultProps) {
  if (divisor === 0) {
    throw new Error("Not divisible by zero.");
  }
  const result = dividend / divisor;
  return <p>{`${dividend} / ${divisor} = ${result}`}</p>;
}

/*
  react-error-boundary 패키지가 제공하는 ErrorBoundary 컴포넌트에 
  prop으로 전달할 Fallback 컴포넌트를 정의한다.
  
  발생한 error 객체와 
  ErrorBoundary의 상태를 초기화하는 resetErrorBoundary 함수를 prop으로 받는다.
  
  resetErrorBoundary 함수를 이용해 
  재시도(error boundary 상태를 초기화)하는 버튼을 만들 수 있다.
  
  유저에게 에러를 복구할 수 있는 방법을 제공할 수 있다.
*/
function Fallback({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert">
      <p>Something went wrong:</p>
      <pre>{error.message}</pre>
      <button type="button" onClick={resetErrorBoundary}>
        Try again
      </button>
    </div>
  );
}

export default function App() {
  const [number, setNumber] = useState(1);

  const handleClickToggleButton = (): void => {
    setNumber((prevNumber) => (prevNumber + 1) % 2);
  };

  const handleError = (
    error: Error,
    info: { componentStack: string }
  ): void => {
    console.log("error:", error);
    console.log("errorInfo:", info);
  };

  const handleReset = (): void => {
    setNumber(1);
  };

  return (
    <ErrorBoundary
      /* 
        에러 발생 시 표시할 fallback 컴포넌트를 전달. 
      */
      FallbackComponent={Fallback}
      /* 
        componentDidCatch 메서드 같이, 에러 발생 시 호출될 callback을 전달할 수 있다. 
      */
      onError={handleError}
      /*
        (fallback 컴포넌트에서 resetErrorBoundary 함수가 호출되어)
        ErrorBoundary의 상태가 초기화될 때 호출될 callback을 전달할 수 있다.
     
        ErrorBoundary의 상태가 초기화되어도,
        number state 값이 그대로 0이면 rendering 과정에서 에러가 다시 발생한다.
      
        이를 방지하기 위해서 ErrorBoundary 상태가 초기화될 때,
        이후 rendering에서 에러가 발생하지 않도록 number state를 1로 설정하는 함수를 전달했다.
      */
      onReset={handleReset}
    >
      <DivisionResult dividend={10} divisor={number} />
      number toggle button:
      <button type="button" onClick={handleClickToggleButton}>
        {number}
      </button>
    </ErrorBoundary>
  );
}
```

- 직접 error boundary class 컴포넌트를 작성할 필요가 없다.
- react-error-boundary가 제공하는 ErrorBoundary 컴포넌트를 사용하면 된다.
  - fallback 컴포넌트, 에러 발생 시 호출하고 싶은 callback을 prop으로 전달하면 된다.
- 에러 복구를 쉽게 구현할 수 있게 도와준다.
  - fallback 컴포넌트에서 ErrorBoundary의 상태를 초기화하는 방법을 제공한다. (`resetErrorBoundary`)
  - ErrorBoundary가 초기화되었을 때, 에러를 발생시킨 state를, 에러를 발생시키지 않도록 변경할 수 있는 callback도 설정할 수 있다. (`onReset` prop)

## To-Do Player에 적용

- 앱이 복잡하지 않아서 하나의 global error boundary를 사용하기로 했다.

- fallback 컴포넌트에서는 **에러 메시지**와 **에러를 복구하고 홈페이지로 이동하는 버튼**을 표시했다.

### `GlobalErrorBoundary`

```tsx
import { type ReactNode } from "react";
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";
import { Button, Center, Container, Flex, Text } from "@chakra-ui/react";
import { useNavigate } from "react-router-dom";

type Props = {
  children: ReactNode;
};

function FallbackPage({ resetErrorBoundary }: FallbackProps) {
  const navigate = useNavigate();

  // 홈페이지로 이동 버튼을 클릭하면...
  const handleClickRecoverButton = () => {
    // ErrorBoundary를 초기화하고,
    resetErrorBoundary();
    // 홈페이지(/)로 이동시킨다.
    navigate("/");
  };

  return (
    <Container maxW="container.xl">
      <Center minHeight="100vh">
        <Flex
          role="alert"
          flexDirection="column"
          rowGap={4}
          p={4}
          m={4}
          borderWidth="thin"
          rounded="md"
        >
          <Text>
            알 수 없는 <Text as="strong">에러</Text>가 발생했습니다. <br />
            에러가 계속 발생하면, To-Do Player 팀으로 문의해 주세요.
          </Text>
          <Button
            type="button"
            onClick={handleClickRecoverButton}
            alignSelf="center"
          >
            홈페이지로 이동
          </Button>
        </Flex>
      </Center>
    </Container>
  );
}

export default function GlobalErrorBoundary({ children }: Props) {
  return (
    <ErrorBoundary FallbackComponent={FallbackPage}>{children}</ErrorBoundary>
  );
}
```
