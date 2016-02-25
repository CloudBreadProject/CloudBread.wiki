###CloudBread database schema
In this wiki page, we will discuss CloudBread project database table schema design.
- - -
####==Members== table schema
SQL Database|Logical type|Physical Type(encryption)|PK, Index, Constraint|Default Value|Note
---|---|---|---|---|---|
MemberID|string|nvarchar(256)|PK, NC Index||회원ID
MemberPWD|string|nvarchar(256)|||Hash 암호화
EmailAddress|string|nvarchar(450)|NC Index, Unique||메일주소
EmailConfirmedYN|bool|nvarchar(40)||N|가입시 메일 보내고 체크 되었는지 여부
PhoneNumber1|string|nvarchar(50)|||전화번호1
PhoneNumber2|string|nvarchar(50)|||전화번호2
PINumber|string|nvarchar(100)|||주민번호/SSN
Name1|string|nvarchar(100)|NC Index||이름1
Name2|string|nvarchar(100)|||이름2
Name3|string|nvarchar(100)|||이름3
DOB|string|nvarchar(50)|||YYYYMMDD
RecommenderID|string|nvarchar(256)|||추천인 / MemberID 값 재귀
MemberGroup|string|nvarchar(50)|||관리자 페이지 관리 목적으로 사용. 관리자 페이지에서 선물 프로모션 등으로 식별
LastDeviceID|string|nvarchar(128)|NC Index||최종로그인 장치ID
LastIPaddress|string|nvarchar(128)|||최종로그인 IP주소
LastLoginDT|datetime|nvarchar(64)|||최종로그인시각
LastLogoutDT|datetime|nvarchar(64)|||최종로그아웃시각
LastMACAddress|string|nvarchar(128)|||최종로그인 MAC주소
AccountBlockYN|bool|nvarchar(40)|||계정블록 여부
AccountBlockEndDT|datetime|nvarchar(64)|||계정블록 해제 일시
AnonymousYN|bool|nvarchar(40)|||UTC
3rdAuthProvider|string|nvarchar(128)|||3rd party 인증 제공자
3rdAuthID|string|nvarchar(256)|NC Index||인증ID
3rdAuthParam|string|nvarchar(256)|||인증추가정보
PushNotificationID|string|nvarchar(512)|NC Index||푸쉬 등록 ID
PushNotificationProvider|string|nvarchar(256)|||푸쉬제공자
PushNotificationGroup|string|nvarchar(256)|||푸쉬그룹
sCol1|string|nvarchar(MAX)|||여분 컬럼
sCol2|string|nvarchar(MAX)|||
sCol3|string|nvarchar(MAX)|||
sCol4|string|nvarchar(MAX)|||
sCol5|string|nvarchar(MAX)|||
sCol6|string|nvarchar(MAX)|||
sCol7|string|nvarchar(MAX)|||
sCol8|string|nvarchar(MAX)|||
sCol9|string|nvarchar(MAX)|||
sCol10|string|nvarchar(MAX)|||
TimeZoneID|string|nvarchar(40)||Korea Standard Time|암호화 안함 / UTC 날짜 변환을 위한 TimeZone https://msdn.microsoft.com/en-us/library/gg154758.aspx
HideYN|bool|nvarchar(1) ||N|암호화 안함 / 숨김여부 / 관리목적
DeleteYN|bool|nvarchar(1)||N|암호화 안함 / 삭제여부 / 완전삭제 필요시 월배치에서 Y인 데이터를 ATS로 Archive 후 삭제
CreatedAt|datetimeoffset(7)|datetimeoffset(7)|C Index|(sysutcdatetime())|암호화 안함
UpdatedAt|datetimeoffset(7)|datetimeoffset(7)||(sysutcdatetime())|암호화 안함
DataFromRegion|string|nvarchar(64)|||암호화 안함 / 권운 프로젝트 / Region 명
DataFromRegionDT|string|datetimeoffset(7)|||암호화 안함 / 권운 프로젝트 / Region Handler 처리 일시
