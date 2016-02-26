##Behavior list
BehaviorID|Behavior Name|Actor behavior - English|Note|Actor behavior - Korean
---|---|---|---|---|
B01|SelLoginIDDupeCheck|Login id dupe check||로그인Id 중복 체크
B02|InsRegMember|Member registration||회원가입
B03|InsAnonymousRegMember|Anon. member registration|Deplicated v2 - use autehtication provider|익명 회원 가입
B04|SelSendEmailToMember|Send email to member to check registration||메일 주소로 메일 전송 - 회원 가입 확인(메일 주소 체크) 등
B05|UdtConfirmedEmailAddress|Check sent email confirmation||Email 주소를 통한 접속 여부 체크
B06|SelLoginInfo|Get login member info.||로그인  후 사용자 정보 조회
B07|ComUdtMember|After login, modify login info.(last login datetime or etc…)||로그인 후 Members 에 기록 update(최근로그인일시 등 members 테이블 정보)
B08|ComUdtMember|Logout and modify last logout datetime device info.||로그아웃, 종료 + 최근 로그아웃 일시 저장
B09|ComUdtMember|Change member info.||회원 정보 수정
B10|ComUdtMember|Reset member password||로그인 암호 분실로 비밀번호 초기화
B11|SelNotices|Get notice info.||로그인 후 공지사항 조회
B12|SelGameEvents|Get events list||이벤트 조회
B13|UdtGameEventMemberToItem|Modify event - save event item to member's item||이벤트의 아이템 받고 받음을 기록
B14|SelCoupons|Get member's coupon list||쿠폰조회
B15|UdtCouponMember|Modify coupon - member item||쿠폰등록
B16|ComUdtMember|Block member login||계정 사용 정지
B17|ComUdtMember|Set member block duration(forever = add 100 years)||사용 가능일시 설정(영구 정지 =  100년 추가)
B18|ComUdtMember|Remove member(change DeleteYN flag)||계정 탈퇴/삭제(Delete flag 수정)
B19|SelItemListAll|List items to show up for client||아이템리스트 조회 후 클라이언트에 저장(필요시만)
B20|SelMemberItems|Get member's item list||로그인id의 소유 아이템 리스트 조회
B21|SelGiftItemToMe|Get member's gift item list||회원의 받은 선물 여부 조회 
B22|UdtMoveGift|Get gift item to member's item ||회원의 받은 선물 가져오기
B23|SelMemberItems|Get member's item list|duplicate B20|아이템 리스트 조회
B24|AddUseMemberItem|add or update member's item inventory||아이템 추가/사용(purchase 아님)
B25|AddMemberItemPurchase|In App Purchase - buy money item from PG||인앱 구매 사용. PG사 구매 등으로 아이템 추가 or 업데이트, 현금성 크리스탈 등
B26|SelItem1|Get 1 item info||개별 item 정보 조회
B27|AddMemberItemPurchase|Important cache item purchase - for DB logging||현금성 아이템 구매에 사용 - DB에 기록 용도
B28|ComUdtMemberItemPurchase|Return In App Purchase item ||인앱 구매 철회 
B29|AddUseMemberItem|Item deletion(set DeleteYN flag) or update item||아이템 삭제(DeleteYN flag 변경) or 업데이트
B30|UdtReturnItem|Remove item - No IAP item||자동 아이템 철회 - 인앱이나 PG 제외한 일반처리
B31|admin page behavior|Get Return IAP list|Admin task|인앱 구매 철회 요청 리스트 조회
B32|admin page behavior|Get a Return IAP request|Admin task|구입 철회 요청 1개 항목 조회
B33|admin page behavior|Update a Return IAP request|Admin task|구 철회 요청 항목 수정
B34|admin page behavior|Delete purchase log(set DeleteYN flag)|Admin task|구매 기록 삭제 (Delete flag 수정)
B35|AddUseMemberItem|Sell item and change gameinfo||보유 아이템 매각 게임상태+
B36|UdtSendGift|Give item as gift||보유 아이템 선물
B37|SelMemberGameInfo|Get member game info.||레벨,경험치,포인트 등 정보 조회
B38|webjob or redis-pending|Get my rank from leader board |DB method or Redis method|전체 게이머 중 내 랭킹 조회
B39|webjob or redis-pending|Get top 000 ranker|DB method or Redis method|탑 000 랭커 조회  redis 캐시...
B40|N/A|Set game status for real-time communication socket|No implementation|Socket 실시간 게임을 위한 게임 시작 정보 저장 
B41|AddUseMemberItem|Collect item and change member status||아이템 수집&사용 +게이머 상태 변경 
B42|AddUseMemberItem|Use item + change member game status||단독 보유 아이템 증감 + 게이머 상태 변경
B43|ModifyMultipleItems-pending|Multiple item use + change member status|Pending - multiple table data update|대량 아이템 수집/사용
B44|UdtMemberGameInfoStage|Change member status(level, point, exp point...) + stage related info.(stage clear or …)||게임 중 게이머 상태(레벨,경험치,포인트 등) 변경과 스테이지 관련 정보 저장(스테이지 클리어 등)
B45|UdtMemberGameInfoStage|After stage game, change member status + stage related info info. ||게임 스테이지 종료 후 보상 (레벨,경험치,포인트  변경) + 스테이지 클리어 정보 저장
B46|SelMemberGameInfoStages|Get game stage info. of a member||게임에서 member의 게임 스테이지들 정보 리스트
B51|ComSelMember|Get Member|Common table procedure|Member조회
B52|ComUdtMember|Modify Member|Common table procedure|Member수정
B53|ComSelMemberItem|Get MemberItem|Common table procedure|MemberItem 조회
B54|ComUdtMemberItem|Modify MemberItem|Common table procedure|MemberItem 수정
B55|ComSelItemList1|Get 1 ItemList|Common table procedure|ItemList1 조회 - 1건
B56|ComUdtItemList1|Modify 1 ItemList|Common table procedure|ItemList1 수정 - 1건
B57|ComSelMemberGameInfoes|Get MemberGameInfoes|Common table procedure|MemberGameInfoes 조회
B58|ComUdtMemberGameInfoes|Modify MemberGameInfoes|Common table procedure|MemberGameInfoes 수정
B59|ComSelMemberItemPurchase|Get MemberItemPurchase|Common table procedure|MemberItemPurchase 조회
B60|ComUdtMemberItemPurchase|Get MemberItemPurchase|Common table procedure|MemberItemPurchase 조회
B61|ComSelGiftDepository|Get GiftDepository|Common table procedure|GiftDepository 조회
B62|ComUdtGiftDepository|Modify GiftDepository|Common table procedure|GiftDepository 수정
B63|COMSelMemberGameInfoStages|Get MemberGameInfoStages|Common table procedure|MemberGameInfoStages 조회
B64|ComUdtMemberGameInfoStages|Modify MemberGameInfoStages|Common table procedure|MemberGameInfoStages 수정
B65|ComSelNotices|Get Notices|Common table procedure|Notices 조회
B66|NA - Client task|Save Notice read or not|NA - Client task|Notices는 클라이언트에 읽은 여부 기록
B67|ComSelGameEvents|Get GameEvents data|Common table procedure|GameEvents 조회
B68|NA - Admin task|Modify game event|NA - Admin task|GameEvents 수정
B69|ComSelGameEventMember|Get game event member data|Common table procedure|GameEventMember 조회
B70|NA - Admin task|Modify game event member data|NA - Admin task|GameEventMember 수정
B71|ComSelCoupon|Get coupon|Common table procedure|Coupon 조회
B72|NA - Admin task|Modify coupon|NA - Admin task|Coupon 수정
B73|ComSelCouponMember|Get coupon member|Common table procedure|CouponMember 조회
B74|NA - Admin task|Modify coupon member|NA - Admin task|CouponMember 수정
B75|NA - Admin task|Get MemberAccountBlockLog|NA - Admin task|MemberAccountBlockLog 조회
B76|NA - Admin task|Modify MemberAccountBlockLog|NA - Admin task|MemberAccountBlockLog 수정
B77|Pending|Send group push|Pending|Group 푸쉬 알림 전송 - 개발 중
B78|NA - Admin task|Admin login||관리자 로그인
B79|NA - Admin task|Set last admin member login time||최종 로그인 시각 추가
B80|NA - Admin task|admin logout||관리자 로그아웃
B81|NA - Admin task|Set last admin member logout time||최종 로그아웃 시각 추가
B82|NA - Admin task|Admin group management(Admin/Operator/Reader)||관리자 그룹 관리(Admin/Operator/Reader)
B83|NA - Admin task|Add admin member||관리자 추가
B84|NA - Admin task|Delete admin member(change delete flag)||관리자 삭제(delete flag 수정)
B85|NA - Admin task|Update admin member info||관리자 정보 수정
B86|NA - Admin task|Admin home page|Pending|관리자 초기 화면
B87|NA - Admin task|Get service status(error, warning) related info|Pending|서비스 상태(에러, 경고) 조회
B88|NA - Admin task|Get daily revenue / hourly revenue chart|Pending|일간 매출 금액 / 시간당 매출 금액 차트
B89||Get daily active user / hourly active user chart|Pending|DAU / HAU 차트
B90||Cloud Service status graph|Azure Portal|클라우드 서비스들의 상태 / 현황 그래프
B91|NA - Admin task|Member CRUD||계정 테이블 CRUD
B92|NA - Admin task|Block member login||계정 영구정지
B93|NA - Admin task|Block member login - limited time||계정 일시 정지 - 사용 가능일시 설정
B94|NA - Admin task|Delete member(change DeleteYN flag)||계정 삭제 (Delete flag 수정) 
B95|NA - Admin task|Add or update member data||계정 정보 추가/수정 (CS요청 처리)
B96|NA - Admin task|Item CRUD||아이템목록 테이블 CRUD
B98|NA - Admin task|Disable an item - change HideYN flag. Member who already bought this item could use it||아이템목록 아이템 사용 중지(itemlist 테이블 HideYN flag 수정) - 아이템 기 구매자는 소유한 상태이고 사용 가능
B99|NA - Admin task|Member item data CRUD||멤버아이템 테이블 CRUD
B101|NA - Admin task|Update member item data count number||멤버의 아이템 수량 수작업 변경
B102|NA - Admin task|Gift to members or group |Pending|특정 사용자 및 그룹 대상 아이템 일괄 선물 
B103|NA - Admin task|Member game info CRUD||멤버게임정보
B105|NA - Admin task|Send Push to members or group |Pending|푸쉬알림
B106|NA - Admin task|Game Server info table CRUD||게임 서버 정보 테이블 CRUD
