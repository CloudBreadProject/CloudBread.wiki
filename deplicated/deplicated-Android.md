This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *
###클라이언트와 CloudBread 게임서버 통신 - Android
이 페이지에서는 Android OS를 사용하는 Device에서 CloudBread의 API를 호출하는 방법에 대해서 소개
기본적인 CloudBread와 클라이언트 통신에 대한 내용은 CloudBread 프로젝트 Github wiki [클라이언트와 게임서버 통신 페이지 참조](https://github.com/CloudBreadProject/CloudBread/wiki/%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%EC%99%80-%EA%B2%8C%EC%9E%84%EC%84%9C%EB%B2%84-%ED%86%B5%EC%8B%A0)

####CloudBread는 Azure Mobile Service 프레임워크를 사용
Azure Mobile Service는 다양한 모바일 디바이스를 지원하는 클라우드 서비스로 클라이언트에서 SDK의 라이브러리를 참조해 Azure Mobile Service와 통신하는 구조

즉, Android 디바이스에서는 아래 링크를 참조해 SDK를 설치하고, 필요한 라이브러리를 프로젝트에서 참조해 CloudBread의 API를 호출한다.

참조링크 : 기존 앱에서 Azure 모바일 서비스를 추가해 사용하는 튜토리얼 문서

[Add Mobile Services to an existing app](http://azure.microsoft.com/en-us/documentation/articles/mobile-services-dotnet-backend-android-get-started-data/)

만약, 처음 Android에서 Azure Mobile Service를 사용하고, 기본 컨셉과 동작 방식을 이해하기 원한다면 아래 링크를 참조 

참조링크 : Android - Azure 모바일 서비스 튜토리얼 문서

[Get started with Mobile Services](http://azure.microsoft.com/en-us/documentation/articles/mobile-services-dotnet-backend-android-get-started/)

조금 예전 자료이지만, Android와 Azure Mobile Service에 대한 강좌 내용 참조

[[동영상강좌] 안드로이드 개발자를 위한 Windows Azure Mobile Service 소개 - 모바일 앱의 백엔드 서비스 구축을 위한 레시피 (1/6)](http://www.sqler.com/557458)

####Android 디바이스에서 Custom API 호출
Android에서 Invoke 메소드 호출 또는 raw JSON API, raw HTTP API 콜 방식은 아래 링크의 예제와 설명을 참조

링크 : [Custom API in Azure Mobile Services – Client SDKs](http://blogs.msdn.com/b/carlosfigueira/archive/2013/06/19/custom-api-in-azure-mobile-services-client-sdks.aspx)

####Android 예제 앱 제공
CloudBread 프로젝트를 진행하면서 API 호출 테스트를 위해 Android와 Windows Store App으로 테스트 가능한 앱을 생성.

![Android App 예제](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/AndroidApp.png)

Android 테스트 앱은 Github의 프로젝트의 Tools 하위에  Android_TestApp_CloudBread.zip 파일로 제공됨

링크 : [Tools 폴더의 Android 테스트 앱](https://github.com/CloudBreadProject/CloudBread/tree/master/Tools)

