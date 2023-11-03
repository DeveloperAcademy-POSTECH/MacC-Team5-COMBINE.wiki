
# UIAccessibility 란?
UIAccessibility는 NSObject 타입의 확장으로, 모든 뷰에서 사용할 수 있습니다.

```swift
extension NSObject {
    open var isAccessibilityElement: Bool
    open var accessibilityLabel: String?
    open var accessibilityHint: String?
    open var accessibilityValue: String?
    open var accessibilityTraits: UIAccessibilityTraits
}
```

<br/>

# UIAccessibility 기본 요소
<br/>

## accessibilityElement
보이스오버 모드에서 읽어 주어야 할 component들을 지정합니다. 
일반적으로 Array에 담아 사용하며, 배열에 담긴 `순서` 대로 VoiceOver 모드에서 읽어줍니다. 

**[코딩동에서의 예시]**
``` swift
view.accessibilityElements = [titleLabel, bottomView, nextButton]
```

**[일반적인 예시]**
``` swift
let elements = [header1, button1, button2, button3, button4, button5, button6, button7, button8, button9, header2, focusButton, header3, longPressLabel, header4, announcementButton, header5, imageView]
view.accessibilityElements = elements as [Any]

```
<br/>

## accessibilityLabel
accessibilityLabel은 VoiceOver 모드에서 어떻게 읽어주어야 할 지 설정해 주는 이름을 붙여주는 `작명가` 역할을 수행합니다. 예를 들어 코딩동에서 홈 버튼 사용한 `books.vertical` 의 경우 SF symbol 그 자체의 이름은 `book.vertical`로 읽히지만, `내 책장`으로 읽히도록 라벨링하였습니다.
[애플 공식 가이드 라인](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/iPhoneAccessibility/Making_Application_Accessible/Making_Application_Accessible.html#//apple_ref/doc/uid/TP40008785-CH102-SW6)에 따르면 좋은 Label 의 조건에는 다음과 같은 5가지가 있다고 합니다. 

1. 매우 **간결**하게 요소를 설명하라: `하나의 단어`로 구성하는 게 좋습니다.
2. 타입을 포함하지 말라!
    - Trait에서 이미 해당 요소에 대한 속성, 이를 테면 버튼, 머릿말이라든지에 대한 설명을 포함하고 있기 대문에 중복을 피하기 위해서라고 합니다. 
    - 예를 들어 "더하기 버튼" 이라고 이름을 지으면 보이스오버 모드에서 항상 '더하기 버튼(Label) 버튼(Trait)'로 읽히기 때문에 피하는 게 좋습니다.
3. 대문자로 시작하라: 영문일 경우, 보이스 오버가 더 적절하게 읽을 수 있어서라고 합니다.
4. 마지막을 마침표로 끝내지 말라: Label은 문장이 아니기 때문에 마침표로 끝내지 않는 게 좋습니다.
5. 현지화하라: 보이스오버는 사용자가 내부 설정한 언어에 따라 읽어주기 때문에 현지화하도록 합시다.

<br/>

## accessibilityValue
accessibilityLabel이 작명가의 역할이라면 accessibilityValue는 명명한 사람의 세부 특징을 묘사할 때 사용합니다.
이를 테면, `UISlider`에서 해당 요소를 표기할 때는 `accessibilityLabel` 을 통해 `슬라이더`라고 이름 붙이겠지만, 그 세부값을 표기할 때는 **accessibilityValue**를 통해 **60%** 라고 표시할 수 있습니다. 
accessibilityValue 는 항상 사용하는 게 아니라 **세부 특징 묘사**가 필요한 경우, 이를 테면 `UISlider`에서 값을 표기하거나 `TextField` 안에 있는 text를 표시할 때 사용합니다. 

<br/>


## accessibilityTraits
해당 요소의 특징을 설명합니다.
다음은 accessibilityTraits 에서 사용할 수 있는 특성들입니다.

```
Button
Link
Search Field
Keyboard Key
Static Text
Image
Plays Sound
Selected
Summary Element
Updates Frequently
Not Enabled
None
```



<br/>

## accessibilityHint






<br/>

# UIAccessibility 순서 
Label -> Value -> Traits -> Hint



# UIAccessibility Notification

# UIAccessibilityCustomAction


# VoiceOver Inspector 사용 방법


|STEP1|STEP2|
|:--:|:--:|
|<img width="500" alt="스크린샷 2023-11-03 오전 11 47 41" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/065118c6-e7f6-4f68-9377-a091bafc03ac"> | <img width="500" alt="스크린샷 2023-11-03 오전 11 51 44" src="https://github.com/DeveloperAcademy-POSTECH/MacC-Team5-COMBINE/assets/84610593/aed78ac7-dd4f-4cca-bd8e-7cdd21f3f2d6"> |



# 참고 문서
- 애플 공식문서: https://developer.apple.com/documentation/objectivec/nsobject/uiaccessibility
- Accessibility Programming Guide for iOS: https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/iPhoneAccessibility/Making_Application_Accessible/Making_Application_Accessible.html#//apple_ref/doc/uid/TP40008785-CH102-SW6