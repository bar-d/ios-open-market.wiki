# 2️⃣ STEP 2
## STEP 2 Questions
### 1️⃣ Ambigious UILabel height in autoresizing UITableViewCell 경고창이 뜨는 문제
>StackView에 Label을 순서대로 넣은 상태에서 label들의 text만 정해주면 따로 label들의 constraints 설정없이 레이아웃이 정렬된다고 생각했습니다.  
>하지만, 그림과 같은 경고창을 보여줬습니다.  
><img src = "https://i.imgur.com/Tm4zsMo.png" width="500" height="400">  
>[해당 블로그](http://47.112.232.56/a/stackoverflow/en/629df61c4deb6d4bcd5064d5.html)를 보고 Content Hugging priority를 설정해 보았지만 해결이 되지 않았었습니다🥲  
>[UIStackView.Distribution.equalCentering](https://developer.apple.com/documentation/uikit/uistackview/distribution/equalcentering)

>여러가지 방법을 사용해서 경고창을 없애려고 했지만 결국에 찾은 방법은 Stack View의 distribution을 변경해주는 방법이였습니다.  
>변경 전  
>    <img src = "https://i.imgur.com/jPVepIj.png" width="700" height="200">    
>변경 내용  
><img src = "https://i.imgur.com/oQUPFvV.png" width="700" height="200">  

### 2️⃣ UIView with rounded corners and drop shadow / Modern Collection View's grid layout 사용 시 cell에 테두리가 자동으로 설정된다고 생각했으나, 테두리가 나타나지 않음.
> grid view를 구현하면서 cell의 테두리가 나타나지 않아서 Modern Collection View's Grid layout에 대해 찾아봤지만 테두리에 대한 내용을 찾지 못했습니다.  
> 결국 cell의 draw 함수를 override 해서 layout 프로퍼티를 이용해 테두리를 구현하였습니다.  
> Modern Collection View's grid layout에서 cell에 테두리를 설정하는 방법이 저희가 사용한 방법이 아닌,  
> `Modern Collection View의 메서드나 프로퍼티를 이용해서 그려주는 방법이 있는지 궁금합니다.`  
>[참고 사이트](https://stackoverflow.com/questions/4754392/uiview-with-rounded-corners-and-drop-shadow)

### STEP 2 Answers
### 1️⃣ 
  size가 ambiguous 하다고 말하면, 반대로 explicit 하게 지정해주면 해결됩니다. 가장 쉬운 방법은 constraint를 주는 것이지요. height/ y position / top / bottom 이 모호하다고 하면 height 에 constraint를 걸어주면 되고, width / x / leading / trailing 이 모호하다고 하면 width에 constraint를 걸어주면 대부분 잡힙니다.

### 2️⃣
�테두리 (border) 와 관련해서. Modern CollectionView에서 관련 설정을 해본 경험이 없어서 정확한 답변은 어렵습니다.
다만 draw를 이용한 해결은 가급적 피해야하는 방향입니다. 왜냐면 굉장히 강력한 무기 이기 때문에, 잘못 쓰면 성능 등의 사이드이펙트가 발생하기 쉽기 때문입니다.
우선 Border를 그리겠다고 마음 먹은 상태에서 답변을 드릴게요.
(1) view를 이용해서 line을 만들어 주는 방법이 있습니다. 단순무식하지만 꽤 효율적일 때가 많습니다.
(2) layer.borderWidth를 이용하는 방법이 있습니다. 꽤 명확한 지정 방식이지요.
어지간 하면 1, 2,번에서 마무리가 되실거고요. 여기서 부족한 경우라면 최종의 최종 방법으로 draw를 이용해주세요 .

#### STEP 2 Concepts
- UISegmentedControl
- UICollectionView
- modern collection view
- UIActivityIndicatorView
- asynchronous data fetching


### STEP 2 Reviews And Update
[PR Link](https://github.com/yagom-academy/ios-open-market/pull/184)