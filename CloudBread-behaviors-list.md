##Behavior list
BehaviorID|Behavior Name|Actor behavior - Korean|Actor behavior - English|Note
---|---|---|---|---|
B01|SelLoginIDDupeCheck|로그인Id 중복 체크||
B02|InsRegMember|회원가입||
B03|InsAnonymousRegMember|익명 회원 가입||
B04|SelSendEmailToMember|메일 주소로 메일 전송 - 회원 가입 확인(메일 주소 체크) 등||
B05|UdtConfirmedEmailAddress|Email 주소를 통한 접속 여부 체크 (내 메일 주소로 온 링크 눌러야 회원가입 완료) 웹페이지 인터렉션 필요) - Mobile Service의 인증제어가 포함되지 않은 standard Web Api. 인풋이 id/pwd가 아니라 다른 정보(id/pwd 묶어서 한 파라미터로 보내면 서버에서 decypt해 받아 id/pwd로 SP에서 조회해 처리||
B06|SelLoginInfo|로그인  후 사용자 정보 조회||
B07|ComUdtMember|로그인 후 Members 에 기록 update(최근로그인일시 등 members 테이블 정보)||
B08|ComUdtMember|로그아웃 or 종료 + 최근 로그아웃 일시 저장||
B09|ComUdtMember|회원 정보 수정||
B10|ComUdtMember|로그인 암호 분실로 비밀번호 초기화||
B11|SelNotices|로그인 후 공지사항 조회||
B12|SelGameEvents|이벤트 조회||
B13|UdtGameEventMemberToItem|이벤트의 아이템 받고 받음을 기록||
B14|SelCoupons|쿠폰조회||
B15|UdtCouponMember|쿠폰등록||
B16|ComUdtMember|계정 사용 정지||
B17|ComUdtMember|사용 가능일시 설정(영구 정지 =  100년 추가)||
B18|ComUdtMember|계정 탈퇴/삭제(Delete flag 수정)||
B19|SelItemListAll|아이템리스트 조회 후 클라이언트에 저장(필요시만)||
B20|SelMemberItems|로그인id의 소유 아이템 리스트 조회||
B21|SelGiftItemToMe|받은 선물 여부 조회 ||
B22|UdtMoveGift|받은 선물 가져오기||
B23|SelMemberItems|아이템 리스트 조회||
B24|AddUseMemberItem|아이템 추가/사용(purchase 아님)||
B25|AddMemberItemPurchase|PG사 구매 등으로 아이템 추가 or 업데이트(현금성 크리스탈 등 +)||
B26|SelItem1|개별 item 정보 조회||
B27|AddMemberItemPurchase|아이템 구매||
B28|ComUdtMemberItemPurchase|구매 철회 ||
B29|AddUseMemberItem|아이템 삭제 or 업데이트(현금성 크리스탈 등 -)||
B30|UdtReturnItem|자동 아이템 철회||
B31|admin page behavior|관리자 확인 개입 철회 요청 리스트 조회- 관리자페이지에서||
B32|admin page behavior|관리자 확인 개입 철회 요청 1개 항목 조회- 관리자페이지에서||
B33|admin page behavior|관리자 확인 개입 철회 요청 항목 수정- 관리자페이지에서||
B34|admin page behavior|구매 기록 삭제(프라이버시 목적 - Delete flag 수정 - 관리자페이지에서)||
B35|AddUseMemberItem| 보유 아이템 매각 게임상태+||
B36|UdtSendGift| 보유 아이템 선물||
B37|SelMemberGameInfo|레벨,경험치,포인트 등 정보 조회||
B38|webjob or redis-pending|전체 게이머 중 내 랭킹 조회  - 랭킹 정보는 암호화 된 상태. redis 캐시...||
B39|webjob or redis-pending|탑 10 랭커 조회  redis 캐시...||
B40|N/A|Socket 실시간 게임을 위한 게임 시작 정보 저장 ||
B41|AddUseMemberItem|아이템 수집&사용 +게이머 상태 변경 ||
B42|AddUseMemberItem|단독 보유 아이템 증감 + 게이머 상태 변경||
B43|ModifyMultipleItems-pending|대량 아이템 수집/사용||
B44|UdtMemberGameInfoStage|게임 중 게이머 상태(레벨,경험치,포인트 등) 변경 + 스테이지 클리어 정보 저장||
B45|Dupe with B44|게임 종료 후 보상 (레벨,경험치,포인트  변경) + 스테이지 클리어 정보 저장||
B46|SelMemberGameInfoStages|게임에서 member의 게임 스테이지들 정보 리스트||
B51|ComSelMember|Member조회||Common table procedure
B52|ComUdtMember|Member수정||Common table procedure
B53|ComSelMemberItem|MemberItem 조회||Common table procedure
B54|ComUdtMemberItem|MemberItem 수정||Common table procedure
B55|ComSelItemList1|ItemList1 조회 - 1건||Common table procedure
B56|ComUdtItemList1|ItemList1 수정 - 1건||Common table procedure
B57|ComSelMemberGameInfoes|MemberGameInfoes 조회||Common table procedure
B58|ComUdtMemberGameInfoes|MemberGameInfoes 수정||Common table procedure
B59|ComSelMemberItemPurchase|MemberItemPurchase 조회||Common table procedure
B60|ComUdtMemberItemPurchase|MemberItemPurchase 조회||Common table procedure
B61|ComSelGiftDepository|GiftDepository 조회||Common table procedure
B62|ComUdtGiftDepository|GiftDepository 수정||Common table procedure
B63|COMSelMemberGameInfoStages|MemberGameInfoStages 조회||Common table procedure
B64|ComUdtMemberGameInfoStages|MemberGameInfoStages 수정||Common table procedure
B65|ComSelNotices|Notices 조회||Common table procedure
B66|NA - Client task|Notices는 클라이언트에 읽은 여부 기록||
B67|ComSelGameEvents|GameEvents 조회||Common table procedure
B68|NA - Admin task|GameEvents 수정 관리자 전용||
B69|ComSelGameEventMember|GameEventMember 조회||Common table procedure
B70|NA - Admin task|GameEventMember 수정 관리자 전용||
B71|ComSelCoupon|Coupon 조회||Common table procedure
B72|NA - Admin task|Coupon 수정 관리자 전용||
B73|ComSelCouponMember|CouponMember 조회||Common table procedure
B74|NA - Admin task|CouponMember 수정 관리자 전용||
B75|NA - Admin task|MemberAccountBlockLog 관리자 전용||
B76|NA - Admin task|MemberAccountBlockLog 관리자 전용||
B77|Pending|Group 푸쉬 알림 전송 - 개발 필요||
B78|NA - Admin task|관리자 로그인||
B79|NA - Admin task|최종 로그인 시각 추가||
B80|NA - Admin task|관리자 로그아웃||
B81|NA - Admin task|최종 로그아웃 시각 추가||
B82|NA - Admin task|오퍼레이션(오퍼레이터/조회자) 그룹 관리||
B83|NA - Admin task|오퍼레이션 사용자 추가||
B84|NA - Admin task|오퍼레이션 사용자 삭제(delete flag 수정)||
B85|NA - Admin task|오퍼레인 사용자 정보 수정||
B86|NA - Admin task|관리자 초기 화면||
B87|NA - Admin task|대쉬보드로 서비스 상태 조회||
B88|NA - Admin task|XX시간 동안 매출 금액 / xx기간 매출 금액 차트||
B89||Xx시간 가입 사용자 / 전체 사용자 차트||Pending
B90||서비스들의 상태 / 현황 그래프||Azure Portal
B91|NA - Admin task|멤버작업||
B92|NA - Admin task|계정 사용 정지  - 오퍼레이션 권한 필요||
B93|NA - Admin task|사용 가능일시 설정  - 오퍼레이션 권한 필요||
B94|NA - Admin task|계정 삭제(Delete flag 수정)  - 오퍼레이션 권한 필요||
B95|NA - Admin task|계정 정보 추가/수정(CS요청시) - 오퍼레이션 권한 필요||
B96|NA - Admin task|아이템리스트||
B97|NA - Admin task|아이템 리스트 조회 / 추가/ 수정 / 삭제(delted flag 처리)||
B98|NA - Admin task|아이템 사용 중지(HideYN flag 수정) - 아이템 기 구매자는 소유한 상태이고 사용 가능||
B99|NA - Admin task|멤버아이템||
B100|NA - Admin task|멤버아이템 리스트 조회 / 추가/ 수정 / 삭제(delted flag 처리)||
B101|NA - Admin task|남은 아이템 숫자 체크 후 수량 변경인지 추가 인지작업||
B102|NA - Admin task|사용자 / 그룹 대상 아이템 선물 ||Pending
B103|NA - Admin task|멤버게임정보||
B104|NA - Admin task|멤버게임정보 리스트 조회 / 추가/ 수정 / 삭제(delted flag 처리)||
B105|NA - Admin task|푸쉬알림||Pending
B106|NA - Admin task|게임 서버 설정||

