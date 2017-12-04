> Last update : 2017-12-05

## CloudBread Project 설치 가이드

- 공식 프로젝트 링크 : https://github.com/CloudBreadProject/CloudBread
- 공식 프로젝트 페이스북 그룹 : https://www.facebook.com/groups/cloudBreadProject/
- 공식 API reference : http://cloudbreadproject.github.io/

이 문서에서는 CloudBread 프로젝트 설치 절차를 소개해 드립니다. CloudBread 개발자 가이드 관련 문서는 [**CloudBread Project 가이드**](https://github.com/CloudBreadProject/CloudBread/wiki/Home-kor)를 참고하세요.

기존에 CloudBread 를 배포하기 위해 사용하였던 방법이 아닌, 새로운 방법으로 배포 방법을 개발 진행하고 있습니다.
본 문서에서는 CloudBread 서버 배포만 다루고 있으며, 추가적인 Admin-web, Socket 서버는 다루고 있지 않습니다. (곧 업데이트 할 예정입니다.)

만약 본 문서대로 따라하신 이후에, Admin-Web을 사용하시고 싶으시다면, 아래 링크 부터 따라하시면 됩니다.

https://github.com/CloudBreadProject/CloudBread/wiki/Install-guide-kor#cloudbread-socket-%EC%84%A4%EC%B9%98

(위 링크는 기존에 배포하던 방식을 설명하는 문서입니다. 약간 방식이 달라서, 따라 하시는데 어려움이 조금 있을 수도 있습니다.. ㅠㅠ)

_ _ _

### CloudBread 설치 준비사항

이 문서는 CloudBread 설치 작업 전 미리 수행해야 할 작업들을 소개합니다.
- Microsoft ID 가입 후 체크 : 가입 여부 확인은, https://mail.live.com 에 접속해 메일박스가 보이면 정상 계정입니다.
- Microsoft Azure 등록 : CloudBread는 Microsoft Azure 클라우드 서비스의 PaaS 플랫폼을 이용해 개발되었습니다. CloudBread를 배포하기 위해서 먼저, Azure 등록을 수행해야 하며 무료 등록을 다음 링크에서 수행 가능합니다.(Chrome 브라우저에서 불가하며, IE도 버전에 따라 설치가 안될 수 있다고 합니다.) https://azure.microsoft.com/ko-kr/free/
 - 무료로 Azure를 사용하기 위해 추가적으로, MSDN 구독이 있거나, Startup - BizSpark 가입자일 경우에도 무료로 사용 가능합니다.
 - 2015년 4월 공개된 [Visual Studio Dev Essentials](https://myprodscussu1.app.vssubscriptions.visualstudio.com)에서 매월 충전되는 25불 무료 크레딧도 가능합니다.
- Github 가입 : https://github.com/ 에서 가입 하세요. 자신의 Repository로 Fork 할때 필요합니다.
- Slack 가입 : http://slack.com 에서 가입하시고, 기본 그룹을 설정하세요.(CloudBread Scheduler 서비스의 알림 용도로 기본 사용)
- Postman : http://www.getpostman.com/ 에서 다운로드 후 Mac용 또는 Windows Chrome용을 설치합니다.
- SQL Server 2014 클라이언트 : Azure의 SQL Database 관리를 위한 툴입니다. [SQL 2014 다운로드 링크](https://www.microsoft.com/ko-KR/download/details.aspx?id=42299)에서 32비트 또는 64비트 버전에 맞는 관리도구를 다운로드 합니다. “MgmtStudio 32BIT\SQLManagementStudio_x86KOR.exe” 또는, “MgmtStudio 64BIT\SQLManagementStudiox64_KOR.exe”를 선택해 설치합니다.
 -  **게임 서버 개발자라면**, 전체 기능을 자신의 개발 환경에서 사용하기 위해 관리 툴만 설치가 아니라 ExpressAndTools 32BIT\SQLEXPRWT_**x86**_KOR.exe 또는 ExpressAndTools 64BIT\SQLEXPRWT_**x64**_KOR.exe을 설치합니다.
- node.js 설치 https://nodejs.org/en/ 사이트에서 v5.7 이상의 Stable 버전을 설치합니다.(2016년 3월 기준 5.7.1 버전)
- Visual Studio 커뮤니티 2015 : [Visual Studio 2015 커뮤니티 다운로드](https://www.visualstudio.com/ko-kr/products/visual-studio-community-vs.aspx)에서 받으실 수 있으며 페이지 하단 용도에 맞게 설치하세요.(설치에 30분 가량 소요됩니다.)
- Visual Studio 2015 업데이트 : [Visual Studio 업데이트 페이지](https://www.microsoft.com/en-US/download/details.aspx?id=49989)에서 버전에 맞는 설치가 가능합니다.
- Azure SDK 2.8 for Visual Studio 2015 설치 : [Azure SDK 다운로드 페이지](https://azure.microsoft.com/en-us/downloads/)에서 VS 2015 버전용 다운로드를 설치 하시면 됩니다.


_ _ _

### Cloud로 리소스 배포
이 문서는 ARM을 통해 리소스들(SQL server, web app, mobile app 등)의 배포를 하기 위한 방법을 기술합니다.
배포는 [CloudBread-ARM](https://github.com/CloudBreadProject/CloudBread-ARM) 에서 하실 수 있습니다.

CloudBread를 배포 과정 데모 영상 : **[ARM을 통한 서버 배포](https://youtu.be/ejhehPURsjw)**

