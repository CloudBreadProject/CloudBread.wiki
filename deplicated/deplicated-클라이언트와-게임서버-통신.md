This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *

###클라이언트 디바이스와 CloudBread 게임 서버 통신
CloudBread 게임 서버와 클라이언트간 통신에 대한 기본적인 소개 진행

####CloudBread와 Azure Mobile Service
CloudBread는 기본적으로 마이크로소프트의 Azure Mobile Service + .NET Backend를 기본 프레임워크로 제작되었고, Azure Mobile Service의 장점을 그대로 이용해 개발이 가능.
Azure Mobile Service는 클라우드 서비스이지만, 다양한 모바일 기기에서 Azure Mobile Service를 사용하기 위한 SDK를 함께 제공해 클라이언트 개발자가 더 쉽게 서비스를 개발할 수 있음.

CloudBread 역시 이 SDK를 이용해 클라이언트에서 CloudBread로 통신해 API를 호출할 것을 권장

참고링크 : 
[클라우드 모바일 서비스 서버 로직을 .NET으로! - Microsoft Azure Mobile Service의 .NET backend (1)](http://www.sqler.com/655092)

[Azure Mobile Service 공식 문서 웹사이트(영문)](http://azure.microsoft.com/en-us/documentation/services/mobile-services/)

[Mobile Service 튜토리얼(영문) ](http://http://azure.microsoft.com/en-us/documentation/articles/mobile-services-dotnet-backend-android-get-started/)

#### 클라이언트에서 CloudBread API 호출 방식
- CloudBread와 클라이언트 디바이스는 HTTP로 통신
- Android, iOS, Windows 게임이나 앱 등 다양한 모바일 디바이스용 SDK 공식 지원
- HTTP 통신을 위한 Restful API를 직접 만들고 수행할 필요 없음
- 클라이언트에서 이미 제공되는 라이브러리를 참조해 호출
  - 마이크로소프트 Azure Mobile Service 라이브러리를 이용해 호출
  - 비동기 호출 방식 기본 제공
  - SDK는 모두 마이크로소프트가 운영하는 오픈소스 라이브러리로 제공
  - [마이크로소프트 공식 클라이언트 SDK 다운로드 링크](http://azure.microsoft.com/en-us/develop/mobile/developer-tools/)
  - 참고링크 : [Github의 Azure Mobile Servie 오픈소스 프로젝트 링크](https://github.com/Azure/azure-mobile-services)

Android, iOS, Windows Phone이나 Windows Store App을 위한 게임이나 앱을 만들 경우 위의 링크와 자료를 통해 클라이언트 라이브러리로 CloudBread의 API를 호출

#### Invoke 메소드
CloudBread의 API들은 모두 기본 Custom API라는 방식으로 구현되어 있고, 클라이언트에서 호출할 경우 Custom API를 호출하는 Invoke() 메소드로 call을 해야 함.

![Invoke API 호출 예제](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/InvokeAPI.png)

iOS나 Android 또는 raw JSON API 콜 방식은 아래 링크의 예제와 설명을 참조
링크 : [Custom API in Azure Mobile Services – Client SDKs](http://blogs.msdn.com/b/carlosfigueira/archive/2013/06/19/custom-api-in-azure-mobile-services-client-sdks.aspx)

####Android와 Windows Store app을 위한 예제 앱 제공
CloudBread 프로젝트를 진행하면서 API 호출 테스트를 위해 Android와 Windows Store App으로 테스트 가능한 앱을 생성.
![Windows Store App 예제](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Windows8StoreApp.png)

Windows Store App은 CloudBread Solution을 Visual Studio에서 로드하면 프로젝트로 기본 포함되어 있음.

![Android App 예제](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/AndroidApp.png)

Android 테스트 앱은 Github의 프로젝트의 Tools 하위에  Android_TestApp_CloudBread.zip 파일로 제공됨
링크 : [Tools 폴더의 Android 테스트 앱](https://github.com/CloudBreadProject/CloudBread/tree/master/Tools)

iOS나 기타 모바일 OS용 테스트 앱은 CloudBread에서 기본 제공되지 않습니다. iOS용 테스트 앱 공헌해 주실 분이 계시면 꼭 [페이스북 CloudBread 사용자 그룹](https://www.facebook.com/groups/cloudBreadProject/)에서 알려 주세요.
