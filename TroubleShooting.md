### Network에서 data를 받아오는 Unit Test를 하면서 테스트가 제대로 되지 않는 문제
- 네트워크는 서버에서 언제 응답이 올지 모르기 때문에 dataTask의 completionHandler는 비동기 실행.
- `XCTAssertEqual`이 실행되는 시점보다 completionHandler의 비동기 실행이 느려서 테스트가 실패하는 문제가 있었음.
- 해결하기 위해서 Asynchronous Tests and Expectations 공식문서를 참고했다.
    - XCTest가 handle waiting을 하는데 사용하는 개체인 하나 이상의 expectations를 생성합니다.
    - 그런 다음 비동기 코드 실행이 완료되면 XCTest에 대기를 중지하도록 지시합니다.
    - 테스트는 expectations가 fulfill되거나 지정된 시간 초과가 만료될 때까지 기다립니다.
```swift
func test_APIRequest를_받아와서_디코딩이_잘되는지() {
        // given
        let expectation = expectation(description: "비동기 요청을 기다림.")
        var resultName: String?
        let myURLSession = MyURLSession()
        
        myURLSession.dataTask(with: sut!) { (result: Result<ProductsDetailList, Error>) in
            switch result {
            case .success(let success):
                resultName = success.pages[0].name
            case .failure(_):
                break
            }
            expectation.fulfill()
        }
            
        wait(for: [expectation], timeout: 300)
        
        // when
        let result = "데릭"
        
        // then
        XCTAssertEqual(result, resultName)
    }
```
[Asynchronous Tests and Expectations](https://developer.apple.com/documentation/xctest/asynchronous_tests_and_expectations)