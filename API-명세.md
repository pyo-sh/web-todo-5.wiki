# API 명세

## 카드 (/card)

- 카드 등록 (url: /, method: PUT)
    - request
    ```
    { title: "api 명세 작성", content: "작성하기 싫어요", author: "team5", board: 1 }
    ```

    - response
    ```
    { id: 1, message: "정상적으로 추가됐습니다." }
    ```

- 카드 삭제 (url: /:id, method: DELETE)
    - response
    ```
    { message: "정상적으로 삭제됐습니다." }
    ```

- 카드 수정 (url: /:id, method: PATCH)
    - request
    ```
    { title: "api 명세 작성", content: "작성하기 싫어요" }
    ```

    - response
    ```
    { message: "정상적으로 수정됐습니다." }
    ```

- 카드 이동 (url: /move, method: PATCH)
    - request
    ```
    { src, dest, target }
    ```

    - response
    ```
    { message: "정상적으로 이동했습니다." }
    ```

## 보드 (/board)

- 모든 보드 조회 (url: /all, method: GET)
    - response
    ```
    { boards: [] }
    ```

## 히스토리 (/history)

- 히스토리 조회 (url: /all?last={id}, method: GET)
    - response
    ```
    { histories: [] }
    ```