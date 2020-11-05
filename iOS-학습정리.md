# 📚 iOS 학습정리

그 날 구현하면서 배운 것 혹은 진행 과정들을 다시 공부할 수 있도록 자유롭게 정리하는 곳

## 💡 공통
### 코딩 컨벤션
기본적으로 아래 참고링크를 준수하되, 추가적으로 논의할 것이 있는 경우 별도 기재

참고링크: [링크](https://github.com/uxight/swift-style-guide#correctness)

- A. **final:** final 이 붙지 않은 경우 메서드 테이블에서 찾아보고 호출하기 때문에 오버헤드 발생하는 반면, final 이 붙은 클래스의 메서드는 스태틱 디스패치가 되어 바로 호출
  - 한글: [링크](https://mildwhale.github.io/2020-01-31-increasing-performance-by-reducing-dynamic-dispatch/)
  - 스택오버플로우: [링크](https://stackoverflow.com/questions/46049783/what-is-the-difference-between-final-class-and-class/46050573)

- B. 반환 값이 있는 메소드를 명명할 때는 getData() 대신 **data() 로 명사형**으로 작성하는 것을 지향한다.
 
- C. 딕셔너리 혹은 배열 타입의 프로퍼티 선언 시, 타입을 명시해주고, 빈 배열이나 빈딕셔너리 값을 할당하는 형태를 지향한다.
  - 🙆 : `let dictionary : [Int: String] = [:]` / `let array : [String] = []** 형태를 사용한다.`
  - 🙅 :  `let dictionary = [Int: String]()` / `let array = [String]()`

- D. `// MARK : -`, `// TODO:`, `// FIXME:` 를 적극 활용한다.
  - 참고 링크: https://stackoverflow.com/a/35963262

- E. 클래스, 함수, 익스텐션, 프로토콜 블럭 내에 첫줄을 띄운다. 이 편이 코드가 너무 응집되어 있는 느낌을 줄일 수 있다.  

## 2020/10/27 

- **카카오의 OAuth 구현 방법**
  - [링크](https://developers.kakao.com/docs/latest/ko/kakaologin/common)

- **애플 로그인**
    1. 절차는 간단하게 아래 방법을 따라하면 되며, 다만 얻은 Fullname, Email 정보는 최초 로그인 시에만 얻을 수 있음. 이후에는 nil 값으로 받음
    2. 방법: [링크](https://jinnify.tistory.com/72)
    3. 문서: [링크](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_rest_api/authenticating_users_with_sign_in_with_apple)


- **깃허브 로그인**
    1. 절차: code 얻고 → 그 code 로 accessToken 요청 → user 정보 요청(받은 data에 아이디, 이메일 등 정보 있음)
    2. 방법
      - 1. 블로그: [링크](https://eunjin3786.tistory.com/211)
      - 2. 공식문서: [링크](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/)

- **info.plist 옮기기**
  - [링크](https://gwangyonglee.tistory.com/39)

- **Token Key 를 어디에다 저장하는게 좋을까 ?**

  - [스택오버플로 링크](https://stackoverflow.com/questions/16795506/storing-authentication-tokens-on-ios-nsuserdefaults-vs-keychain)
    UserDefaults vs keychain


## 2020/10/28

- **escaping closure 꿀팁**
  1. non-escaping closure 로 선언한 completionhandler 를 escaping closure 에(URLsession 의 콜백블록같은) 넣으면
Escaping closure captures non-escaping parameter 'completionHandler' 라면서 컴파일 에러가 발생한다.
  2. completionhandler 를 optional 로 선언해주면 자동으로 escaping 이 붙는다.
  3. [스택오버플로 링크](https://stackoverflow.com/questions/39618803/swift-optional-escaping-closure-parameter/39846519#39846519)

- **Property Wrapper**
  1. [링크](https://unnnyong.me/2020/05/11/swift-property-wrapper-%EA%B7%B8%EB%A6%AC%EA%B3%A0-userdefaults%EC%97%90%EC%84%9C%EC%9D%98-%ED%99%9C%EC%9A%A9/)
  2. Property wrapper 를 활용하면 여러 class 혹은 struct 에서 반복적으로 해줘야하는 랩핑을 통일할 수가 있다.


## 2020/10/29

- **데이터 필터링 client side vs server side**
    - [링크](https://stackoverflow.com/questions/8368002/search-filter-should-i-do-it-client-side-or-server-side)
    - **client side:**  모든 issue 데이터를 한꺼번에 보내줘야 client 에서 filtering 가능하다. 네트워크로 request 를 자주 하지 않게 되기 때문에 데이터가 절약된다는 장점이 있겠지만, 아무래도 모든 연산을 client 에서 하다보니 배터리 측면, 속도 측면에서 불리할 것으로 예상된다.
    - **Server side:** server side 에서 하게 되면 모든 데이터를 한꺼번에 줄 수도 있지만 page형식으로 줄 수도 있게 된다. 또한 Server Query 가 기본적으로 client 에서 처리하는 것보다 빠르기 때문에 데이터의 양이 많아질 수록 속도 측면에서 더 유리하다.
    - 그리고 server 에서 filtering 하는 로직을 담당하므로 web, ios 등 클라이언트 단의 코드가 줄어들어 전체 서비스가 가지게 되는 로직의 총량이 줄어들지 않을까 생각이 들기도 한다.

- **Static Cell 을 가지는 TableView 는 UITableViewController 를 상속한 객체에서만 동작 가능**
  - 따라서 아래와 같이 UITableViewController 를 상속한 객체를 Container View 에 담아서(embed) 보여주는 구조를 이용하는 것이 좋다
  - 코드로 하는 방법: [https://velog.io/@cskim/Static-Tableview를-ViewController에-추가하기](https://velog.io/@cskim/Static-Tableview%EB%A5%BC-ViewController%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)
  - 스토리보드로 하는 방법: [https://fluffy.es/static-table-view/](https://fluffy.es/static-table-view/)

![https://user-images.githubusercontent.com/20080283/97524927-095b8800-19e9-11eb-90af-cd59856fccaf.png](https://user-images.githubusercontent.com/20080283/97524927-095b8800-19e9-11eb-90af-cd59856fccaf.png)

- **Merge conflicts  해결 방법**
  - 1. **project.pbxproj:** [링크](https://isjang98.github.io/blog/Merge-conflicts-project-pbxproj)
  - 2. **스토리보드**: 담당한 스토리보드 별로 .storyboard 를 별도로 만들어 모듈화하고 다른 .storyboard 를 변경하지 않는다.
    - 스토리보드끼리 연결하는 방법: [링크](https://medium.com/@michael.gage.miles_73945/how-to-segue-to-a-different-storyboard-swift-ios-d9744eb6d808)

#### 모듈화한 스토리보드 파일(.storyboard) 연결하는 방법 (링크 참고해서 재정리)
1. 스토리보드 파일(.storyboard) Segue 로 연결
  -1. storyboard reference 를 만든 다음, 원하는 버튼(Filter) 누르고 storyboard reference 로 control + 드래그
<img src="https://i.imgur.com/QEQqkdR.png" width="55%">

  -2. storyboard reference 에서 가고자 하는 .storyboard 파일의 이름 및 init ViewController 의 storyboard id 를 넣어주면 끝.
<img src="https://i.imgur.com/Lk5aYjw.png" width="55%">

2. 스토리보드 파일(.storyboard) 코드로 연결
~~~
let storyboard = UIStoryboard(name: "넘어가고자 하는 스토리보드 파일(.storyboard)의 이름", bundle: nil)
let viewController = storyboard.instantiateViewController(withIdentifier: "넘어가고자 하는 스토리보드 파일의 init viewcontroller의 storyboard id")  
~~~


## 2020/10/30
- **네트워크 레이어 만들기**

1. 함수에 제네릭을 사용하여 decode 를 GithubOAuthManager 가 아닌 네트워크 레이어 안에서 해줄 수 있게 됐다. 

2. Result 를 써서 별도로 Result 타입을 만들 필요도 없고, 성공/실패 여부를 명시적으로 구별(.success, .failure) 하고 enum 에 인자로 담아서 응답처리(200/300/400/500 코드) 를 편하게 구현할 수 있다.

Result 예시: [링크](https://eunjin3786.tistory.com/47) 

<img src="https://i.imgur.com/ygEzhGN.png" width="55%">

3. 결과적으로 위 사진과 같이 각 객체는 **단일 책임(SRP)** 만 가지게 된다. 

~~~
- GithubOAuthManger: Github API 에서 요구하는 절차를 명세(code→access token)
- GithubAPI: Github API 에서 요구하는 API 조건 명세(method, query, header, body)
- Router: EndPoint 와 직접 상호작용하는 역할을 수행한다.
    1. Endpoint 를 open 할 수 있다.
    2. EndPoint 를 request 한 후 받은 데이터를 Decoding 하여 반환하는 역할을 수행한다.
// 기존 GithubOAuthManager 는 자기가 절차도 명세하고 API 조건도 명세하고 데이터를 Decoding 하는 역할까지 맡았음
~~~

4. 전체 구조
![image](https://user-images.githubusercontent.com/20080283/97774670-32bd1500-1b9d-11eb-9dff-ec43e44936a7.png)

- BackEndOAuthManager & BackEndAPIManager 나눈 이유
  - 1. BackEndOAuthManager 는 로그인 할 때를 제외하면 더 이상 사용하지 않는 반면,
  - 2. BackEndAPIManager 는 로그인 이후 계속 사용하게 되서 분리
  - 3. 실제로 카카오 SDK 도 AuthApi / UserApi 로 객체를 분리하여 사용
- [링크](https://developers.kakao.com/docs/latest/ko/kakaologin/ios)
![image](https://user-images.githubusercontent.com/20080283/97774683-51bba700-1b9d-11eb-8c09-fee42ae7c4c6.png)
![image](https://user-images.githubusercontent.com/20080283/97774694-5c763c00-1b9d-11eb-8815-7c1fcb21d2c2.png)


참고한 자료: [링크](https://medium.com/flawless-app-stories/writing-network-layer-in-swift-protocol-oriented-approach-4fa40ef1f908)

---
## 2020/11/02

### setNeedsLayout(), layoutIfNeeded(), layoutSubviews() 와의 인사 (궁금증이 완전히 해소되지 않아 추후에 야크셰이빙 필요)

컬렉션 뷰를 사용하고 있는데, 분명 UICollectionViewFlowLayout 객체에서 itemSize를 collectionView.bounds.size.width 로 설정해주어도 iPhone 8에서는 cell이 잘리는 현상이 생겼다.

알고보니 collectionView 레이아웃이 viewDidLoad에서 설정이 되고, 그 다음에 autolayout 부분이 설정되기 때문에, viewDidLoad에서 이미 collectionView의 사이즈로 고정이 된것이다. ViewDidLoad에서 collectionView의 사이즈는 스토리보드의 사이즈를 따라가고, 스토리보드에는 view as iPhone 11 값으로 설정되어있기 때문에 cell의 width도 자연스럽게 크게 고정되는 것이다.

내가 기존에 원하는 대로 cell이 화면에 딱 들어가도록 하려면 다음 update cycle까지 기다려야한다. 왜냐하면 collectionView는 다음 updateCycle이 되서야 뷰가 변경되었다는 것을 감지하고 layoutSubviews이 호출될 때 레이아웃을 업데이트 해줄 것이기 때문이다. 그러나 다음 updateCycle 까지 기다리지 않고 바로 레이아웃을 업데이트 해주고 싶으면 layoutIfNeeded 를 호출하여 layoutSubViews를 즉시 호출하는 방법이 있다. 이렇게 하면 현 updateCycle에서 레이아웃 업데이트가 반영되는 것이다. 

<img src="https://user-images.githubusercontent.com/46217844/97843717-223ba480-1d2d-11eb-8ac7-81423acfd26f.png" width="300" display="inline" />
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbffwOJ%2FbtquCjjRYCt%2FtxJhV4xGsln5dP4YRxVQ70%2Fimg.png" width="650" display="inline" />

setNeedsLayout()

- 다음 update cycle에 subview를 그려주도록 명시하는 메서드. 비동기 작업이기 때문에 바로 return한다. 다음 update cycle에 반영이 되기 때문에 언제가 될지 모른다.
- 애플 문서에서는 해당 메서드를 메인 스레드에서 호출하도록 하라고 한다. 그리고 즉시 반영되지 않는다고 한다. 뷰 및 레이아웃을 새로 그려주는 작업을 모두 한번에 하도록 하기 위해 사용한다고 한다. 이 방법이 퍼포먼스적으로 더 좋다고 한다.

layoutIfNeeded()

- 위와는 반대로 동기적 작업이고 레이아웃 변화를 다음 update cycle을 기다리지 않고 뷰에 즉시 반영하도록 한다. 이 메서드가 실행이 완료된 시점에는 모든 레이아웃에 변경사항이 반영된다. 

참고 문서: 
1. https://abhimuralidharan.medium.com/ios-swift-setneedslayout-vs-layoutifneeded-vs-layoutsubviews-5a2b486da31c
2. https://baked-corn.tistory.com/105
3. https://ontheswift.tistory.com/20
4. https://medium.com/@varunrathi28/ios-setneedslayout-vs-layoutifneeded-ceb1c8335abe
---


## 2020/11/05

#### PR 충돌 해결법
두 PR 모두 conflict 메시지가 발생해서 conflict 가 난 브랜치에 들어가서 pull 을 하는 방식으로 이를 해결해보고자 했습니다.
pull 할 시 자동병합 실패 메시지가 뜨면서 프로젝트가 안들어가지고 같은 파일들이 2개씩 생겨서 당황했는데, 아마 두 브랜치의 파일들이 각각 적재된 것으로 보입니다.
신경쓰지 않고 conflict 난 파일만 수정한 다음 git add [해당 파일] or 소스트리에서 confict 아이콘이 있는 파일을 체크해서 스테이징 영역에 넣어서 커밋하면
해결할 수 있습니다. 현재 브랜치에 새로 추가된 파일이나 변경사항들은 나머지 conflict 나지 않은 것들이므로 이미 알아서 스테이징 영역에 들어와있습니다. 즉 따로 스테이징
영역에 추가하지 않아도 됩니다.

여기서 또 하나 발생한 문제는, pbxproj 파일을 저희가 gitattribute 에 추가해줘서인지 github conflict 목록에 pbxproj 가 있음에도 불구하고,
막상 로컬에서 pull 을 pbxproj 파일은 자동 병합 실패 목록에 뜨지 않습니다. 근데 이 때문에 문제가 생기게 됩니다.

아래에서 볼 수 있다시피 431번 째 줄부터 
~~~
sourceTree = "<group>";
};
~~~
가 누락이 된 걸 볼 수 있습니다. 매번 이렇게 에러가 난 곳을 찾아서 수정을 해줘야 하는거라면 차라리 gitattribute 를 제거해주고 충돌이 명시된 곳에 가서 찾는게 더 나을 것 같다는
생각이 들어 gitattribute 를 삭제했습니다.

<img width="1226" alt="스크린샷 2020-11-05 오후 1 27 39" src="https://user-images.githubusercontent.com/20080283/98198074-7f249e00-1f6b-11eb-8929-1bc05d9181a6.png">

