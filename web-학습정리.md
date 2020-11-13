## web 학습정리

### Backend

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

<details>

### Frontend

<summary>아토믹 디자인</summary>

### 개념
- 컴포넌트 기반의 개발에서 적절하게 사용될 수 있는 디자인 패턴
- 컴포넌트를 단위 별로 분류하여 결합하는 방식의 디자인 패턴
- Atoms -> Molecules -> Organisms -> Templates -> Pages

### 1. Atoms
- 더이상 분해할 수 없는 요소
- 버튼, 텍스트 입력 등 가장 작은 단위의 컴포넌트

### 2. Molecules
- 2개 이상의 원자 (Atom)으로 구성되는 컴포넌트

### 3. Organisms
- Atom, Molecule 또는 다른 organism 등으로 구성된 비교적 복잡한 컴포넌트

### 장점
- 컴포넌트를 개발 후에 테스트할 수 있고, 스타일북 등과 같은 도구들을 활용하여 확인할 수 있다.
- 통합 개발을 할 때, 백엔드 어플리케이션 로직에 의존하지 않는다.
- 컴포넌트를 재사용하기 때문에 디자인의 일관성을 지킬 수 있다.

### 실제 사용하면서 느낀 점..
- 단위가 커질수록 재사용 컴포넌트의 의미가 줄어드는 느낌이었다.

</details>