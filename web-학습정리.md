## web 학습정리

<details>
<summary>OAuth</summary>

### 1. 역할

1. Resource Server : Git, Apple
2. Client : issueTracker server
3. Resource Owner : User

### 2. 등록

1. Client ID : 사용되는 Application의 아이디
2. Client Secret : 절대로 외부에 노출되어서는 안된다.
3. Authorized redirect URIs : Authorization code를 전달받을 주소

### 3. Resource Owner의 승인

1. 로그인 버튼 클릭했을 때 링크로 제공하기만 하면 된다.

    ```jsx
    https://resource_server/?client_id=1&scope=B,C&redirect_uri=https://client/callback
    ```

2. 로그인이 성공하면 Client id 가 같은지 확인한다.
3. client id가 가진 redirect URL과 비교 후 같으면 Resource Owner에게 scope에 해당하는 기능을 하는 할 수 있도록 Client에게 부여할 것인지 물어보는 메세지를 보낸다.
4. 허용하면 Resource Server는 user id와 scope를 저장한다.

### 4. Resource Server의 승인

1. authorization_code를 Owner에게 전송

    ```jsx
    Location : https://client/callback?code=3
    ```

2. Owner는 은밀하게 Client로 이동해서 Client가 authorization code를 갖게 된다
3. Client는 authorization code와 Client id/secret값을 Resource Server에게 전송
4. Resource Server는 code를 확인 후 client id, secret, url을 확인 후 액세스 토큰을 발급한다.

### 5. 액세스 토큰 발급

1. Resource Server와 Client의 authorization_code를 삭제 → 다시 인증을 안하기 위해
2. Resource Server는 Client에게 액세스 토큰을 전송

...

### 참고
- 생활코딩
</details>