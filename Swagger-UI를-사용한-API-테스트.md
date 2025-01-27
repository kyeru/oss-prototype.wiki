# API 테스트 방법

## UI 접속

- 브라우저에서 `http://{서버주소}:{포트}/swagger-ui/index.html/` 주소로 접속한다.

## 탐지 시작

- 그림처럼 `plugin controller v1` > `/api/v1/detection/init` 탭을 펼치고 `Try it out` 버튼을 누른다.

![image](https://github.com/user-attachments/assets/009d0536-d9d8-44a0-82c8-88ba5866560a)

- `Request body`의 필드를 원하는 값으로 바꾸고, `Execute` 버튼을 누른다.
  - `timestamp`는 작성 시점으로 자동 생성된다.
  - `data` 필드에는 개행 문자 없이 한 줄로 작성해야 한다.

![image](https://github.com/user-attachments/assets/3188aeb4-3632-4738-b86b-4a96af573c37)

- `Response body`에 토큰이 출력되면 이를 복사한다.

![image](https://github.com/user-attachments/assets/0c4a9889-8dd0-4967-b345-c5ad261f1a08)

## 결과 확인

- `plugin controller v1` > `/api/v1/detection/progress` 탭을 펼치고 `Try in out` 버튼을 누른다.
- `token` 필드에 복사한 토큰을 입력하고 `Execute` 버튼을 누른다.

![image](https://github.com/user-attachments/assets/64a6115d-41c1-454b-8858-eb2596ed24c2)

- `Response body`에 출력된 결과가 탐지 진행 상황 및 결과를 나타낸다.

![image](https://github.com/user-attachments/assets/aba13f72-8a43-40cd-9866-9bf7bfc5f8af)






