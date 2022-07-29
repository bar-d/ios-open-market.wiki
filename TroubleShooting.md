# TroubleShooting
## Step1
### 1. Network에서 data를 받아오는 Unit Test를 하면서 테스트가 제대로 되지 않는 문제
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

## Stpe2

### 1. UICollectionView layout 초기화
 - 처음 UICollectionView 인스턴스를 생성해 주었더니 다음과 같은 오류가 남
```
  UICollectionView must be initialized with a non-nil layout parameter
```
- 오류에서 알 수 있듯이 `layout` 파라미터를 nil로 해주어서 생긴 오류
- layout을 초기화시켜 주어 해결


### 2. lazy var
- `listConfiguration`을 인스턴스로 만들고, `listLayout` 내부의 프로퍼티로 사용하려고 하니 다음과 같은 오류 발생
```
    Cannot use instance member 'listConfiguration' within property initializer; property initializers run before 'self' is available
```
- 인스턴스가 생성되기전 내부 프로퍼티의 파라미터로 사용하려고 하여 다음과 같은 오류 발생
- lazy var를 사용하여 초기화 시점을 동일하게 만들어서 해결
### 3. hashable 채택
- 데이터를 불러왔더니 같은 값을 가지고 있다고 앱 크래쉬 발생
- 데이터를 불러오는 구조체인 `ProductDetail`에 `Hashable`을 채택해 해결
- Hashable이란?
    - 정수 Hash 값을 제공하는 타입
    - 그 값 자체로 유일하게 표현이 가능한 방법을 제공  

### 4. Ambigious UILabel height in autoresizing UITableViewCell 경고창이 뜨는 문제
- StackView에 Label을 순서대로 넣은 상태에서 label들의 text만 정해주면 따로 label들의 constraints 설정없이 레이아웃이 정렬된다고 생각했습니다.
- 하지만, 그림과 같은 경고창을 보여줬습니다.
    <img src = "https://i.imgur.com/Tm4zsMo.png" width="500" height="400">
- 여러가지 방법을 사용해서 경고창을 없애려고 했지만 결국에 찾은 방법은 Stack View의 distribution을 변경해주는 방법이였다.
    <img src = "https://i.imgur.com/jPVepIj.png" width="700" height="200">
    <img src = "https://i.imgur.com/oQUPFvV.png" width="700" height="200">

[해당 블로그](http://47.112.232.56/a/stackoverflow/en/629df61c4deb6d4bcd5064d5.html)를 보고 Content Hugging priority를 설정해 보았지만 해결이 되지 않았었습니다🥲

[UIStackView.Distribution.equalCentering - 공식문서](https://developer.apple.com/documentation/uikit/uistackview/distribution/equalcentering)

### 5. UIView with rounded corners and drop shadow / Modern Collection View's grid layout 사용 시 cell에 테두리가 자동으로 설정된다고 생각했으나, 테두리가 나타나지 않음.
- grid view를 구현하면서 cell의 테두리가 나타나지 않아서 Modern Collection View's grid에 대해 찾아봤지만 테두리에 대한 내용을 찾지 못했습니다.
- cell의 draw 함수를 override 해서 layout 프로퍼티를 이용해 테두리를 구현하였습니다.

[참고 사이트](https://stackoverflow.com/questions/4754392/uiview-with-rounded-corners-and-drop-shadow)

### 6. snapshot.deleteAllItems() 을 사용해서 cell의 item을 새로고침 하면서 main thread 관련 경고가 나타남.

<img src = "https://i.imgur.com/uCyLS26.png" width="700" height="200">

- 위 문제를 해결하기 위해서 refresh 메서드를 main thread에 넣는 방법을 사용했지만, 동일하게 경고가 나타났음.
```swift
@objc private func refresh() {
        DispatchQueue.main.async {
            self.listCollectionView.deleteSnapshot()
            self.gridCollectionView.deleteSnapshot()
            self.fetchData()
            self.listCollectionView.refreshControl?.endRefreshing()
            self.gridCollectionView.refreshControl?.endRefreshing()
        }
    }
```
- 기존 fetchData 메서드에서 SnapShot을 적용하는 부분이 main thread에서 일어나지 않을 가능성이 존재해서 deleteSnapshot 하는 부분과 Race condition의 가능성에 대한 경고로 판단.
```swift
DispatchQueue.main.async {
                    self.gridCollectionView.configureSnapshot(productsList: success.pages)
                    self.listCollectionView.configureSnapshot(productsList: success.pages)
                    guard let loadingView = self.loadingView,
                          loadingView.isHidden == false
                    else { return }
                    self.removeSpinner()
                }
```
- configureSnapshot을 main thread에서 실행하는 방법으로 해결.
## Step3
### 1. 이미지의 크기를 줄이는 방법을 고민했습니다.
- 이미지의 크기(byte)를 줄이기 위해서 방법을 검색을 했지만, byte를 줄이는 방법보다는 사이즈를 줄이는 방법만 확인 할 수 있었습니다. 
- 여러가지 시도 중 사이즈를 조금씩 줄이면 byte의 크기가 줄어듬을 알 수 있었고, 재귀함수를 사용해서 이미지의 크기가 300 byte를 넘으면 조금씩 줄이는 방식으로 이미지의 크기를 줄였습니다.
    ```swift
    func resize(width: CGFloat) -> UIImage {
            let scale = width / self.size.width
            let newHeight = self.size.height * scale

            let size = CGSize(width: width, height: newHeight)
            let render = UIGraphicsImageRenderer(size: size)
            var renderImage = render.image { context in
                self.draw(in: CGRect(origin: .zero, size: size))
            }

            let imgData = NSData(data: renderImage.pngData()!)
            let imageSize = Double(imgData.count) / Design.devideImageDataCountByThousand

            if imageSize > Design.imageDataCountConstraint {
                renderImage = resize(width: width - Design.renderImageResizeNumber)
            }
            return renderImage
        }
    ```

### 2. GET 통신 에러
- 상품을 포스트 해줄 때, 가격을 원 단위로 하여서 소수점이 나올 일이 없었지만, 그루트가 달러로 소수점을 포함한 가격을 나타내면서 GET 통신이 안되게 되었음
- 처음 서버 오류로 인해 화면이 나타나지 않는 것인줄 알았지만, 전에 만들어준 `price`, `bargainPrice`, `discountedPrice`를 `double` 타입으로 바꿔주어 해당 오류 제거


### 3. 오토레이아웃
- 키보드 상단에 툴바를 추가해주면서 아래와 같이 오토레이아웃 에러 발생
- WTFLayout 사이트에 들어가서 어떠한 것에 문제가 있는지 봤지만, 접근 불가능한 것들이 있어서 아직 해결 못함
- 추후 해결 예정
    ![](https://i.imgur.com/rlKuodp.png)
