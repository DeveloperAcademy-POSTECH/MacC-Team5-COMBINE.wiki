## 🍰 UIkit 프레임워크
<img width="500" alt="스크린샷 2023-10-13 오후 12 10 32" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/76d01b12-fff0-4f57-95ce-b9b46ec1d078">


<br/>

## ♻️ ViewController 의 Life Cycle
<img width="550" alt="스크린샷 2023-10-16 오전 11 16 25" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/a5f5f776-209f-4032-b113-b6ef44f64f6e"><br/>
<img width="550" alt="스크린샷 2023-10-16 오후 1 10 04" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/df3e519d-53c2-4caa-855b-15131c1d932b"><br/>

참고자료: https://developer.apple.com/documentation/uikit/uiviewcontroller
<br/>

## 🦴 코드로 UI 구성: 기본 뼈대
``` swift
컴포넌트들을 클로저로 선언
view에 addSubview로 추가하기
constraints 잡기
```
<br/>

## 🪟 화면 전환

### Navigation으로 이동할 때
```swift
// Navigation을 만들면서 이동
let navVC = UINavigationController(rootViewController: SignInViewController())
navVC.modalPresentationStyle = .fullScreen
self.present(navVC, animated: true)

// 상위 view에서 하위 view로 이동할 때 - pushViewController 사용
let vc = SignUpViewController()
navigationController?.pushViewController(vc, animated: true)

// 하위 view에서 상위 view로 이동할 때 - popToRootViewController를 이용
self?.navigationController?.popToRootViewController(animated: true)
``` 

### Modal로 이동
```swift
let vc = TabBarViewController()
vc.modalPresentationStyle = .fullScreen
self?.present(vc, animated: true, completion: nil)
```
<br/>

## 👀 SwiftUI vs. UIkit 요소 비교
<img width="480" alt="스크린샷 2023-10-16 오전 11 24 32" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/e9834f25-7561-4c1d-a1ff-34777d509aac"><br/>
<img width="480" alt="스크린샷 2023-10-16 오전 11 24 44" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/d761cbad-8483-4e0d-8c93-3200b5aae6d3"><br/>
참고자료: https://seons-dev.tistory.com/32