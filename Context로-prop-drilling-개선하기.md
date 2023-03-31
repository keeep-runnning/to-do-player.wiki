## Context 필요성

### 상황

- UI 트리 최상단의 TasksManager 컴포넌트는 할 일 관련 state를 useReducer hook으로 관리한다.

- TasksManager 컴포넌트는 자신의 아래에 있는 컴포넌트가 원하는 데이터를 props로 전달한다.

- 자신이 직접 사용하지 않지만, 아래에 있는 컴포넌트가 사용한다는 이유로 prop을 받아서 아래로 전달하는 컴포넌트가 생겼다. (`prop drilling`이 발생했다.)
  - 예를 들면, `TasksManager` -> `SelectedTaskDetail` -> `UpdateSelectedTaskFormModalOpenButton` -> `UpdateSelectedTaskForm` 순서로 dispatch 함수가 prop으로 전달된다.
  - 중간에 있는 `SelectedTaskDetail`, `UpdateSelectedTaskFormModalOpenButton` 컴포넌트는 `UpdateSelectedTaskForm` 컴포넌트가 `TasksManager` 컴포넌트에서 만들어진 dispatch 함수를 사용한다는 이유로, dispatch를 prop으로 받고, prop으로 전달해야 한다.

### Context의 활용

- Context는 컴포넌트가 트리 상에서 자신의 아래에 있는 컴포넌트에 데이터를 전달하는 방법이다.

- Context는 **props를 사용하지 않고도** 컴포넌트 간에 데이터를 전달하는 방법이다. 따라서 중간에 위치한 컴포넌트들은 자신들이 사용하지 않는 prop을 받아서 전달할 필요가 없다.

- 앱이 복잡해지면서 점점 UI 트리의 위쪽에 위치한 컴포넌트가 state 관리를 하게 된다. 그리고 위쪽에 위치한 컴포넌트와 멀리 떨어진 아래쪽의 컴포넌트가 해당 state를 변경하길 원하기도 한다. 이러한 상황에서 Context를 사용하면 prop을 사용할 때보다 편하게 state, state 변경 함수, 필요한 데이터 등을 아래쪽에 위치한 컴포넌트에 전달할 수 있다.

## 구현

### Context 생성

```tsx
const TasksContext = createContext<Tasks | null>(null);
const TasksDispatchContext = createContext<Dispatch<TasksAction> | null>(null);
```

- createContext를 호출해 Context 객체를 생성한다.
- createContext에 argument로 기본값을 전달한다. 특별히 의미 있는 기본값이 없다면 `null`로 설정한다.
  - Context를 제공하지 않았는데, useContext를 사용한 경우 참조되는 값이 기본값이다.
- TasksContext는 tasks 관련 state를 제공할 Context이다.
- TasksDispatchContext는 tasks 관련 state를 변경할 수 있는 dispatch 함수를 제공할 Context이다.

### Context Provider 정의

```tsx
export function TasksProvider({ children }: TasksProviderProps) {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);

  return (
    <TasksContext.Provider value={tasks}>
      <TasksDispatchContext.Provider value={dispatch}>
        {children}
      </TasksDispatchContext.Provider>
    </TasksContext.Provider>
  );
}
```

- Context 객체는 Provider 컴포넌트를 제공한다.
- Provider 컴포넌트의 `value prop`에 Provider 하위 컴포넌트와 공유할 데이터를 전달한다.

### Context Provider 사용

```tsx
export default function Tasks() {
  return (
    <TasksProvider>
      <Grid gap={4} templateColumns={{ md: "repeat(3, 1fr)" }}>
        <Flex direction="column" rowGap={4}>
          <ButtonGroup alignSelf="flex-end">
            <AddTaskFormModalOpenButton />
          </ButtonGroup>
          <SelectedTaskDetail />
        </Flex>
        <GridItem colSpan={{ md: 2 }}>
          <TaskListTabs />
        </GridItem>
      </Grid>
    </TasksProvider>
  );
}
```

TasksContext와 TasksDispatchContext가 제공하는 데이터가 필요한 컴포넌트를 TasksProvider로 감싼다.

### useContext로 Context가 제공하는 데이터 얻기

```tsx
const tasks = useContext(TasksContext);
const dispatch = useContext(TasksDispatchContext);
```

Context가 제공하는 데이터를 원하는 컴포넌트에서, useContext를 통해 데이터에 접근할 수 있다.

### 편의를 위한 custom hook 정의

```tsx
export function useTasks(): Tasks {
  const tasks = useContext(TasksContext);

  if (tasks === null) {
    throw new Error("useTasks has to be used within TasksContext.Provider");
  }

  return tasks;
}

export function useTasksDispatch(): Dispatch<TasksAction> {
  const dispatch = useContext(TasksDispatchContext);

  if (dispatch === null) {
    throw new Error(
      "useTasksDispatch has to be used within TasksDispatchContext.Provider"
    );
  }

  return dispatch;
}
```

- 매번 Context를 전달하면서 useContext를 직접 호출할 필요가 없다.

- Context가 제공하는 값이 기본값, null인 경우, 적절한 Provider 내에서 해당 custom hook을 호출해야 한다는 에러를 던진다. 또 null check 가 되는 효과도 있어서, useTasks, useTasksDispatch hook을 통해 얻은 데이터가 null이 아님이 확실하다.

## TasksContext, TasksDispatchContext로 분리한 이유 (두 개의 Context를 사용한 이유)

- 한 개의 Context로 tasks state와 dispatch를 묶어서 제공해도 된다.

- **Context가 제공하는 데이터가 변경되면, useContext로 해당 Context의 데이터를 참조하는 컴포넌트들이 re-rendering 된다.**

- tasks state와 dispatch 함수를 묶어서 하나의 객체로 제공하는 TasksAndDispatchContext를 정의했다면,
  - tasks state가 변경되면, 변경된 된 tasks state와 변화 없는 dispatch 함수를 묶은 새로운 객체가 TasksAndDispatchContext를 통해 공유될 것이다.
  - tasks state를 사용하지 않고 dispatch 함수로 state 변경만 하는 컴포넌트라도, `useContext(TasksAndDispatchContext)`를 통해 dispatch를 참조하고 있기 때문에, TasksAndDispatchContext가 제공하는 데이터가 변경되면 re-rendering 된다.
  - 이는 불필요한 re-rendering이다. state 변경만 하는 컴포넌트라서 tasks state가 변경되었을 때 re-rendering이 필요없다. 하지만 `useContext(TasksAndDispatchContext)`를 사용했다는 이유로 re-rendering 된다.

- 두 개의 Context를 사용하면 불필요한 re-rendering을 줄일 수 있다.
  - tasks state가 변경되면, 변경된 tasks state가 TasksContext를 통해 공유될 것이다.
  - tasks state를 사용하지 않고 dispatch 함수로 state 변경만 하는 컴포넌트는 `useContext(TasksDispatchContext)`는 사용하지만, `useContext(TasksContext)`는 사용하지 않기 때문에 TasksContext가 제공하는 데이터가 변경되어도 re-rendering 되지 않는다.
  - 즉, 불필요한 re-rendering이 발생하지 않는다.

## Context 도입 결과

- tasks와 관련된 컴포넌트의 props 정의가 깔끔해졌다.

- 자신이 사용하지 않는 prop인데도, 아래쪽의 컴포넌트를 위해서 위쪽의 컴포넌트로부터 prop을 받아서 아래로 전달하는 컴포넌트들이 없어졌다. 깔끔해졌다.
