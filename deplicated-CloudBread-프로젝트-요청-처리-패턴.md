This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *

###CloudBread 프로젝트 구성

CloudBread는 다음 프로젝트로 세분화 되어 구성됨
- CloudBread 프로젝트
  프론트 엔드 게임서버 역할을 수행하며 Azure Mobile Service 프로젝트로 구성됨.
  클라이언트의 요청을 받아 처리하는 역할 수행
- CloudBreadAdminWeb 프로젝트
  관리자 페이지 웹사이트로 서버의 데이터를 관리하고 모니터링 하는 웹사이트로 Azure Website 프로젝트로 구성됨
- CloudBreadLib 프로젝트
  공통 라이브러리 프로젝트로 암호화 등의 처리를 수행
- CloudBreadWindowsStoreAppTestTool
  Windows 8 기반 클라이언트 호출 테스트 앱
- CloudBreadWorkerRole 
  주기적으로 배치 작업을 수행하는 작업자 프로세스로 Queue에 들어온 Message로 작업을 실행

###CloudBread 프로젝트 요청 처리 패턴
- 클라이언트 디바이스는 JSON 포맷, HTTP 방식으로 CloudBread 프론트엔드 게임서버로 Request 보냄.

    호출 예제

    로그인ID중복체크 : SelLoginIDDupeCheck

    ID 정보를 서버로 전달하면 서버는 중복ID인지 아닌지를 응답


    `{  
  	memberID = “member1”  
    }  `

- CloudBread 프론트엔드 게임서버는 JSON 데이터로 필요한 비즈니스 루틴을 수행해 결과를 String 또는 JSON으로 클라이언트로 리턴.


- CloudBread 프로젝트 코드의 Controller가 API로 Request를 받고 Controller 내부에서 Stored Procedure로 데이터를 처리.
- 데이터 수정/입력/삭제 처리 로직은 모두 Log성 데이터를 저장 처리하기 위한 로거 기본 포함되어 Azure Table Storage(기본설정)나 Azure Queue Storage, SQL DB로 web.config 파일을 수정해 저장 가능 

  `<add key="CloudBreadLoggerSetting" value="ATS"></add>`