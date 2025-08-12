# 1. 카카오 Developer에서 설정하기

1. https://developers.kakao.com/ 로그인
2. 애플리케이션 추가
3. iOS 플랫폼 설정
4. 카카오 로그인 설정
5. 필요한 동의항목 가져오기(필요하면 비즈앱 전환)
    1. 비즈앱 전환은 앱 로고, 개인앱 등등 넣기
    2. FirebaseAuth에 넣으려면 이메일은 필수항목으로 설정

# 2. 카카오 SDK 설치하기

## 1. SPM으로 Kakao SDK 설치하기

1. https://github.com/kakao/kakao-ios-sdk
2. ## Common, Auth, User 모듈 선택하기

## 2. 프로젝트 설정

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b8427ef5-9e87-43b1-a8b0-23a2d94d2e30" />

Config.xcconfig에 넣었으면 위와 같이 진행

1. Info → Custom IOS Target Properties에
2. Queried URL Schemes를 추가
3. Item0 → kakaokompassauth, Item1 → kakaolink
    
    <img width="550" alt="image" src="https://github.com/user-attachments/assets/9cdc9ffb-0354-4faf-abda-2095666e42bb" />
    
4. URL Types에 + 누르고 첫번째 사진과 같이 추가
5. 앱 키 설정
    
    Kakao Developers에 내 어플리케이션 정보에서 네이티브 앱 키 가져와서 넣기
    

# 3. Kakao Auth 매니저 코드 구현

KakaoAuth Manager에서는

- 토큰 정보 확인
- 토큰이 있으면 데이터 가져옴
- 로그인이나 회원가입
- 로그아웃

<details>
<summary>KakaoAuth Manager 코드</summary>
<div markdown="1">

```swift

import KakaoSDKAuth
import KakaoSDKUser
import Foundation

final class KakaoAuthManager {

    static let shared = KakaoAuthManager()
    
    private init() {}

    /// 카카오 로그인  함수
    /// 토큰 유효시 -> 사용자 정보 반환
    /// 유효 X -> 카카오톡 로그인 시도 후 사용자 정보 반환
    func signIn() async throws -> (email: String, password: String) {
        if AuthApi.hasToken() {
            do {
                _ = try await getAccessTokenInfo()
                return try await fetchUserInfo()
            } catch {
                return try await loginThroughKakao()
            }
        } else {
            return try await loginThroughKakao()
        }
    }
    
    /// 카카오 로그아웃 함수
    /// 토큰 만료 시키고 삭제
    func logout() async throws {
        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
            UserApi.shared.logout { error in
                if let error = error {
                    continuation.resume(throwing: error)
                } else {
                    continuation.resume()
                }
            }
        }
    }
}

// MARK: - Private Helpers

extension KakaoAuthManager {
    
    /// 액세스 토큰이 유효한지 확인
    private func getAccessTokenInfo() async throws -> AccessTokenInfo {
        try await withCheckedThrowingContinuation { continuation in
            UserApi.shared.accessTokenInfo { info, error in
                if let error = error {
                    continuation.resume(throwing: error)
                } else if let info = info {
                    continuation.resume(returning: info)
                } else {
                    continuation.resume(
                        throwing: NSError(
                            domain: "KakaoAuthError",
                            code: 1,
                            userInfo: [NSLocalizedDescriptionKey: "토큰 정보 없음"]
                        )
                    )
                }
            }
        }
    }
    
    /// 사용자 정보 불러오기 (email,  password)
    private func fetchUserInfo() async throws -> (email: String, password: String) {
        try await withCheckedThrowingContinuation { continuation in
            UserApi.shared.me { user, error in
                if let error = error {
                    continuation.resume(throwing: error)
                    return
                }

                guard let email = user?.kakaoAccount?.email,
                      let password = user?.id else {
                    continuation.resume(
                        throwing: NSError(
                            domain: "KakaoAuthError",
                            code: 0,
                            userInfo: [NSLocalizedDescriptionKey: "사용자 정보 없음"]
                        )
                    )
                    return
                }

                continuation.resume(returning: (email, "\(password)"))
            }
        }
    }

    /// 로그인 시도 후 정보 반환
    private func loginThroughKakao() async throws -> (email: String, password: String) {
        if UserApi.isKakaoTalkLoginAvailable() {
            _ = try await loginWithKakaoTalk()
        } else {
            _ = try await loginWithKakaoAccount()
        }
        return try await fetchUserInfo()
    }

    /// 앱 로그인
    @MainActor
    private func loginWithKakaoTalk() async throws -> OAuthToken {
        try await withCheckedThrowingContinuation { continuation in
            UserApi.shared.loginWithKakaoTalk { token, error in
                if let error = error {
                    continuation.resume(throwing: error)
                } else if let token = token {
                    continuation.resume(returning: token)
                }
            }
        }
    }

    /// 웹 로그인
    @MainActor
    private func loginWithKakaoAccount() async throws -> OAuthToken {
        try await withCheckedThrowingContinuation { continuation in
            UserApi.shared.loginWithKakaoAccount { token, error in
                if let error = error {
                    continuation.resume(throwing: error)
                } else if let token = token {
                    continuation.resume(returning: token)
                }
            }
        }
    }
}

```


</div>
</details>

# 4. Firebase Auth 매니저 코드 구현

Firebase Auth Manager에서는

- email, password로 회원가입 또는 로그인
- 로그아웃

<details>
<summary>Firebase Auth 매니저 코드 </summary>
<div markdown="1">

```swift
import FirebaseAuth

final class FirebaseAuthManager {
    
    static let shared = FirebaseAuthManager()
    
    static var currentUser: Bool {
        return Auth.auth().currentUser != nil
    }
    
    static var currentUserID: String? {
        return Auth.auth().currentUser?.uid
    }
    
    private init() {}
    
    func emailSignUpOrLogin(email: String, password: String) async throws {
        do {
            try await Auth.auth().createUser(withEmail: email, password: password)
            print("파이어베이스 회원가입 성공: \(email)")
        } catch {
            if isEmailAlreadyInUseError(error) {
                try await Auth.auth().signIn(withEmail: email, password: password)
                print("파이어베이스 로그인 성공: \(email)")
            } else {
                throw error
            }
        }
    }

    // 로그아웃
    func logout() throws {
        try Auth.auth().signOut()
    }
}

// MARK: - Private Helpers

extension FirebaseAuthManager {
    /// 이미 회원가입 된 유저 처리
    private func isEmailAlreadyInUseError(_ error: Error) -> Bool {
        if let errCode = AuthErrorCode(rawValue: (error as NSError).code),
           errCode == .emailAlreadyInUse {
            return true
        }
        return false
    }
}

extension Notification.Name {
    static let firebaseAuthStateChanged = Notification.Name("firebaseAuthStateChanged")
}
```

</div>
</details>
    

# 5. 두 부분을 이어주는 역할(ViewModel 구현)

1. Kakao 로그인 → email, password 가져옴
2. 해당 email, password로 firebase Auth email에 회원가입
3. 성공하면 CurrentUser에 넣어짐


<details>
<summary> UserViewModel 코드 </summary>
<div markdown="1">

```swift
import Foundation

final class UserViewModel: ViewModelable {
    enum Action {
        case kakaoLogin
        case kakaoLogout
    }
    
    @Published private(set) var isLoggedIn: Bool = FirebaseAuthManager.currentUser
    var userID: String {
        FirebaseAuthManager.currentUserID ?? ""
    }
    
    func send(_ action: Action) {
        switch action {
        case .kakaoLogin:
            Task {
                if let result = await kakaoLogin() {
                    await firebaseAuthSignUpOrLogin(
                        email: result.email,
                        password: result.password
                    )
                    isLoggedIn = FirebaseAuthManager.currentUser
                }
            }
        case .kakaoLogout:
            kakaoLogout()
            firebaseAuthLogout()
            isLoggedIn = FirebaseAuthManager.currentUser
        }
    }
}

// MARK: - Private Helpers

extension UserViewModel {
    
    // MARK: 로그인
    
    /// 카카오 로그인
    private func kakaoLogin() async -> (email: String, password: String)? {
        do {
            let result = try await KakaoAuthManager.shared.signIn()
            print("카카오 로그인 성공: \(result.email)")
            
            return result
        } catch {
            print("카카오 로그인 실패: \(error.localizedDescription)")
            
            return nil
        }
    }
    
    /// 파이어베이스 회원가입 또는 로그인
    private func firebaseAuthSignUpOrLogin(email: String, password: String) async {
        do {
            try await FirebaseAuthManager.shared.emailSignUpOrLogin(
                email: email,
                password: password
            )
        } catch {
            print("회원가입, 로그인 실패: \(error.localizedDescription)")
        }
    }
    
    // MARK: 로그아웃
    
    /// 카카오 로그아웃 로직
    private func kakaoLogout() {
        Task {
            do {
                try await KakaoAuthManager.shared.logout()
                print("카카오 로그아웃 성공")
            } catch {
                print("카카오 로그아웃 실패: \(error.localizedDescription)")
            }
        }
    }
    
    /// 파이어베이스 로그아웃 로직
    private func firebaseAuthLogout() {
        do {
            try FirebaseAuthManager.shared.logout()
            print("파이어베이스 로그아웃 성공")
        } catch {
            print("파이어베이스 로그아웃 실패: \(error.localizedDescription)")
        }
    }
}

```

</div>
</details>


# 📚 출처

https://elisha0103.tistory.com/13