This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *

### 데이터베이스 스키마 디자인
CloudBread 테이블 리스트 및 테이블 명세서 Wiki 페이지
CloudBread 프로젝트의 테이블 구조로 현재 SQL서버와 Azure SQL Database에서 모두 동작하도록 디자인 및 개발
스키마 디자인 과정에서 데이터 암호화 구현을 위해 대부분의 사용자 인터렉션 컬럼들은 문자열형으로 처리되어 있음

CloudBread의 암호화는 data에 대한 AES 암호화를 기본으로 제공하고 DB 역시 암호화된 데이터를 그대로 저장하는 형태로 구성
암호화된 데이터를 다루는 Stored Procedure와 데이터 처리 로직이 많기 때문에 테이블 명세를 살필때 참고 하길 권장
- - -
####테이블 명세서의 Term과 참고항목
ATS : Azure Table Storage(Azure의 Key Value NoSQL PaaS 서비스)로 최소 모델을 최초 기획. ATS의 Index등 제한으로 SQL DB 기본 사용으로 변경되었으나, 향후 ATS와 Azure Document DB로 추가할 준비가 되면 하방 저가 서비스를 추가 branch로 개발할 예정

Logical Type : 최초 데이터베이스 스키마 디자인과 로직 나열시 사용한 타입

Physical Type : 실제 Database의 Table에 적용된 Data Type이고 암호화 여부에 의해 구성된 Data Type

PK, Index, Constraint : Primary Key와 인덱스, 제약 조건에 대한 항목으로 사용되며 C(Clusered Index), NC(Non Cludsterd Index), Unique(Unique Constraint)를 의미. 인덱스의 여부와 향후 관리자 페이지등에서 암호화된 데이터를 Where 조건으로 검색할 경우 제약은 다음.

Default Value : null으로 클라이언트에서 insert할 경우 기본값. 모든 컬럼들은 null value를 받지 않기 위해 default('') 값을 처리하며 datetime이나 숫자형, Bool 데이터의 경우 그에 맞는 default value를 지정함

- - -

####테이블 리스트
Members : 회원 정보 

MemberGameInfoes : 회원 게임정보 (1:1) 

AdminMembers : 관리자 정보 

MemberItemPurchases : 회원 구매 테이블 (1:N) 

ItemList : 아이템 – 사용자에게 소속될 수 있는 개체 리스트 

MemberItem : 회원-아이템 (1:N) 

MemberGameInfoStages : 회원-스테이지(1:N) 

GiftDepositories : 선물보관 

Notice : 공지사항 

GameEvents : 이벤트 

GameEventMember : 이벤트에 참여한 멤버 

Coupon : 쿠폰 

CouponMember : 쿠폰을 사용한 멤버 

MemberAccountBlockLog : 계정 사용 정지 기록 테이블 

ServerInfo : 서버정보 

- - -

#### 테이블 명세 페이지
CloudBread 테이블 명세는 Onedrive에 공유 되어 있으며 아래 링크에서 참조
####[CloudBread 테이블 명세 링크](http://1drv.ms/1PsfNR2)

PS.
테이블 명세와 관련된 질문이나 의견은 issue 올려 주시거나 [Facebook 그룹에서](https://www.facebook.com/groups/cloudBreadProject/) 알려 주세요.

2015년 4월 24일 Markdown 작업 중이며 작업 완료되면 onedrive가 아니라 github wiki에서 자체 공유 예정