## 1️⃣ STEP 1
### STEP 1 Questions
#### Mock Response를 테스트 하면서 URLSessionDataTask을 상속받아 init을 사용하는 부분에 경고창이 나옴.
<img src = "https://i.imgur.com/RU4Ywna.png" width="500">

- 이유를 찾아보니 ios 13부터 init이 Deprecated 상태였습니다.

<img src = "https://i.imgur.com/XfI2QeX.png" width="250">

- NSURLSession dataTaskWithRequest을 사용해서 리팩토링을 해야 하는건지, 단순히 테스트를 위해서 사용하는 코드이기 때문에 그냥 사용해도 되는지 궁금합니다.

#### boringssl 관련 키워드로 검색을 해보아도 마땅히 정확한 이유가 없음
![](https://i.imgur.com/qv8LBob.png)
- 코드를 작성하는데 문제가 없으므로 해당 문구를 무시하고 진행
### STEP 1 Answers
#### Mock Response를 테스트 하면서 URLSessionDataTask을 상속받아 init을 사용하는 부분에 경고창이 나옴.
- deprecated 될 예정인 메서드는 99% 이상 예외없이 사용하시면 안됩니다.
### STEP 1 Concepts
[PRLink](https://github.com/yagom-academy/ios-open-market/pull/177)
- JSON Decoder
- URLSession
- MockSession
- Unit Test
    - Asynchronous Tests
### STEP 1 Reviews And Update