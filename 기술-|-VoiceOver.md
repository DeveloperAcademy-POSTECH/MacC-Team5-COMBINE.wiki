# UIAccessibility 란?
UIAccessibility는 NSObject 타입의 확장으로, 기본 element에는 isAccessibilityElement, accessibilityLabel, accessibilityValue, accessibilityHint, accessibilityTraits, UIAccessibilityTraits 등이 있습니다.

<br/>

# UIAccessibility 기본 요소
<br/>

## accessibilityElement
해당 화면에서 접근성앱에서 구현시 보통 VoiceOver 모드에서 요소의 `순서`를 지정해 줄 때 사용합니다.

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

# UIAccessibility 순서 
Label -> Value -> {Traits 속성 이름} -> Hint




# 참고 문서
- 애플 공식문서: https://developer.apple.com/documentation/objectivec/nsobject/uiaccessibility