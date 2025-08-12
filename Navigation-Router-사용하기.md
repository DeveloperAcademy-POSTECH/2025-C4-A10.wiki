# 1. Router 만들기

NavigationRouter에 Destinations는 push pop을 통해 네비게이션이 이동

```swift
import Foundation

final class NavigationRouter<T: NavigationDestination>: ObservableObject {
    @Published var destinations: [T]
    
    init(destinations: [T] = []) {
        self.destinations = destinations
    }
    
    func push(to view: T) {
        destinations.append(view)
    }
    
    func pop() {
        _ = destinations.popLast()
    }
    
    func popToRootView() {
        destinations = []
    }
}

typealias OnboardingNavigationRouter = NavigationRouter<StartNavigationDestination>
typealias MainNavigationRouter = NavigationRouter<MainNavigationDestination>
```

<br><br><br>

# 2. Destination 만들기

> 화면이 이동할 View들을 미리 Enum을 통해 정의
> 

화면 분기가 두개가 있거나 

Main → 메인 기능이 RootView고 화면 이동 처리

Start → 처음 시작(로그인 등)이 RootView고 화면 이동 처리

<aside>
💡

만약 분기가 두개가 아니거나 RootView가 두개가 필요한게 아니면 하나의 Destination 사용하기

</aside>

```swift
protocol NavigationDestination: Hashable {}

// MARK: Onboarding
enum StartNavigationDestination: NavigationDestination {
    case login
    case inputCode
    case feedbackWrite(code: String)
    case feedbackWriteComplete
}

// MARK: Main
enum MainNavigationDestination: NavigationDestination {
    case channelDetail(channelItem: FeedbackChannel)
    case channelEdit(channelItem: FeedbackChannel)
    case feedbackDetail(feedback: Feedback)
    case inputCode
    case feedbackWrite(code: String)
    case feedbackWriteComplete
    case feedbackChannelCreate
    case feedbackChannelCreateComplete(channelID: String)
}

```

<br><br><br>

# 3. Destination에서 선언된 View들을 이동할 곳을 정의해주기

위 Destination Enum에 따라 이동할 View들을 Switch Case문으로 미리 정의해두기

<aside>
💡

혹시 이동때 데이터가 필요하면 아래와 같이 변수를 사용

</aside>

```swift
import SwiftUI

struct MainNavigationRoutingView: View {
    
    @State var destination: MainNavigationDestination
    
    var body: some View {
        Group {
            switch destination {
            case .channelDetail(let channelItem):
                ChannelDetailView(channelItem: channelItem)
            case .channelEdit:
                ChannelEditView()
            case .feedbackDetail:
                FeedbackDetailView()
            case .inputCode:
                InputCodeView()
            case .feedbackWrite:
                FeedbackWriteView()
            case .feedbackWriteComplete:
                FeedbackWriteCompleteView()
            case .feedbackChannelCreate:
                ChannelCreateView()
            case .feedbackChannelCreateComplete(let channelID):
                ChannelCreateCompleteView(channelID: channelID)
            }
        }
    }
}
```

<br><br><br>

# 4. 제일 상위 View에서 NavigationStack을 선언하고 사용하기

위에서 선언한 Destination을 들고와서 View에 삽입하기

1. router를 제일 상위 View에서는 StateObject로 만들기
2. NavigationStack 선언
3. 해당 Stack의 Path를 해당 선언한 Destinations로 설정
4. navigationDestination을 3번에서 선언한 destination을 매개변수로 넣어주기
5. environmentObject로 하위 View들도 router를 사용할 수 있도록 넣어주기

```swift
struct MainView: View {
    @StateObject var router: MainNavigationRouter
    
    init() {
        _router = StateObject(wrappedValue: MainNavigationRouter())
    }
    
    var body: some View {
        NavigationStack(path: $router.destinations) {
            ChannelListView()
                .navigationDestination(for: MainNavigationDestination.self) { destination in
                    MainNavigationRoutingView(destination: destination)
                }
        }
        .environmentObject(router)
    }
}
```

<br><br><br>

# 5. 사용할 하위 View에서 받아서 사용하기

1.  @EnvironmentObject var router: MainNavigationRouter로 router 선언하기
2. 해당 부분에서 필요한 부분에 push, pop 등 사용하기

```swift
struct ChannelListView: View {
    @EnvironmentObject var router: MainNavigationRouter
    // ...
    var body: some View {
    ScrollView {
        LazyVGrid(columns: columns, alignment: .center, spacing: 32) {
            ForEach(viewModel.channelList) { item in
                Button {
                    router.push(to: .channelDetail(channelItem: item.channel))
                } label: {
                    ChannelListItemView(item: item)
                }
            }
        }
        // ...
    }
}
```

<br><br><br>

# ⚠️ 주의할점
- NavigationStack이 여러번 쌓이지 않도록 주의하기!
- EnvironmentObject를 선언하기!(아니면 필요한 View 마다 가져와야함)
- EnvironmentObject를 주입하기!(선언해놓고 주입 안하면 에러가 발생함)
- NavigationDestination은 Hashable을 만족해야함!!
    - Path를 추적하므로 Hashable로 되야함
    - 그러므로 enum의 연관값들도 Hashable이 되야함!
- 여러 View에서 동일한 Router 사용시 경로 충돌 조심하기
    - 동시에 push를 하면 UI 버그가 생길 수도
- 목적지에 필요한 데이터가 없으면 크래시가 일어날 수도 있음
- Sheet나 fullScreenCover 사용을 잘하기

