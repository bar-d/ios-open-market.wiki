# 3️⃣ STEP 3
## STEP 3 Questions
### 1️⃣ ViewController의 역할을 View가 가지고 있음
- View는 ViewController로 부터 데이터를 받아와서 말 그대로 뷰만 보여주고 있어야 하는데 현재 뷰에서 데이터까지 가져오는 역할을 하고 있음
- 기능 분리를 아직 해결 못함

### 2️⃣ UITextView의 Keyboard를 구성하는 부분에서 해결하지 못 한 문제들
#### 키보드가 컨텐츠를 가리는 문제해결을 위한 시도
- UITextView의 Keyboard를 구성하는 부분에서 키보드가 컨텐츠를 가리지 않기 위해 TextView의 편집이 시작될 때 키보드의 높이만큼 View를 올려주려고 하였습니다.
- 이를 위해 notification과 keyboardWillShow(_ notification:NSNotification) 함수를 이용해서 키보드의 높이를 구하는 방법을 찾았습니다.
- 위의 방법으로 키보드의 높이를 전역변수로 저장하고, textViewDidBeginEditing 함수에서 키보드의 높이만큼 뷰를 올려주는 로직을 구현했습니다.
- `결과적으로 textViewDidBeginEditing 함수의 호출이 keyboardWillShow 함수의 호출 시점보다 빨라서 원하는 동작을 하지는 않았습니다.`
#### inputAccessoryView(TextView), UIToolbar, UIBarButtonItem를 사용하면서 나타난 문제
- 당근마켓을 참고해서 TextView 키보드에 Done 버튼을 구현해주기 위해서 inputAccessoryView에 UIToolbar(UIBarButtonItem)를 추가해주는 방법으로 구현했습니다.
- 정상적으로 동작은 했지만, 레이아웃 관련 문제가 발생해서 아직 해결하지 못했습니다.
    ![](https://i.imgur.com/r84wIoR.png)
- 이 부분은 UIToolbar, AccessoryView를 더 공부해보고 해결해보도록 하겠습니다. 

## STEP 3 Answers
### UITextView의 Keyboard를 구성하는 부분에서 해결하지 못 한 문제들
- 우선 키보드 올리고 내리는 등의 처리, 키보드 악세서리 쪽 처리는 이번 과제의 핵심이 아니기 때문에요.
한번 경험하신 것으로 족합니다. 동작에 큰 문제가 없는 한 이쪽은 더이상 신경쓰지 말아주세요 .

키보드가 화면을 가리는 문제는 대부분 https://github.com/hackiftekhar/IQKeyboardManager 로 해결하거든요. 한번 참고해보세요 .
## STEP 3 Concepts
- multipart/form-data
- URLRequest
    - POST
    - PATCH
    - DELETE
- UIImagePickerController
- protocol을 통한 추상화 작업
- UIAlertController를 통한 경고창 띄우기
## STEP 3 Reviews And Update
[PR Link](https://github.com/yagom-academy/ios-open-market/pull/196)