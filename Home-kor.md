Last update : 2016-03-27
If you're looking for English version of this paper, visit **[CloudBread Developer guide link](https://github.com/CloudBreadProject/CloudBread/wiki)**, please.
##CloudBread Project 가이드
공식 프로젝트 페이스북 그룹 : https://www.facebook.com/groups/cloudBreadProject/ 
이 문서에서는 CloudBread 프로젝트 설치와 개발자를 위한 사용 절차를 소개해 드립니다. 다음과 같은 순서로 진행 가능합니다.

###오픈소스 프로젝트
CloudBread는 모바일 게임과 모바일 앱을 위한 대부분의 기능을 제공하는 무료 오픈소스(**MIT 라이센스**) 프로젝트

**100여개의 Business Logic을 기본 제공**
- 모바일 게임 개발자는 앱 개발만 집중
- 제공하는 API를 파라미터만 맞춰 호출
- 개발 및 테스트를 위한 Postman 컬렉션과 예제 테스트 앱 제공
- Restful API를 호출하는 함수를 따로 만들 필요 없음

**클라우드를 활용한 최소~최대 규모 백엔드 서버 구축**
- 클라우드 환경에서 탄생해 클라우드의 개발자 기능 활용
- 서버가 확장되어도 모바일 게임과 앱의 코드는 바뀌지 않음
- 수직확장(Scale-up)과 수형확장(Scale-out) 선택은 자유
- 게임의 성격에 맞는 서비스만 사용 가능(실시간 통신 기능 제외, 대량로그 처리 기능 제외 등)

**보안, 관리 및 통계 정보 제공**
- 인증(Authentication)과 데이터 암호화(AES256)을 선택적 사용 가능
- GM 관리자 도구 제공 (CloudBread-Admin-Web 프로젝트)
- 기본 통계를 위한 배치(DAU, HAU, DARPU 등) 제공
- 무료 기술 교육 제공(해카톤 및 캠프)

###CloudBread 서버와 게임 클라이언트 통신
CloudBread는 API서버(Core)와 실시간 통신을 위한 Socket 서버를 선택해 사용 가능합니다. CloudBread와 게임 클라이언트와의 통신은 아래처럼 이루어집니다. 실시간 커뮤니케이션 부분은 뒤에서 더 설명해 드립니다.
- HTTP 프로토콜
- Restful API
- JSON 형식

예를 들어, 이벤트 조회 API **SelGameEvents**  HTTP Request 구조
```
{
    memberID = “member1”
}
```
**SelGameEvents**가 리턴하는 HTTP Response 구조
```
{
	EventID =“eventID1”, EventName=“크리스탈1”, 기간=…
	EventID =“eventID2”, EventName=“좋은템1”, 기간=…
	EventID =“eventID13, EventName=“보너스아이템”, 기간=…
}
```
**SelGameEvents**와 같은 API를 CloudBread에서는 Behavior로 분류하고, 각 Behavior들을 일반화한 API를 제공합니다. 즉, API Game Logic = Behavior이고 Game Logic -> API이기 때문에 기능을 추가하거나 변경하려면 손쉽게 API 추가, 수정을 통해 처리 가능합니다.

**CloudBread가 제공하는 Behavior 리스트**
CloudBread는 2016년 3월 기준 109개의 Behavior를 지원하고 있습니다. 전체 Behavior 리스트를 보시려면 아래 링크를 참고하세요. **[CloudBread behavior list wiki page](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-behaviors-list)**

**CloudBread 데이터가 저장되는 데이터베이스**
Behavior가 게이머의 Action이라면, Action을 기록할 Object가 Database 입니다. 예를 들어, 다음과 같은 데이터베이스의 테이블에 정보가 기록됩니다.

정보|데이터베이스 테이블|
---|---|
회원|Member
관리자|Admin
구매|Purchase
아이템|Item
멤버아이템|MemberItem
게임정보|GameInfo
스테이지|Stage
선물|Gift
공지사항|Notice
이벤트|Event
쿠폰|Coupon

CloudBread의 전체 데이터베이스 구조 및 테이블 상세 스키마 정보를 보시려면 아래 링크를 참고하세요. **[CloudBread database design](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design)**

###CloudBread DEMO 및 테스트
CloudBread는 클라이언트 게임 개발자의 편의를 위해 Demo 테스트를 위한 서버와 API를 제공합니다.
API를 테스트 하기 위해서는 개발자 준비사항 문서에 포함된 Postman을 다운로드 후 설치합니다.
Postman은 REST API를 개발하고 테스트할때 유용한 무료 도구 입니다.
1. Postman 다운로드 : http://www.getpostman.com/ 에서 다운로드 후 Mac용 또는 Windows Chrome용을 설치
2. CloudBread에서 API를 테스트 하기 위한 API목록인 Postman **[Collection을 다운로드(2016-03-26버전)](https://raw.githubusercontent.com/wiki/CloudBreadProject/CloudBread/20160326-CloudBread.json.postman_collection)**
3. 다운로드 한 collection 파일을 Postman에서 "Import"를 누르고 다운로드 한 collection 파일을 import수행
4. 좌측 collection 탭에 CloudBread collection이 보이면 완료

이제 CloudBread에서 제공하는 API를 DEMO 서버에서 테스트 가능합니다.
- Demo 서버 주소는 아무때나 변경될 수 있습니다.
- 데이터가 주기적으로 초기화 됩니다.
- 가장 작은 Cloud 단위로 서비스 중입니다. 테스트 목적으로 잠시만 사용 부탁 드립니다.

###CloudBread API 테스트
Postman collection을 잘 설치했다면 API를 호출 가능합니다.
- **공지사항 조회 - CBSelNotices** API 호출로 공지사항 데이터를 조회 가능
- **이벤트 목록 조회 - CBSelGameEvents** API 호출로 현재 사용자가 참여 가능한 이벤트를 조회 가능
- **도착한 선물 조회 - CBSelGiftItemToMe** API 호출로 현재 사용자에게 도착한 선물을 조회 가능
- **회원의 게임정보 조회 - CBComSelMemberGameInfoes** API 호출로 현재 게이머의 전역정보 조회 가능
- **회원의 랭크 조회 - GetMemberRankbyMeberID** API 호출로 특정 회원의 랭크 정보 조회 가능
- **특정 범위의 랭크 순위 조회 - GetRangeRankerInfo** API 호출로 범위 내의 랭크 정보 조회 가능
- **1등부터 X등까지 랭크 조회 - CBRank-GetTopXRanker** API 호출로 1등부터 X등까지의 랭크 정보 조회 가능
- **회원의 아이템 목록 조회 - CBSelMemberItems** API 호출로 특정 회원이 소유한 아이템 목록 조회 가능
- **구매(IAP) 조회 - CBComSelMemberItemPurchase** API 호출로 특정 회원의 구매(IAP) 정보 조회

CloudBread는 2016년 3월 기준 109개의 Behavior를 지원하고 있습니다. 전체 Behavior 리스트를 보시려면 아래 링크를 참고하세요. **[CloudBread behavior list wiki page](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-behaviors-list)**
Postman은 개발과 테스트를 위해 이용됩니다. CloudBread의 다양한 API를 게임에서 이용하기 위해서는 게임내 호출하는 예제가 필요합니다. 다음 챕터에서 관련 내용을 보실 수 있습니다.


###Unity 개발자를 위한 CloudBread API 호출 Demo
국내외에서 게임 개발에 가장 많이 이용되는 미들웨어 게임 엔진인 Unity를 이용해 CloudBread API를 호출하는 방안을 소개해 드립니다. 

- **[Unity 코딩 Demo youtube](https://goo.gl/4GGXhK)**

Demo에서 이용되는 프로젝트는 CloudBread-Client-Unity 프로젝트이며, 다음 링크에서 보실 수 있습니다.
- **[CloudBread-Client-Unity 프로젝트 ](https://github.com/CloudBreadProject/CloudBread-Client-Unity)**

###CloudBread 데이터베이스 구조, API 실행 과정 소개
이 챕터에서는 CloudBread의 DB 구조와 API를 통해 게임 사용자 유입부터 수행하는 기본 흐름을 소개합니다.
####Member 작업
Member는 기본적으로 회원의 계정 정보를 제공합니다. 즉, 로그인 및 메일주소 등의 계정 관련 정보를 저장하고 기록합니다.
MemberID|MemberPWD|Email|Name1|...|
---|---|---|---|---|
aaa|PWD|메일주소|닉네임|...

- CloudBread v2.0.x 부터는 기본 외부 인증(Facebook 인증, Google ID, Microsoft ID, 카카오 인증 등)을 이용합니다.
- Memberid는 외부 인증 제공자가 만들어주는 회원의 고유 id를 기록합니다.
- MemberPWD는 CloudBread v2.0.x 이상부터 사용하지 않습니다. 잠시 뒤, *인증처리*에서 상세하게 소개합니다.
- 인증 과정에서 권한 부여를 통해 email이나 nickname을 받거나, 사용자 입력을 통해 email, nickname을 받습니다.
- Postman의 **CBSelLoginIDDupeCheck** API를 이용해 Email과 Name1의 중복을 검사합니다.
- Email은 나중에 CS 및 사용자 식별 목적으로 필요합니다.
- Name1은 “닉네임”으로 Rank - leader board 등에서 활용됩니다.
- 넣을때는 **InsRegMember** API를 이용합니다.
- InsRegMember는 내부적으로 Members와 Gameinfo에 동시에 입력하는 로직을 수행합니다.
- Members = 계정, Gameinfo는 게이머의 속성 정보 저장에 사용
- Gameinfo의 point는 ＂랭킹＂에 이용되니 반드시 숫자만 사용
- Name1의 닉네임과 gameinfo의 point가 랭킹으로 활용
- **CBComSelMember** API로 조회 작업 수행
- **CBCOMUdtMember** API로 수정 작업 수행



###Getting Started Guide
####1. Register Azure
CloudBread is developing on Microsoft Azure Cloud Platform especially, leveraging PaaS based services. To deploy CloudBread on cloud, register free Microsoft Azure subscription in this link - **https://azure.microsoft.com/en-us/free/**
There're more free options to use Azure - Visual Studio subscriber, Startup - BizSpark, Academic - DreamSpark.

####2. CloudBread ARM
To deploy on Azure, CloudBread is using ARM - Azure Resource Manager,
please, visit official **[CloudBread-ARM project](https://github.com/CloudBreadProject/CloudBread-ARM)** and follow the deploy instructions.
For more information about ARM, visit [Azure Resource Manager](https://azure.microsoft.com/en-us/documentation/articles/resource-group-overview/) link.

####3. Set up Database
After ARM deploy task, you should set up SQL database. This task include creating database objects such as tables, constraints and stored procedures.
To set up SQL database, visit official **[CloudBread-DB-Install-Script project](https://github.com/CloudBreadProject/CloudBread-DB-Install-Script)** and follow set up SQL database instructions.
For more information about Azure SQL Database, visit [Azure SQL Database](https://azure.microsoft.com/en-us/documentation/articles/sql-database-technical-overview/) link.

####4. CloudBread deploy from Github
To deploy CloudBread project on Azure Mobile App service, we recommend to using Github deploy  method.
- 4.1 In Github, *Fork* latest CloudBread project stable branch to you Github repository.
- 4.2 Logon to Microsoft [Azure portal website](https://portal.azure.com/)
- 4.3 Go to your deployed Resource Group, open Mobile App(CloudBread frontend API service)
- 4.4 Go to *Settings*, *Continuous deployment*. Click *Choose Source*, then click *Github Repository*, and then click OK.
- 4.5 If you're first time to using Azure repository, might need to create repository login credential.
- 4.6 Choose your Github forked CloudBread repository.
- 4.7 It's automatically start deployment task.

For more information, please reference [Deploy your app to Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-deploy/) and [Continuous deployment using GIT in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-publish-source-control)

####5. CloudBread configuration - *web.config* file configuration
I CloudBread, all of service specific configuration values are located at *web.config* with default values. To connect on Azure SQL Database, Azure table storage and Redis cache, you should configure this *web.config* file. For the development purpose, I recommend to set the connectionString values in web.config. If you're using connectionString setting on Azure app service, the Azure app service will override connectionString values setting in production.
- 5.1 Logon to Microsoft [Azure portal website](https://portal.azure.com/)
- 5.2 Choose your *Resource Group*, *Azure SQL Database*, *Connection strings* and copy the *ADO.NET* connection string.
- 5.3 Paste the connection string to *web.config* file *CloudBreadDBConString* section. The code must be looks like this.
```
<add name="CloudBreadDBConString" connectionString="Server=tcp:yourservername.database.windows.net,1433;Database=yourdatabasename;User ID=yourloginid@yourservername;Password=yourpassword;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;" providerName="System.Data.SqlClient" />
```
- 5.4 In the Azure portal, in the *Resource Group* choose your *Storage Account* - *setting* - *Access Keys* and then copy *Connection strings* of *KEY1*.
- 5.5 Paste the storage account connection string to  *web.config* file *CloudBreadStorageConString* section. The code must be looks like this.
```
<add name="CloudBreadStorageConString" connectionString="DefaultEndpointsProtocol=https;AccountName=yourstorageaccountname;AccountKey=youraccountkey;BlobEndpoint=https://yourstorageaccountname.blob.core.windows.net/;TableEndpoint=https://yourstorageaccountname.table.core.windows.net/;QueueEndpoint=https://yourstorageaccountname.queue.core.windows.net/;FileEndpoint=https://yourstorageaccountname.file.core.windows.net/" />
```
- 5.5 Adding Redis connection string
Go to your depoyed redis cache and click Show *Access Keys* on Azure Management Portal and copy your "Primary connection string" and paste it on web.config file this section.
```
<add key="CloudBreadSocketRedisServer" value="yourserver.redis.cache.windows.net:6380,password=yourserverpassword,ssl=True,abortConnect=False"></add>
```
```
<add key="CloudBreadRankRedisServer" value="yourserver.redis.cache.windows.net:6380,password=yourserverpassword,ssl=True,abortConnect=False"></add>
```
```
<add key="CloudBreadGameLogRedisServer" value="yourserver.redis.cache.windows.net:6380,password=yourserverpassword,ssl=True,abortConnect=False"></add>
```
- 5.7 Download and install **[Postman](http://www.getpostman.com/)** app.
- 5.8 Download(or open cloned local repository) Postman collection file from your Github forked CloudBread repository *Tools* folder. Open the json file in editor and change all *"url": * to your CloudBread mobile app service URL. In *Postman* app, *Import* your edited collection file.
- 5.9 In *Postman* app, execute **00-ping** GET request API. The response must be "Hello". To test the database connection, execute **CBSelNotices** POST request API.

* * *

###CloudBread - *"Actor Behavior"*
####What is *Actor Behavior?*
CloudBread is using Behavior concept to implement game server engine. To build business logic list to implement game server engine, project team generalized game actor's behaviors and made the behaviors list. CloudBread Engine is implementation of these behaviors and easily add/modify behaviors as framework basis.
####CloudBread Behavior list and description
To check out, visit the **[CloudBread behavior list wiki page](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-behaviors-list)**, please.

* * *

###CloudBread API developer usage
####How to call CloudBread API in test or development environment?
For the developer test, CloudBread is using Postman app, described this page 5.7 section. If you're already installed *somestring-CloudBreadDB-testdata-insert.sql* script as part of *CloudBread-DB-Install-Script* project, you can test on Postman app, right away.
####CloudBread Client developer project
In client game development environment, you can maximize with CloudBread official developer test app.
- Unity3D - visit official **[CloudBread Client Unity](https://github.com/CloudBreadProject/CloudBread-Client-Unity)** and follow installation instructions.
- (TODO)iOS - visit official **[CloudBread Client iOS](https://github.com/CloudBreadProject/CloudBread-Client-iOS)** and follow installation instructions.
- (TODO)Android - visit official **[CloudBread Client Android](https://github.com/CloudBreadProject/CloudBread-Client-Android)** and follow installation instructions.
- (TODO)UWP-Universal Windows Platform - visit official **[CloudBread Client UWP](https://github.com/CloudBreadProject/CloudBread-Client-UWP)** and follow installation instructions.

* * *

###Authentication provider login(Facebook, Twitter, Microsoft ID, Google ID, Azure Active Directory)
####How to set up Authentication provider login?
Azure Mobile App is already set up the Authentication provider login environment. By default, you can set Facebook, Twitter, Microsoft ID and Google ID provider for your mobile game and mobile app.
####How to Register mobile game app on Authentication provider?
Please, visit this link for **[Facebook](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-how-to-configure-facebook-authentication/)**, **[Twitter](How to configure your App Service application to use Twitter login)**, **[Microsoft ID](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-how-to-configure-microsoft-authentication/)**, **[Google ID](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-how-to-configure-google-authentication/)** and **[Azure Active Directory](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-how-to-configure-active-directory-authentication/)**. After you set up the authentication on Azure Web App, all request should use Azure Mobile App Client SDK or call with **x-zumo-auth** in HTTP Request Header.
- For the developer test, CloudBread is using Postman app.
- To test the Authentication provider enabled API call in *Postman*, you must generate the **x-zumo-auth** request header value.
- You can generate this value by yourself.
- To generated the *x-zumo-auth* key you should use mobile device environment. Because, Azure Mobile App SDK is built for mobile device execution.
- After generated the *x-zumo-auth* key, replace all *x-zumo-auth* request header values in *Postman collection file* on API call dev & testing time.
- If you're using Microsoft Windows 8.x or Windows 10 for development system, visit official **[CloudBread-Dev-Authkey-Gen-win8.1](https://github.com/CloudBreadProject/CloudBread-Dev-Authkey-Gen-win8.1)** and follow installation instructions.
- If you're using Mac OS for development system, visit official **[CloudBread-Dev-Authkey-Gen-Android](https://github.com/CloudBreadProject/CloudBread-Dev-Authkey-Gen-Android)** and follow install instructions.

For more information, visit [Authentication and Authorization in Azure Mobile Apps](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-auth/) link, please.

* * *

###CloudBread API reference
- Please, visit official API reference page - **http://cloudbreadproject.github.io**

* * *

###Cloud service architecture
- CloudBread is built on full PaaS architecture
![](https://raw.githubusercontent.com/CloudBreadProject/CloudBread/master/Tools/CloudBreadArchitecture.png)

* * *

###Database design
- Please, visit CloudBread database design page. - **[CloudBread database design](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design)**

* * *

###CloudBread Socket - "*Real-time Communication*"
####What is CloudBread Socket project
This project is designed for CloudBread mobile game & app server engine to implement **real-time bidirectional communication**.
- **[CloudBread Socket project Live Demo link](http://hbh-cloudbread-socket-client.azurewebsites.net/)**
This Live Demo is built on React web framework. In client game development environment, you can reference the source code with **CloudBread official developer test app**.
- Please, visit **[CloudBread Socket project implementation guide page](https://github.com/CloudBreadProject/CloudBread-Socket)**

* * *

###CloudBread Admin website
CloudBread is support built-in Admin website to manage your game server data in various way.
To deploy CloudBread project on Azure Web App service, we recommend to using Github deploy  method. This task is identically same with CloudBread not *Azure Mobile App Service* but Azure *Azure Web App Service*.
- In Github, *Fork* latest CloudBread-Admin-Web project stable branch to you Github repository.
- Logon to Microsoft [Azure portal website](https://portal.azure.com/)
- Go to your deployed Resource Group, open Web App(CloudBread Admin website service)
- Go to *Settings*, *Continuous deployment*. Click *Choose Source*, then click *Github Repository*, and then click OK.
- If you're first time to using Azure repository, might need to create repository login credential.
- Choose your Github forked CloudBread-Admin-Web repository.
- It's automatically start deployment task.

For more information, please reference [Deploy your app to Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-deploy/) and [Continuous deployment using GIT in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-publish-source-control)


(TODO)- Admin website usage

* * *

###Redis on CloudBread
CloudBread is using Redis cahce service in leader board, in-game massive log queue storage, socket server authentication and (TODO) output Azure SQL Database data cache.
- Leader board(Ranking) service API does give you control basic rank module with *GetMemberRankbyMeberID, GetRangeRankerInfo and GetTopXRanker* API by default
- To store in-game masstive log queue storage, Azure Table Storage(CloudBread default setting) is not a best idea. In this project saveRedisLog function does it with logger object. (TODO) These redis log will be processed by scheduler services(Azure WebJobs).
- To implement socket server authentication, CloudBread issue token and save on Redis. Socket server validating this token for socket user.
- (TODO) Working on output Azure SQL Database data cache

* * *

###CloudBread scheduler
In this project is built for scheduled batch process of game server task. To deploy on Azure, visit official **[CloudBread-Scheduler](https://github.com/CloudBreadProject/CloudBread-Scheduler)** and follow the deploy instructions.

- CloudBread Scheduler service is built on Azure Webjobs. 
- Implemented by *Timer trigger* of Azure Webjob extension - https://github.com/Azure/azure-webjobs-sdk-extensions 
- The *Timer Trigger* put a message on Azure Queue Storage. 
- Azure Webjob GetMessage from Azure Queue Storage by *Queue Trigger* and process the described batch task. 
- By default, CloudBread produce DAU, HAU and DARPU statistics data. 
- For more information, check this Azure Webjob Repo - https://github.com/Azure/azure-webjobs-sdk.


###CloudBread system monitoring
####General monitoring
- Monitor service metrics
https://azure.microsoft.com/en-us/documentation/articles/insights-how-to-customize-monitoring/
- View events and audit logs
https://azure.microsoft.com/en-us/documentation/articles/insights-debugging-with-events/
- Monitor availability and responsiveness of any web site
https://azure.microsoft.com/en-us/documentation/articles/app-insights-monitor-web-app-availability/
- Receive alert notifications
https://azure.microsoft.com/en-us/documentation/articles/insights-receive-alert-notifications/

####App Service
- [Monitor Web Apps in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-monitor/)

####SQL Database
- [Troubleshoot, diagnose, and prevent SQL connection errors and transient errors for SQL Database](https://azure.microsoft.com/en-us/documentation/articles/sql-database-connectivity-issues/)
- [Monitoring Azure SQL Database using dynamic management views](https://azure.microsoft.com/en-us/documentation/articles/sql-database-monitoring-with-dmvs/)

#### Storage Account
- [Monitor, diagnose, and troubleshoot Microsoft Azure Storage](https://azure.microsoft.com/en-us/documentation/articles/storage-monitoring-diagnosing-troubleshooting/)

#### Redis
- TODO

* * *

###CloudBread system logging
#### App Service
- [Enable diagnostics logging for web apps in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-enable-diagnostic-log/)

#### SQL Database
- [Troubleshoot, diagnose, and prevent SQL connection errors and transient errors for SQL Database](https://azure.microsoft.com/en-us/documentation/articles/sql-database-connectivity-issues/)

#### Storage Account
- [End-to-End Troubleshooting using Azure Storage Metrics and Logging, AzCopy, and Message Analyzer](https://azure.microsoft.com/en-us/documentation/articles/storage-e2e-troubleshooting/)

#### Redis
- (TODO)

* * * *

###CloudBread service performance scaling
CloudBread is built on full PaaS base cloud environment and developed as stateless application. You can easily scale the CloudBread services with below articles.
#### App Service
- [Azure App Service: Scaling App Service Applications](https://azure.microsoft.com/en-us/documentation/articles/app-service-scale-readme/)
- [Scale pricing tier in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/app-service-scale/)
- [Scale instance count manually or automatically](https://azure.microsoft.com/en-us/documentation/articles/insights-how-to-scale/)

#### SQL Database
- [Azure SQL Database performance guidance for single databases](https://azure.microsoft.com/en-us/documentation/articles/sql-database-performance-guidance/)
- [Change the service tier and performance level (pricing tier) of a SQL database](https://azure.microsoft.com/en-us/documentation/articles/sql-database-scale-up/)
- (TODO)Elastic Database with Azure SQL

#### Storage Account
- [Monitor a storage account in the Azure Portal](https://azure.microsoft.com/en-us/documentation/articles/storage-monitor-storage-account/)
- [Enabling Azure Storage metrics and viewing metrics data](https://azure.microsoft.com/en-us/documentation/articles/storage-enable-and-view-metrics/)
- [Monitor, diagnose, and troubleshoot Microsoft Azure Storage](https://azure.microsoft.com/en-us/documentation/articles/storage-monitoring-diagnosing-troubleshooting/)

#### Redis

* * *

###CloudBread troubleshooting
#### App Service
- (TODO)

#### SQL Database
- [Troubleshoot, diagnose, and prevent SQL connection errors and transient errors for SQL Database](https://azure.microsoft.com/en-us/documentation/articles/sql-database-connectivity-issues/)

#### Storage Account
- [Monitor, diagnose, and troubleshoot Microsoft Azure Storage](https://azure.microsoft.com/en-us/documentation/articles/storage-monitoring-diagnosing-troubleshooting/)
- [End-to-End Troubleshooting using Azure Storage Metrics and Logging, AzCopy, and Message Analyzer](https://azure.microsoft.com/en-us/documentation/articles/storage-e2e-troubleshooting/)


#### Redis

* * * 

###Build CloudBread staging environment
#### App Service
#### SQL Database
#### Storage Account
#### Redis

* * *

###FAQ
- What is extra column sCol1~10?
This columns're room for extra data storage for more complex data handling game  purpose and could be utilize as JSON text store. Do not store data as seek target column or SQL where condition.

- Why all table column is string type - nvarchar?
CloudBread v1 was developed in ASDB v11 which did not support SQL TDE(supported in V12) or CLR encryption. Only way to encrypt data as AES encryption was do it on application side. That's the reason why every column type is nvarchar. In CloudBread v2, will sustain the table architecture for the data maintenance, without any change. Planing CloudBread v3, team will consider table schema change.

- Why can't use *leader board(ranking)* in data encrypt mode as *SQL aggreate way*
When set the data encrypt mode, all application data saved as encrypted from application side. Game point, used for rank compare, also encrypted as string in table. It means, you can't manipulate with SQL aggrecate function or ordering for ranking function. You must decrypt all point data and then execute ordering or agregate function.
In CloudBread v2 support both SQL aggreate way and redis way. in data encrypt mode, you should implement *Redis way*.

- INSERT or UPDATE?
CloudBread is using 1-to-many database logical design. For example, member : memberitem table is 1 : many style. It's piece of cake to implement UPSERT query. But, data *encrypt mode* could not check the count number of item in SQL Query. Because count number is also encrypted in table and CloudBread v1(no support CLR in ASDB V11. ASDB V12 support TDE). Planing CloudBread v3, team will consider table schema change.

- Why all datetime is UTC datetime?
In cloud based application, UTC is recommended. Please, review this article. [Manage TimeZone for Applications](http://blogs.msdn.com/b/cie/archive/2013/07/29/manage-timezone-for-applications-on-windows-azure.aspx)