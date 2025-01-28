# API 테스트 방법

## UI 접속

- 브라우저에서 `http://{서버주소}:{포트}/swagger-ui/index.html/` 주소로 접속한다.

## 탐지 시작

- 그림처럼 `plugin API v1` > `/api/v1/task/init` 탭을 펼치고 `Try it out` 버튼을 누른다.

![image](https://github.com/user-attachments/assets/9698e599-c544-42d6-a402-3bc6aacfa93a)


- `Request body`의 필드를 원하는 값으로 바꾸고, `Execute` 버튼을 누른다.
  - `timestamp`는 작성 시점으로 자동 생성된다.
  - `data` 필드에는 개행 문자 없이 한 줄로 작성해야 한다.

![image](https://github.com/user-attachments/assets/3ece4afe-7ecb-4755-9aef-3856ba0926d8)

- `Response body`에 토큰이 출력되면 이를 복사한다.

![image](https://github.com/user-attachments/assets/3805c1f2-1292-42a3-8c0c-d29a17db89ad)

## 결과 확인

- `/api/v1/task/progress` 탭을 펼치고 `Try in out` 버튼을 누른다.
- `token` 필드에 복사한 토큰을 입력하고 `Execute` 버튼을 누른다.

![image](https://github.com/user-attachments/assets/499eba6a-f274-4e1f-9bba-e3ecc9a06e16)

- `Response body`에 출력된 결과가 탐지 진행 상황 및 결과를 나타낸다.

![image](https://github.com/user-attachments/assets/aae8a3a5-d55f-4b93-a96b-76c5d5e7f353)






