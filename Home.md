# 오픈 마켓
  
## 프로젝트 저장소
> 프로젝트 기간: 2022-07-11 ~ 2022-07-22</br>

## 프로젝트 소개
- REST_API를 이용하여 Data를 관리하는 오픈 마켓 프로젝트

## 개발자 소개
|바드|그루트|
|:---:|:---:|
| <img src = "https://i.imgur.com/k9hX1UH.png" width="250" height="250">| <img src = "https://i.imgur.com/Cxc3e7j.jpg" width="250" height="250"> |
|[바드](https://github.com/bar-d)|[그루트](https://github.com/Groot-94)|  
## UML  
### [ClassDiagram]
![](https://i.imgur.com/tUyiMcO.png)  

## 폴더 구조
```
  ├── OpenMarket
  │   ├── Model
  │   │   ├── Error
  │   │   │   ├── CodableError.swift
  │   │   │   ├── DataError.swift
  │   │   │   └── NetworkError.swift
  │   │   ├── JSONModel
  │   │   │   ├── Currency.swift
  │   │   │   ├── ProductDetail.swift
  │   │   │   ├── ProductImage.swift
  │   │   │   ├── ProductsDetailList.swift
  │   │   │   ├── ProductsList.swift
  │   │   │   ├── RegisterationProduct.swift
  │   │   │   └── SecretProducts.swift
  │   │   └── Network
  │   │       ├── APIRequest.swift
  │   │       ├── MyURLSession.swift
  │   │       └── SessionProtocol.swift
  │   ├── View
  │   │    ├── LaunchScreen.storyboard
  │   │    └── Main.storyboard              
  │   ├── Controller
  │   │    └── ViewController   
  │   ├── Resources
  │   │    ├── AppDelegate.swift
  │   │    ├── Assets.xcassets
  │   │    ├── Info.plist
  │   │    └── SceneDelegate.swift
  │   ├── TestDouble
  │   │   └── MockSession.swift
  │   │
  │   └── OpenMarketTests
  │       ├── ParsingTests.swift
  │       └── RequestTests.swift
  └── README.md
```

[Ground Rules](https://github.com/bar-d/ios-open-market/wiki/Ground-Rules)  
[Step1](https://github.com/bar-d/ios-open-market/wiki/Step1)  
[TroubleShooting](https://github.com/bar-d/ios-open-market/wiki/TroubleShooting)