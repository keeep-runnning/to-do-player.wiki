## 문제 상황

- 루트가 아닌, 존재하는, 유효한 페이지에서 `새로고침`하면, `404` 응답 페이지가 표시된다.
- 예를 들면, `fps-focus-plan-start.vercel.app/main`에서 `새로고침`하면, `404` 페이지가 표시된다.

## 문제 원인

- `webpack 개발 서버`를 사용할 때, `historyApiFallback: true`로 설정하지 않았을 때와 동일한 문제이다.

- `클라이언트`에서 `react router`로 `/main` 라우터를 정의했지만, `서버`에는 `/main` 라우터가 존재하지 않는다.
  - 그래서 `주소창`에 `/main`이라고 입력하면, `서버`에 `/main` 요청이 전송되고, `/main`을 처리할 수 있는 라우터가 서버에 없기 때문에 `404` 상태 코드로 응답하게 되어, 화면에 `404` 페이지가 표시된다.

## 해결 방안

- `vercel`의 공식문서에서 알려주는 `SPA fallback`을 설정하는 방법을 사용한다.
- 프로젝트 루트에 `vercel.json` 파일을 만들고, 다음 설정을 한다.
  - vercel.json

    ```json
    {
      "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
    }
    ```

- `vercel.json`: `vercel`의 기본 동작을 재정의 혹은 설정할 수 있는 파일
