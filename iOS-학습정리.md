## 2020/10/27 

- **카카오의 OAuth 구현 방법**
  - [링크](https://developers.kakao.com/docs/latest/ko/kakaologin/common)

- **애플 로그인**
    1. 절차는 간단하게 아래 방법을 따라하면 되며, 다만 얻은 Fullname, Email 정보는 최초 로그인 시에만 얻을 수 있음. 이후에는 nil 값으로 받음
    2. 방법: [링크](https://jinnify.tistory.com/72)
    3. 문서: [https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_rest_api/authenticating_users_with_sign_in_with_apple](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_rest_api/authenticating_users_with_sign_in_with_apple)


- **깃허브 로그인**
    1. 절차: code 얻고 → 그 code 로 accessToken 요청 → user 정보 요청(받은 data에 아이디, 이메일 등 정보 있음)

    2. 방법 

    - 블로그: [https://eunjin3786.tistory.com/211](https://eunjin3786.tistory.com/211)
    - 공식문서: [https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/)

- **info.plist 옮기기**

    [https://gwangyonglee.tistory.com/39](https://gwangyonglee.tistory.com/39)

- **Token Key 를 어디에다 저장하는게 좋을까 ?**

    [https://stackoverflow.com/questions/16795506/storing-authentication-tokens-on-ios-nsuserdefaults-vs-keychain](https://stackoverflow.com/questions/16795506/storing-authentication-tokens-on-ios-nsuserdefaults-vs-keychain)

    UserDefaults vs keychain

    위 글에 따르면 token key 는 임시값이기 때문에 UserDefaults 에 넣어도 될 것 같기도 함.

## 2020/10/28

- **escaping closure 꿀팁**
- non-escaping closure 로 선언한 completionhandler 를 escaping closure 에(URLsession 의 콜백블록같은) 넣으면 Escaping closure captures non-escaping parameter 'completionHandler' 라면서 컴파일 에러가 뜸.
- completionhandler 를 optional 로 선언해주면 자동으로 escaping 이 붙음
- [https://stackoverflow.com/questions/39618803/swift-optional-escaping-closure-parameter/39846519#39846519](https://stackoverflow.com/questions/39618803/swift-optional-escaping-closure-parameter/39846519#39846519)
