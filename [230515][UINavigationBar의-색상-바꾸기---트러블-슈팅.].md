# UINavigationBar의 색상 바꾸기 - 트러블 슈팅.

어느 블로그 글에서 본 트러블 슈팅 과정에서 본 것을 토대로 말씀드리겠습니다 🙂

Xcode 13 + iOS 15에서 Navigation Bar의 tintColor이 적용이 되지 않을 때 해결하는 방법이였어요.

먼저 코드를 봐볼게요

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
  // Override point for customization after application launch.
  UINavigationBar.appearance().isTranslucent = false
  UINavigationBar.appearance().barTintColor = .lightGray

  return true
 }
```

위 코드와 같이 **AppDelegate**에서 **barTintColor**로 색을 지정해 주었네요.

iOS 14에서 실행 사진과 15사진을 비교해보면 차이를 볼 수 있어요.

![](https://hackmd.io/_uploads/ryJlq3RNn.png)


iOS 14에서는 정상적으로 나오던 색이 iOS 15에서는 검정색으로 나오네요 ㅠㅠ

Debug View Hierarchy로 봐볼까요?

![](https://hackmd.io/_uploads/BkngcnCEn.png)


완전히 사라진 줄 알았던 Navigation Bar가 살아있는 것을 확인할 수 있습니다 🙂

---

## 이유

반투명 여부에 관련된 **isTranslucent 설정이 false로 지정된 것이 원인이였어요.**

따따디씨21(WWDC21)에서 아래와 같은 글이 있었어요.

![](https://hackmd.io/_uploads/ryhZqnANh.png)


이로 인하여 UIKit(Navigation Bar)의 기능 확장으로 인하여 사양이 바뀌게 되었고 기존 방식을 사용할 수 없게 된것이 이유였죠.

---

## 트러블 슈팅

**UINavigationBarAppearance**를 사용하는 것으로 해결이 가능했습니다.

[Apple Developer Forum](https://developer.apple.com/forums/thread/682420?answerId=678641022#678641022)에서도 이와 같은 내용이 올라와 있네요.

일단 아래와 같은 코드로 트러블 슈팅이 가능합니다.

- 먼저 appearance 인스턴스를 생성 후, **background 색상을 지정합니다.**
- **scrollEdge는** 스크롤 하기 전, **standard**는 스크롤 하는 중인 상태를 나타냅니다.

```swift
let appearance = UINavigationBarAppearance()
appearance.configureWithOpaqueBackground()
appearance.backgroundColor = UIColor.systemBackground
UINavigationBar.appearance().standardAppearance = appearance
UINavigationBar.appearance().scrollEdgeAppearance = appearance
```

그러면 아래의 스크린 샷과 같이 Navigation Bar의 색상이 정상적으로 나타나는 것을 확인할 수 있습니다 🙌

![](https://hackmd.io/_uploads/B1Rf9hAV2.png)


---

## 트러블 슈팅 - Storyboard를 사용할 경우

아래 스크린 샷과 같이 체크를 하면 위에 적었던 코드와 동일하게 구현이 가능합니다.

![](https://hackmd.io/_uploads/SkYQ930Vh.png)
