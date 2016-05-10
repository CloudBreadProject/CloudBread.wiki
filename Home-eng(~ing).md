Last update : 2016-05-11

##CloudBread Project Guide

- Official Project link : https://github.com/CloudBreadProject/CloudBread
- Official Project SNS(Facebook) group : https://www.facebook.com/groups/cloudBreadProject/
- Official API reference : http://cloudbreadproject.github.io/

This document introduces CloudBread using procedure for developers. If you want to find document about install guide, refer to **[CloudBread install guide](https://github.com/CloudBreadProject/CloudBread/wiki/Install-guide-kor)**

###Open source Project
CloudBread is free opensource project(**MIT License**) that provide almost function for mobile app and game.

**Povide more than 100 Business Logic**
- Mobile game developers can focused on developing mobile app
- Only call the CloudBread API adjusted parameters
- Provide example test app, Postman collection for development and test
- Do not have to make the function of calling Restful API

**Construct the small~large scale of back-end server by Cloud**
- Cloud's advantages use as it is, thereby develop in cloud environment.
- If server were extended, mobile game and app are not changed.
- Select the Scale-up and Scale-out are free.
- Only use the fitable game services. ( except the real time communication, deal with bulk of log data and so on... )

**Provide security, administration and information of statistics**
- Selectively use the Authentication and Data encryption(AES256)
- Provide GM admin tool (CloudBread-Admin-Web project)
- Provide batch for basic statistics (DAU, HAU, DARPU ...)
- Provide free tech education (Hackathon, Camp ...)

_ _ _

###CloudBread server and game client communication
CloudBread can selectively use real time Socket server to API server(Core server). Communication between cloudBread and game client is as below. Real time communication part descript later. 
- HTTP protocol
- Restful API
- JSON format

For example, check event API **SelGameEvents**  HTTP Request structure
```
{
    memberID = "member1"
}
```
**SelGameEvents** return to HTTP Response structure
```
{
	EventID ="eventID1", EventName="cristal1", period=…
	EventID =“"ventID2", EventName="good item1", period=…
	EventID ="eventID13", EventName="bonus item", period=…
}
```
In CloudBread, APIs such as **SelGameEvents** are labeled as Behavior and give generalized APIs. In other words, API Game Logic = Behavior and Game Logic = API. So, if you add or fix the API functions, you can modify easily through framework. 

**CloudBread's Behavior list**
CloudBread support 109 Behavior on Mar 2016 basis. If refer to all of the Behavior list, go to the below link. 
**[CloudBread behavior list wiki page](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-behaviors-list)**

**CloudBread's Databases**
If Behavior is gamer's Action, registed Action Object is Database. For example, recored the database information as below.

info|database table|
---|---|
Member|Member
Admin|Admin
Purchase|Purchase
Item|Item
Member item|MemberItem
Game information|GameInfo
Stage|Stage
Gift|Gift
Notification|Notice
Event|Event
Coupon|Coupon

If you want to refer to CloudBread's all of database structure and detail schema info, go to the below link. 
**[CloudBread database design](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design)**

_ _ _

###CloudBread DEMO and Test
CloudBread provide Server and API for Demo test to client game developers.
If you want to test the API, Download the Postman included in developer preparation doc. 
Postman is very useful free tool for developing the REST API.
- Postman Download : Go to http://www.getpostman.com/ and Mac or Windows Chrome version download.
- API list for test in CloudBread **[Collection download(2016-03-26 ver)](https://raw.githubusercontent.com/wiki/CloudBreadProject/CloudBread/20160326-CloudBread.json.postman_collection)**
- In Postman, click the "Import" button and apply the downloaded collection file.
- Collection tab in left side, Complete in case you find CloudBread collection.

Now, you can test CloudBread's API in DEMO server.
- Demo server address can be changed any time.
- Data is initialized periodically.
- Demo server is smallest price of cloud service. Please, only use purpose of test.

_ _ _

###CloudBread API Test
If you instgall Postman collection well, you can call the API.
- **Notification inquiry - CBSelNotices** API call, can check notification data.
- **Event list inquiry - CBSelGameEvents** API call, can check if this user can participate the event.
- **Arrived gift inquiry - CBSelGiftItemToMe** API call, can check the arrived gift of user.
- **Member's info inquiry - CBComSelMemberGameInfoes** API call, can check gamer's info.
- **Member rank inquiry - GetMemberRankbyMeberID** API call, can check user's rank.
- **specific range ranking inquiry - GetRangeRankerInfo** API call, can check a range of rank.
- **First ~ xth rank inquiry - CBRank-GetTopXRanker** API call, can check first~Xth rank.
- **Member's item list inquiry - CBSelMemberItems** API call, can check gamer's item list info.
- **Purchase(IAP) inquiry - CBComSelMemberItemPurchase** API call, can check purchase(IAP) info.

CloudBread support 109 Behavior on Mar 2016 basis. If refer to all of the Behavior list, go to the below link. 
**[CloudBread behavior list wiki page](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-behaviors-list)**

Postman is used for CloudBread development and test. For use of CloudBread's various API, you need example of calling API in game. You can see next chapter.

_ _ _

###For Unity developers, CloudBread's API call Demo
Using the famous game engine 'Unity', We introduce how to CloudBread's API call.

- **[Unity coding Demo youtube](https://goo.gl/4GGXhK)**

Project in Demo is CloudBread-Client-Unity project, and you watch the here the link.
- **[CloudBread-Client-Unity Project ](https://github.com/CloudBreadProject/CloudBread-Client-Unity)**

_ _ _

###Introduce CloudBread Database structure, API process course
This chapter introduce the CloudBread's DB structure and basic flow through the API.
####Member operation
Member fundamentally provide member's account info. Namely, Record the information of login, mail address and so on.

MemberID|MemberPWD|Email|Name1|...
---|---|---|---|---|
aaa|PWD|aaa@aaa.com|nickname a|...
bbb|PWD|bbb@bbb.com|nickname b|...

- Since CloudBread v2.0.x, provided basic outside authentication (Facebook auth, Google ID, Microsoft ID, Kakao auth ..).
- Memberid is recorded member's characteristic id created outside authenticator.
- MemberPWD hasn't used since CloudBread v2.0.x ver. After a while, introduce the *Auth handling*.
- In the process of auth, if you accept the email, nickname through authorization or user input.
- Using the Postman's **CBSelLoginIDDupeCheck** API, check the duplication between Email and Name1.
- Email info is needed for CS or identifing user later.
- Name1 is “nickname” and used in Rank - leader board and so on.
- For insert, use the **InsRegMember** API.
- InsRegMember internally conduct logic that input data of Members and Gameinfo.
- Members = account, Gameinfo is used for gamer's attribute info.
- Point in Gameinfo only use number. Cuz point is used "Ranking".
- Name1's nickname and gameinfo's point are used ranking.
- **CBCOMSelMember** API can check member.
- **CBCOMUdtMember** API can modify member info.

**FAQ.**
Where everything goes to all of the sCol in table?
- Extra column. If data have many attributes, you can store the JSON format in sCol. sCol column can store VARCHAR(MAX).

###GameInfo
MemberID|Level|Exp|Point|...
---|---|---|---|---|
aaa|10|10000|100|...
bbb|20|20000|200|...

- GameInfo store the gamer's global attributes, it is different to MemberItem introduced later.
- 1:N의 관계로 아이템과 같은 소유물 저장은 MemberItem을 사용
- "차차차" 같은 게임의 게이머가 소유하는 여러대의 자동차 + 자동차별로 등록된 속성(최고 속력, 차레벨 가속도…) 어떻게 저장 할하는게 좋을까?
 -  Memberitem에 1개의 자동차 + cCol1~10에 아이템의 속성들을 저장
 -  여분의 컬럼이 부족할 경우 sCol에 json으로 저장 추천
 - 카테고리 컬럼을 활용해 식별자로 사용
- 게이머의 속성으로 보이는 돈, 현금성 아이템 정보는 gameinfo에 저장할까요? 아니면 memberitem에 저장할까요?
 - 가능하면 memberitem을 추천. 리더보드에 쓰이는 랭킹정보나 게임 플레이어 전역 정보를 제외하면 Item 테이블에 올리고 MemberItem에 저장을 추천
- Gameinfo의 point는 "랭킹"에 이용되니 숫자만 사용
- Name1의 닉네임과 gameinfo의 point가 랭킹으로 활용
- CBComSelMemberGameInfoes로 조회
- CBComUdtMemberGameInfoes로 수정

###ItemList
아이템 목록 테이블

ItemID|ItemName|Price|Category|...
---|---|---|---|---|
GUID|아이템1|100|소모성아이템|...
GUID|아이템2|200|가상화폐|...

- 아이템은 상점의 판매 물품 + 게이머에게 소속된 가상화폐 등을 저장하는 테이블
- 아이템 목록을 클라이언트에 저장할 경우와 아이템 목록을 서버에 저장할 경우 각각 장단점이 존재
- 서버에 저장시 Abusing 이나 프로모션, 밸런스 조절 등이 용이하고 이후 구매 등에서 효율적으로 처리 가능
- CloudBread가 제공하는 API와 데이터 저장소 활용을 위해 ItemList 테이블에 저장을 추천
- CloudBread에서 Item = 플레이어의 소유물이기도 하고, 게이머의 가상화폐(돈) 등을 지정도 가능
- 여러 MemberItem 관련 behavior를 통해 "MemberItem"에 "아이템"이 저장되는 패턴
- **CBSelItemListAll** API로 전체 아이템 조회해 클라이언트 세션에 저장 후 이용
- **CBComSelItemList1** API로 1개 아이템 조회
- 아이템 추가/수정은 관리자 전용 작업이고 유저모드에서는 사용 불가

###MemberItems
게이머가 소유한 게임내 오브젝트들을 저장

MemberItemID|MemberID|ItemID|ItemCount|ItemStatus|...
---|---|---|---|---|---|
GUID|aaa|ItemList테이블의 ItemID1 참조값|10|상태|...
GUID|aaa|ItemList테이블의 ItemID2 참조값|5|상태|...
GUID|aaa|ItemList테이블의 ItemID3 참조값|3|상태|...
GUID|bbb|ItemList테이블의 ItemID1 참조값|2|상태|...
GUID|bbb|ItemList테이블의 ItemID2 참조값|6|상태|...

- Member : MemberItem = 1:다 관계로 게이머의 소유물들을 저장하는 중요 테이블
- "차차차" 같은 게임의 여러대의 자동차 + 자동차별로 등록된 속성(최고 속력, 차레벨 가속도…) 어떻게 저장?
 - Memberitem에 1개의 자동차 + cCol1~10에 저장
 - 컬럼이 부족할 경우 json으로 sCol에 저장 추천
 - 카테고리 컬럼을 활용해 식별자로 사용
- 돈, 현금성 아이템 정보는 gameinfo에 저장할까요? 아니면 memberitem에 저장할까요?
 - 가능하면 memberitem을 쓰세요. 랭크나 플레이어 전역 정보를 제외하면 item에 올리고 memberitem에 저장을 추천
- 속성을 저장할 부분이 부족할 경우 sCol 여분의 컬럼을 활용해 여러 정보를 추가 저장 가능
- **CBSelMemberItems**으로 회원이 소유한 아이템들을 조회
- **CBComSelMemberItem**으로 1개의 memberitem조회
- **CBComUdtMemberItem**으로 1개의 memberitem 수정
- **CBComInsMemberItem**으로 memberitem 추가
- **CBAddUseMemberItem**으로 membergameinfo 수정+ memberitem 추가/수정 처리(트렌젝션 처리)

FAQ. 
- INSERT or UPDATE가 API에 존재하는 이유
현재 버전의 CloudBread에서는 UPSERT처리시 사용자의 inventory가 존재할 경우 UPDATE, 존재하지 않을 경우 INSERT로 나눠서 호출하는 구조를 제공합니다. CloudBread는 1:다 관계의 데이터베이스 모델을 사용합니다. UPSERT 로직을 이용해 처리도 가능하지만, 속성 값 암호화 모드를 이용할 경우 UPSERT등의 사용이 불가해 집니다. CloudBread v1 개발시 ASDB(Azure SQL Database)가 v11 버전으로 암호화를 기본 제공하지 않았고, ASDB에서 CLR 이용도 불가해 어플리케이션 차원(CloudBread Core)에서 암호화 후 ASDB에 저장하는 형식만 가능 했으나, 현재 ASDB v12부터는 TDE암호화를 지원해 암호화를 여러 패턴으로 적용 가능합니다.  CloudBread v3에서는 테이블 스키마를 변경해 더 유연하고 안정적인 처리를 제공할 계획 중입니다.


###Stage
게이머가 진행 중인 게임내 플레이 단위

MemberGameInfoStageID|MemberID|StageName|StageStatus|Category|Mission|...
---|---|---|---|---|---|---|
GUID|aaa|Stage1|클리어|그룹1|스테이지미션1|...
GUID|aaa|Stage2|클리어|그룹2|스테이지미션2|...
GUID|aaa|Stage3|진행중|그룹1|스테이지미션3|...
GUID|bbb|Stage1|클리어|그룹1|스테이지미션1|...
GUID|bbb|Stage2|진행중|그룹2|스테이지미션2|...

- 스테이지는 게임의 "플레이" 단위를 지칭
- 마찬가지로, Member와 1:다의 관계를 가지고 있고, 스테이지별 보상, 최고점수, 기록 등을 보관에 용이
- 부족한 컬럼들은 Json 데이터로 활용
- **CBSelMemberGameInfoStages**으로 member의 stage들을 조회
- **CBComSelMemberGameInfoStages**으로 1개 stage 정보 조회
- **CBComUdtMemberGameInfoStages**으로 1개 stage 정보 수정
- **CBComInsMemberGameInfoStages**으로 1개 stage 정보 추가
- **CBUdtMemberGameInfoStage**으로 gameinfo와 stage를 수정(트렌젝션)

###Purchase
게임내 구매(IAP)와 관련된 정보를 저장하는 테이블

MemberItemPurchaseID|MemberID|ItemID|Quantity|Price|PGInfo|...
---|---|---|---|---|---|---|
GUID|aaa|Item테이블 참조값|10|1000|IAP결재제공사|...
GUID|aaa|Item테이블 참조값|1|5000|IAP결재제공사|...
GUID|aaa|Item테이블 참조값|5|10000|IAP결재제공사|...
GUID|bbb|Item테이블 참조값|20|20000|IAP결재제공사|...
GUID|bbb|Item테이블 참조값|30|1000|IAP결재제공사|...

- IAP 으로 발생하는 구매 처리를 저장하는 테이블
- Purchase는 구매 = 현금성 구매를 의미하고 결재가 포함된 정보를 저장합니다.
- 일반 게임내 일반 Item이 Member의 MemberItem에 소유되는 경우와 다르게 IAP가 있는 경우만 이곳에 저장합니다.
- 구매 = item의 구매를 의미하며 item은 memberitem에 저장합니다.(가상화폐도 포함하며 memberitem에 돈이나 현금성 아이템도 보관)
- 구매는 모두 트렌젝션 처리가 이루어집니다.
- **CBAddMemberItemPurchase**으로 memberitem에 item을 추가하고, gameinfo를 업데이트하고, purchase를 추가(트렌젝션 처리)
- **CBComSelMemberItemPurchase**으로 1개의 purchase를 조회
- **CBComUdtMemberItemPurchase**으로 1개의 purchase를 수정
- **CBComInsMemberItemPurchase**로 1개의 purchase를 추가
- **CBUdtReturnItem**으로 1개의 purchase를 철회 처리(자동화/관리자페이지 처리)

###Event
게이머가 참여 가능한 이벤트들을 저장하는 테이블

EventID|Category|ItemID|ItemCount|Title|...
---|---|---|---|---|---|
GUID|출석보상1|Item테이블 참조값|10|출석 보상 이벤트1|...
GUID|출석보상2|Item테이블 참조값|1|출석 보상 이벤트2|...
GUID|기간한정이벤트1|Item테이블 참조값|5|기간 한정 이벤트1|...
GUID|특정디바이스사용자대상이벤트|Item테이블 참조값|30|갠역시 핸드폰 사용자 대상 이벤트|...

- 이벤트는 관리자 페이지에서 추가되며 기본 duration으로 기본 리스트 처리
- 이벤트는 로그인 후 또는 클라이언트 개발자가 아무때나 아래 API를 호출해 표시 가능
- 게이머가 참여할 수 있는 이벤트만 표시되고, 관리자 페이지에서 만들때 duration을 이용해 조절 가능
- Device, OS 등의 값을 넣어, 클라이언트 게임 내에서 표시 여부 결정 가능
- **CBSelGameEvents**로 회원이 참여 가능한 이벤트 조회
- 이벤트 추가 수정은 관리자 페이지에서 처리

###EventMember
이벤트에 참여한 Member를 기록하는 테이블

GameEventMemberID|EventID|MemberID|...
---|---|---|---|
GUID|Event테이블참조값|aaa|...
GUID|Event테이블참조값|aaa|...
GUID|Event테이블참조값|aaa|...
GUID|Event테이블참조값|bbb|...

- 한번 참여한 이벤트에 또 참여할 수 없도록 이벤트에 참여한 회원을 기록하는 테이블
- **CBUdtGameEventMemberToItem**으로 MemberItem에 이벤트의 품목을 추가하고, EventMember에 이벤트 참여를 기록(트렌젝션)

###Coupon
쿠폰 목록을 저장하는 테이블

CouponID|Category|ItemID|ItemCount|Status|...
---|---|---|---|---|---|
GUID|예약설치보상쿠폰1|Item테이블 참조값|10|현재상태|...
GUID|커뮤니티공개제공쿠폰|Item테이블 참조값|1|현재상태|...
GUID|프린트쿠폰|Item테이블 참조값|5|현재상태|...
GUID|이벤트대행업체전달쿠폰|Item테이블 참조값|30|현재상태|...

- 쿠폰 정보를 저장하고, 대량 쿠폰 저장도 가능
- 관리자 페이지에서 쿠폰을 생성, 대량쿠폰도 생성 가능(3월 26일 현재 쿼리 사용)
- 카테고리 정보를 이용해 ＂예약 신청자 1천명 쿠폰＂, ＂게임 카페 쿠폰 100개＂ 등으로 조회해 쿠폰 대리 전달 업체나 마케팅 업체에 excel 파일로 전달 가능
- 쿠폰번호는 GUID로 생성됨
- **CBCOMSelCoupon**으로 쿠폰 존재 여부 체크

###CouponMember
쿠폰을 사용한 Member를 기록하는 테이블

CouponMemberID|CouponID|MemberID|...
---|---|---|---|
GUID|Coupon테이블참조값|aaa|...
GUID|Coupon테이블참조값|aaa|...
GUID|Coupon테이블참조값|aaa|...
GUID|Coupon테이블참조값|bbb|...

- 쿠폰을 사용한 회원을 기록하는 목적의 테이블
- **CBUdtCouponMember**로 memberitem에 추가, componmember에 추가해 쿠폰 사용 불가 처리(트렌젝션)
- **CBUdtCouponMember**을 활용해 gameinfo에 게이머의 gameinfo 속성을 업데이트도 가능(Postman의 CBUdtCouponMembe-GAMEINFO 참조)

###Gift
선물을 주는사람과 받을 사람, 건네줄 Item이 기록됨

GiftID|ItemID|ItemCount|FromMemberID|ToMemberID|...
---|---|---|---|---|---|
GUID|Item테이블 참조값|10|aaa|bbb|...
GUID|Item테이블 참조값|5|aaa|ccc|...
GUID|Item테이블 참조값|1|bbb|ddd|...
GUID|Item테이블 참조값|2|ccc|aaa|...

- **CBSelGiftItemToMe**으로 게이머에게 온 선물들을 조회
- **CBUdtMoveGift**로 나에게 온 선물 1개를 memberitem으로 이동(트렌젝션)
- **CBUdtSendGift**로 선물함에 선물을 보냄, 내 memberitem을 삭제(트랜젝션)
- **CBComSelGiftDepository**으로 1개의 gitf를 조회
- **CBComUdtGiftDepository**으로 1개의 gift를 수정

###Rank(Leader Board)
랭킹(Rank - Leader board) 처리

NickName|Point|Rank|...
---|---|---|---|
닉네임a|100|3|...
닉네임b|500|2|...
닉네임c|900|1|...

- Rank는 DB가 아닌 메모리 기반 NoSQL DB인 Redis에 저장됨(기본설정)
- CloudBread가 최초 실행되면서 DB의 nickname과 point를 읽어서 Redis에 저장해 전체 대상 SQL DB와 동기화
- 동기화된 후 Rank 수정이 필요할 시 API로 rank 추가/수정
- **CBRank-SetMemberPoint**로 rank 추가/수정
- **GetTopXRanker**로 top x ranker 리스트 조회
- **GetRangeRankerInfo**로 순위 범위의 member를 조회
- **GetMemberRankByID**로 사용자의 랭크 순위를 조회

_ _ _

###인증(Authentication)
- Facebook, google id, Microsoft id, twitter id 등의 인증이 기본 가능하며, Kakao 인증 등을 확장 가능합니다.
- 인증을 하면 API 요청시 포함되는 MemberID는 자동 **sid**로 치환됨
- sid는 인증제공자(facebook 등)이 제공하는 회원의 고유값
- DEMO 용도로 https://cb2-auth-demo.azurewebsites.net/ 서버에서 테스트 가능
- sid는 서버에서만 저장, 조회에 처리되고 클라이언트로 sid가 내려오지 않음(x-zumo-auth 토큰만 주고받음)
- CloudBread의 모든 API는 sid가 존재하면(서버에 인증 구성이 완료되면) 자동으로 클라이언트가 보내는 MemberID를 무시하고 sid로 치환시킴
- 개발 단계에서는 memberid를 보내고 배포 단계에서 sid를 이용도 가능
- 인증(Authentication)은 CloudBread의 암호화(Encryption)와 별개로 처리됨
- 안전한 게임 통신을 위해 반드시 인증과 암호화 구성을 권장함
- CloudBread 서버(Azure Mobile App - 모바일 앱)에 인증 서버 구성 방안
 - Facebook : https://goo.gl/d0ZeQT
 - Google ID : https://goo.gl/4oyM4S
 - Microsoft Account : https://goo.gl/Wvn2fe
 - Twitter : https://goo.gl/ZdR4qa
 - Active Directory(자체인증) : https://goo.gl/WD76Ch
위 링크의 인증 제공자를 통해 인증을 CloudBread 서버(Azure Mobile App - 모바일 앱)에 인증을 구성
- Unity에서 인증을 이용하는 방법은 Unity 개발자 가이드 데모 참조 - **[Unity 코딩 Demo youtube](https://goo.gl/4GGXhK)**
- Postman을 이용해 인증 테스트가 필요한 경우에는 HTTP Header의 "x-zumo-auth"를 인증이 구성된 사이트에서 발급 받아야 합니다.
 - 이를 위해 Windows 개발 환경일 경우 **[CloudBread-Dev-Authkey-Gen-win8.1 프로젝트](https://github.com/CloudBreadProject/CloudBread-Dev-Authkey-Gen-win8.1)**를 이용 가능하며, 
 - 맥북 개발 환경일 경우 **[CloudBread-Dev-Authkey-Gen-Android](https://github.com/CloudBreadProject/CloudBread-Dev-Authkey-Gen-Android)** 프로젝트를 이용해 Authkey를 발급받아 HTTP Header의 "x-zumo-auth"에 입력해 요청을 테스트 가능합니다.

_ _ _

###암호화(Encryption)
- Crypt 처리로 web.config의 설정을 이용해 AES256 암호화 처리 가능
```
    <!-- Encryption configuration. 암호화 설정-->
    <add key="CloudBreadCryptSetting" value="AES256"></add>
    <add key="CloudBreadCryptKey" value="1234567890123456"></add>
    <add key="CloudBreadCryptIV" value="1234567890123456"></add>
```
- 클라이언트에서 암호화 구성을 수행해 CloudBread API를 호출
- 암호화되어 전달된 텍스트를 CloudBread가 복호화해 서버에 저장
- 암호화 설정시 자동 클라이언트에 암호화된 문자열 response
- **[CloudBread-Encrypt-Text-Tool](https://github.com/CloudBreadProject/CloudBread-Encrypt-Text-Tool)**로 암호화 복호화를 개발시 문자열 테스트 가능
- Postman에 기본 설정된 예제(Encrypt로 시작)를 활용 가능
- DEMO 용도로, "https://cb2-crypt-demo.azurewebsites.net" 서버 이용 가능

_ _ _

###Socket 서버
- 게이머간 실시간 통신에 이용
- Socket.io로 개발
- Android, iOS 등 다양한 SDK를 지원(유니티 포함)
- 그룹 제공
- 클라이언트는 인증을 위해 CBSocketAuth API를 CloudBread 에 요청
- 토큰은 Redis 캐시에 저장됨
- 클라이언트는 토큰 정보를 Socket서버로 보냄 
- Socket 서버가 CloudBread에게 token을 Validate 하고 실시간 통신 시작
- **[CloudBread-Socket 프로젝트](https://github.com/CloudBreadProject/CloudBread-Socket)**와 **[CloudBread-Socket-React](https://github.com/CloudBreadProject/CloudBread-Socket-React)** 프로젝트 참조


문서의 끝입니다.

참고링크 : **[CloudBread 설치 가이드](https://github.com/CloudBreadProject/CloudBread/wiki/Install-guide-kor)** 문서
