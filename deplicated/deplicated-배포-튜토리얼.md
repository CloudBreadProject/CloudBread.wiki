This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *

##CloudBread 배포 절차 튜토리얼 가이드
이 튜토리얼 가이드를 수행하기 위해서는 먼저 Visual Studio가 구성되어 있고, Microsoft Azure를 사용 가능한 상태이어야 한다. Wiki의 문서 내용을 참조


###1. 프로젝트 다운로드 및 실행
https://github.com/CloudBreadProject/CloudBread 링크에서 프로젝트를 다운로드(또는 Fork 등) 하고 압축을 풀어서 CloudBread. sln 파일을 시작해 솔루션을 연다. 
만약, Windows 8에서 실행가능하다는 메세지가 뜰 경우 Windows 8 스토어앱이 테스트 프로젝트로 포함되어 있기 때문이며 해당 프로젝트를 로드하지 않고 실행 해도 문제 없다.

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide31.JPG)

###2. 클라우드 서비스 설정 - (1) 저장소(Storage) 생성
1) https://manage.windowsazure.com 접속  
2) 좌하단 “새로만들기” – “데이터 서비스” – “저장소” – “빨리만들기”  
3) URL에 “저장소” 이름 생성  
4) 위치 / 선호도 그룹에 “일본 서부”(또는 원하는 지역) 선택  
5) 복제 – “로컬 중복” 선택 (참고링크)

저장소 계정 생성은 보통 1분 이내 완료됨

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide33.JPG)

###2. 클라우드 서비스 설정 - (1) 데이터를 저장할 DB생성(Import로 생성)
요약 : BACPAC으로 생성된 DB를 Azure의 Blob에 올려두고 이 파일을 Import해 SQL Database 생성

먼저, Azure Storage Explorer 툴을 다운로드하고 설치 – Azure의 저장소를 UI로 관리 가능한  도구 - http://azurestorageexplorer.codeplex.com/ 

https://manage.windowsazure.com 접속해 저장소 이름과 엑세스 키 확인
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide35.JPG)
1) 저장소이름  – 목록에서 조금 전 생성한 저장소 선택 – 상단에 “저장소이름”   
2) 저장소 엑세스키 – 맨 아래 “엑세스키 관리” 클릭  
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide35.JPG)
3) “기본 엑세스키” 가 저장소 엑세스키  

###2. 클라우드 서비스 설정 - (2) Azure Storage Explorer 실행
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide38.JPG)
1) Add Acoount 클릭  
2) Storage Account Name에 위의 “저장소 이름” 입력  
3) Storage Account Key에 위의 “기본 엑세스키” 입력  
4) Test Access 수행하고 성공하면 “Save”    

###2. 클라우드 서비스 설정 - (3) Azure Storage Explorer에서 Blob 컨테이너에 BACPAC 업로드
Azure Storage Explorer 접속 후
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide40.JPG)
1) New – Blob Container 선택    
2) “cloudbreadblob” 생성  
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide41.JPG)
3) 생성 후 cloudbreadblob에서 “upload” 클릭  
4) 다운로드 받은 프로젝트 – tools 폴더의 BACPAC 파일 선택 후 업로드 (CB0330_withTestData.bacpac)  

###2. 클라우드 서비스 설정 - (4) 업로드한 BACPAC 파일로 Azure SQL DB생성
1) Azure 관리자 포털 접속 : https://manage.windowsazure.com   
2) 좌하단 “새로만들기” – “데이터서비스” – “SQL 데이터베이스” – “가져오기”  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide43.JPG)

3) BACPAC URL에서 폴더 클릭 – 저장소 선택 – BACPAC 파일 선택 후 열기 클릭  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide44.JPG)

4) 이름 – “CloudBreadDB” 입력  
5) 서비스 계층 – 가장 싼 “Basic” 선택 (추후 아무때나 Scale Up 가능)  
6) 서버 – “새 SQL 데이터베이스 서버” 선택(만약 기존 사용 서버가 있다면 사용도 가능)  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide45.JPG)
7) 서버 로그인 ID / PWD 넣고 지역은 “일본 서부”(또는 원하는 지역) 선택   


###2. 클라우드 서비스 설정 - (5) 프론트엔드 게임 서버를 위한 Azure Mobile Service 생성
Azure 관리자 포털에서 좌하단 “새로 만들기” – “계산” – “모바일 서비스” – “만들기”
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide47.JPG)
1) URL 입력  
2) 데이터베이스는 “기존 SQL 데이터베이스 사용” 선택  
3) 지역 “일본 서부”  
4) 백 엔드 – “.NET” 선택 – 다음 클릭  
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide49.JPG)
5) 데이터베이스 선택 – 조금 전 BACPAC을 업로드해 새로 생성한 서버 선택  
6) 생성한 데이터베이스 서버 로그인 ID / PWD 입력  

###2. 클라우드 서비스 설정 - (6) 관리자 페이지를 위한 Azure Website 생성
Azure 관리자 포털에서 좌하단 “새로 만들기” – “계산” – “웹앱” – “빨리 만들기”
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide51.JPG)
1) URL 입력  
2) 앱 서비스 계획 “일본 서부” 선택(저의 캡처 화면과 약간 다를 수 있습니다.)  


###3. Visual Studio에서 배포 수행 - (1) web.config 파일 수정
Visual Studio의 CloudBread 프로젝트의 web.config 파일을 열고 <ConnectionStrings> 요소의 항목들을 수정

`<!-- 로컬 테이블 스트링 -->  
<add name="CloudBreadDBConString" connectionString="Server=tcp:DB서버주소,1433;Database=DB명;User ID=유저아이디;Password=패스워드;Trusted_Connection=False;Encrypt=True;Connection Timeout=30;" providerName="System.Data.SqlClient" />    
<add name="CloudBreadStorageConString" connectionString="DefaultEndpointsProtocol=https;AccountName=저장소계정이름;AccountKey=저장소키;" />`  

완료된 스트링을 이런 식으로 생성됨.

`<!-- 로컬 테이블 스트링 -->  
<add name="CloudBreadDBConString" connectionString="Server=tcp:abcdefg.database.windows.net,1433;Database=CloudBreadDB;User ID=user@abcdefg;Password=passwrod;Trusted_Connection=False;Encrypt=True;Connection Timeout=30;" providerName="System.Data.SqlClient" />  
<add name="CloudBreadStorageConString" connectionString="DefaultEndpointsProtocol=https;AccountName=cloudbreadstorage;AccountKey=keykeykeykey;" />`  


###3. Visual Studio에서 배포 수행 - (2) web.config 파일 수정 - DB서버/DB명/id/pwd 확인 방법
만약, .NET 개발 경험이 있거나, Visual Studio에서 “연결 문자열”에 대해 설정 경험이 있다면 
바로 Azure 관리자 포털에서 “SQL 데이터베이스” 선택 – “대시보드”탭 – “연결 문자열 표시”의 내용을 복사해 web.config 파일의  connection string에 복사해 사용 

연결 문자열 설정 과정이 처음일 경우
1) DB서버 주소 – 관리자 포털 확인  
2) 관리자 포털에서 “SQL 데이터베이스” 선택  
3) 목록들 중 생성한 데이터베이스 클릭  
4) 하단에 “서버” 부분에 서버 주소 또는 “대시보드” 부분에 “서버 이름” 항목에서 서버 주소 확인 가능  
5) DB명은 “CloudBreadDB”로 설정(다른 이름일 경우 포털의 SQL 데이터베이스에서 확인해 설정  
6) id / pwd는 관리자 포털에서 “SQL 데이터베이스” 선택 – “대시보드”탭 – “연결 문자열 표시”를 보면 id를 볼 수 있고 비밀번호는 입력한 비밀번호 입력  

###3. Visual Studio에서 배포 수행 - (3) web.config 파일 수정 - 저장소 계정이름 / 저장소키
Visual Studio에서 배포 수행을 위한 Azure의 저장소 계정이름 / 저장소키 확인 절차  
관리자 포털 – “저장소” – 생성한 저장소 선택 – 하단 “엑세스 키 관리” 에서 “저장소 계정 이름”과 “기본 엑세스 키”를 web.config 파일에 복사해 이용  

수정된 web.config를 저장  

###3. Visual Studio에서 배포 수행 - (4) CloudBread 프로젝트 배포 수행  
Visual Studio에서 프론트 엔드 게임 서버인 CloudBread 프로젝트에 대해 배포를 수행 
1) Visual Studio 솔루션 익스플로러에서 “CloudBread” 프로젝트 마우스 우클릭 – “게시(Publish)” 클릭  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide56.JPG)

2) “게시 대상 선택” 에서 “Microsoft Azure Mobile Service” 선택  
3) Visual Studio에서 Microsoft ID로 로그인 하면, 조금 전 생성한 Azure Mobile Service 리스트에서 선택 가능  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide57.JPG)

4) 자동으로 게시를 위한 프로필 정보를 가져옴 “다음” 클릭  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide58.JPG)

5) Database 연결 문자열 설정 화면 나옴 – 다음 클릭  
참고로, Azure는 개발시의 연결 문자열과 배포시 연결 문자열 처리를 위해 web.config의 연결 문자열을 이렇게 배포시 오버라이드 할 수 있음. 배포 후에도 Azure 관리자 포털 – 해당 서비스의 “구성” 탭에서 연결문자열을 오버라이드도 가능. 현재는 web.config 파일을 배포 환경에 맞춰 설정한 상태이기 때문에 따로 수정하지 않고 통과.
6) 게시(Publish) 클릭 후 게시 수행  
7) 게시가 완료되면 브라우저가 열리고 자동으로 프론트엔드 사이트 열림  

###4. Visual Studio에서 배포 수행 - CloudBread 프론트 엔드 게임 서버 API 테스트 

1) 배포가 완료되면 CloudBread 테스트 가능. API 웹사이트이며 CloudBread가 제공하는 API를 브라우저에서 호출 테스트 가능  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide60.JPG)

2) 왼쪽 아래 “try it out” 수행  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide61.JPG)

3) 프러덕션 환경이기 때문에 “응용프로그램 키”가 있어야 접근 가능 – 인증창이 뜨고 인증창의 비밀번호 부분에 Azure Mobile service의 “응용프로그램 키”를 복사해 넣으면 통과됨. 실제 모바일 디바이스에서는 클라이언트의 앱이나 게임에 배포 되어야 함(예제 응용프로그램 참조)  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide62.JPG)

4) Azure 관리자 포털 – “모바일 서비스” – 생성한 모바일 서비스 선택 후 하단 “키 관리” 버튼을 눌러 “응용프로그램 키” 복사  

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide63.JPG)

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide64.JPG)

5) CloudBread가 제공하는 API 리스트가 나오고 “CBSelGameEvents” 선택 후 상단 “try it out” 하고 “Send”를 누르면 Json 메세지를 보내고 리턴값을 받음. 현재 테스트를 위한 기본 데이터가 포함되어 있어서 작동하는 것임.  
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide65.JPG)

정상적으로 데이터가 보이면 CloudBread 프로젝트 배포 완료  


###5. CloudBreadAdminWeb 관리자 페이지 프로젝트 배포 - (1) web.config 파일 설정
1) 관리자 페이지 배포 과정이고 CloudBread 프로젝트 배포와 유사함  
2) CloudBreadAdminWeb 프로젝트 루트의 “web.config” 파일을 열고 연결 문자열 편집 필요  
3)  총 세 부분이고   
- CloudBreadDBConString
- CloudBreadStorageConString
- CloudBreadDBAdminEntities
부분에 연결 문자열 작성 – CloudBread 프로젝트와 문자열 같음.  
4) CloudBreadDBAdminEntities 연결 문자열은 관리자 페이지에서 사용하는 Entity Framework 연결 문자열로 기존과 약간 틀림.   마찬가지로 서버주소와 DB명, ID와 PWD를 넣고 저장  

###5. CloudBreadAdminWeb 관리자 페이지 프로젝트 배포 - (2) Visual Studio에서 배포
1) Visual Studio 솔루션 익스플로러에서 “CloudBreadAdminWeb” 프로젝트 마우스 우클릭 – “게시(Publish)” 클릭   
2) “게시 대상 선택” 에서 “Microsoft Azure Website” 선택    
3) Visual Studio에서 Microsoft ID로 로그인 하면, 조금 전 생성한 Azure Websites 리스트에서 선택 가능   
4) 자동으로 게시를 위한 프로필 정보를 가져옴 “다음” 클릭   
5) Database 연결 문자열 설정 화면 나옴 – 다음 클릭  
참고로, Azure는 개발시의 연결 문자열과 배포시 연결 문자열 처리를 위해 web.config의 연결 문자열을 이렇게 배포시 오버라이드 할 수 있음. 배포 후에도 Azure 관리자 포털 – 해당 서비스의 “구성” 탭에서 연결문자열을 오버라이드도 가능. 현재는 web.config 파일을 배포 환경에 맞춰 설정한 상태이기 때문에 따로 수정하지 않고 통과.  
6) 게시(Publish) 클릭 후 게시 수행  
7) 게시가 완료되면 브라우저가 열리고 자동으로 관리자 페이지 웹사이트 열림  

###5. CloudBreadAdminWeb 관리자 페이지 프로젝트 배포 - (3) 관리자 페이지 로그인
1) 게시가 완료되면 로그인 페이지가 열리고 기본 테스트 계정으로 입력된   
CBAdmin / P@ssw0rd 
계정으로 로그인

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide69.JPG)  

2) 로그인이 완료되면 상단 메뉴를 통해 CloudBread 전체 데이터에 대한 CRUD(조회,삽입,수정,삭제) 과정이 가능  
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide70.JPG)

###6. 로컬 개발환경 구성 - 서버 개발자
서버 개발자이고 로컬에 개발환경이 필요할 경우 로컬이나 사내망에 SQL서버를 설치해 개발에 사용할 경우 web.config 파일의 연결 문자열을 (local) 서버 등으로 수정해 사용해 로컬에서 작업 가능. 

예를 들면, 아래처럼 연결 문자열을 구성하고 테스트 가능. 

`<!-- 로컬 테이블 스트링 -->
    <add name="CloudBreadDBConString" connectionString="Data Source=(local);Initial Catalog=CloudBreadDB;Integrated Security=True;MultipleActiveResultSets=True" providerName="System.Data.SqlClient" />
`

CloudBread 프로젝트와 CloudBreadAdminWeb 프로젝트에 둘 다 구성해 두고 사용 가능
개발 환경에서 연결 문자열을 사용할 경우 Local의 DB를 쓰고 배포 테스트시 web.config의 연결 문자열을 오버라이드 하기 위해 Azure의 포털에서 다음처럼 연결 문자열을 오버라이드 가능
![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide27.JPG)

CloudBread Azure Mobile Service와 CloudBreadAdminWeb Azure Websites에 대해 "구성" 탭의 "연결 문자열" 부분을 수정하면 연결 문자열 오버라이드 가능. 또는 Visual Studio에서 배포시 연결 문자열 오버라이드 방법도 있음.

개발시스템 또는 테스트 서버에 SQL서버가 설치되어 있을 경우 BACPAC 파일 가져오기를 SQL서버에서 수행해 DB 관련 개발 진행

![](https://github.com/CloudBreadProject/CloudBread/blob/master/Tools/images/Slide71.JPG)

Azure 저장소의 데이터를 보려면 이미 설치한 Azure Storage Explorer를 이용해 조회나 테스트 가능