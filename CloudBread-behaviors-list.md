##API documentation

<sub>BehaviorID</sub>|<sub>Behavior Name</sub>|<sub>Actor behavior - English</sub>|<sub>Note</sub>|<sub>Actor behavior - Korean</sub>
---|---|---|---|---|
<sub>B01</sub>|<sub>SelLoginIDDupeCheck</sub>|<sub>Login id dupe check</sub>|<sub></sub>|<sub>로그인Id 중복 체크</sub>
<sub>B02</sub>|<sub>InsRegMember</sub>|<sub>Member registration</sub>|<sub></sub>|<sub>회원가입</sub>
<sub>B03</sub>|<sub>InsAnonymousRegMember</sub>|<sub>Anon. member registration</sub>|<sub>Deplicated v2 - use autehtication provider</sub>|<sub>익명 회원 가입</sub>
<sub>B04</sub>|<sub>SelSendEmailToMember</sub>|<sub>Send email to member to check registration</sub>|<sub></sub>|<sub>메일 주소로 메일 전송 - 회원 가입 확인(메일 주소 체크) 등</sub>
<sub>B05</sub>|<sub>UdtConfirmedEmailAddress</sub>|<sub>Check sent email confirmation</sub>|<sub></sub>|<sub>Email 주소를 통한 접속 여부 체크</sub>
<sub>B06</sub>|<sub>SelLoginInfo</sub>|<sub>Get login member info.</sub>|<sub></sub>|<sub>로그인  후 사용자 정보 조회</sub>
<sub>B07</sub>|<sub>ComUdtMember</sub>|<sub>After login, modify login info.(last login datetime or etc…)</sub>|<sub></sub>|<sub>로그인 후 Members 에 기록 update(최근로그인일시 등 members 테이블 정보)</sub>
<sub>B08</sub>|<sub>ComUdtMember</sub>|<sub>Logout and modify last logout datetime device info.</sub>|<sub></sub>|<sub>로그아웃, 종료 + 최근 로그아웃 일시 저장</sub>
<sub>B09</sub>|<sub>ComUdtMember</sub>|<sub>Change member info.</sub>|<sub></sub>|<sub>회원 정보 수정</sub>
<sub>B10</sub>|<sub>ComUdtMember</sub>|<sub>Reset member password</sub>|<sub></sub>|<sub>로그인 암호 분실로 비밀번호 초기화</sub>
<sub>B11</sub>|<sub>SelNotices</sub>|<sub>Get notice info.</sub>|<sub></sub>|<sub>로그인 후 공지사항 조회</sub>
<sub>B12</sub>|<sub>SelGameEvents</sub>|<sub>Get events list</sub>|<sub></sub>|<sub>이벤트 조회</sub>
<sub>B13</sub>|<sub>UdtGameEventMemberToItem</sub>|<sub>Modify event - save event item to member's item</sub>|<sub></sub>|<sub>이벤트의 아이템 받고 받음을 기록</sub>
<sub>B14</sub>|<sub>SelCoupons-*deplicated*</sub>|<sub>Get member's coupon list</sub>|<sub></sub>|<sub>쿠폰조회</sub>
<sub>B15</sub>|<sub>UdtCouponMember</sub>|<sub>Modify coupon - member item</sub>|<sub></sub>|<sub>쿠폰등록</sub>
<sub>B16</sub>|<sub>ComUdtMember</sub>|<sub>Block member login</sub>|<sub></sub>|<sub>계정 사용 정지</sub>
<sub>B17</sub>|<sub>ComUdtMember</sub>|<sub>Set member block duration(forever = add 100 years)</sub>|<sub></sub>|<sub>사용 가능일시 설정(영구 정지 =  100년 추가)</sub>
<sub>B18</sub>|<sub>ComUdtMember</sub>|<sub>Remove member(change DeleteYN flag)</sub>|<sub></sub>|<sub>계정 탈퇴/삭제(Delete flag 수정)</sub>
<sub>B19</sub>|<sub>SelItemListAll</sub>|<sub>List items to show up for client</sub>|<sub></sub>|<sub>아이템리스트 조회 후 클라이언트에 저장(필요시만)</sub>
<sub>B20</sub>|<sub>SelMemberItems</sub>|<sub>Get member's item list</sub>|<sub></sub>|<sub>로그인id의 소유 아이템 리스트 조회</sub>
<sub>B21</sub>|<sub>SelGiftItemToMe</sub>|<sub>Get member's gift item list</sub>|<sub></sub>|<sub>회원의 받은 선물 여부 조회 </sub>
<sub>B22</sub>|<sub>UdtMoveGift</sub>|<sub>Get gift item to member's item </sub>|<sub></sub>|<sub>회원의 받은 선물 가져오기</sub>
<sub>B23</sub>|<sub>SelMemberItems</sub>|<sub>Get member's item list</sub>|<sub>duplicate B20</sub>|<sub>아이템 리스트 조회</sub>
<sub>B24</sub>|<sub>AddUseMemberItem</sub>|<sub>add or update member's item inventory</sub>|<sub></sub>|<sub>아이템 추가/사용(purchase 아님)</sub>
<sub>B25</sub>|<sub>AddMemberItemPurchase</sub>|<sub>In App Purchase - buy money item from PG</sub>|<sub></sub>|<sub>인앱 구매 사용. PG사 구매 등으로 아이템 추가 or 업데이트, 현금성 크리스탈 등</sub>
<sub>B26</sub>|<sub>SelItem1</sub>|<sub>Get 1 item info</sub>|<sub></sub>|<sub>개별 item 정보 조회</sub>
<sub>B27</sub>|<sub>AddMemberItemPurchase</sub>|<sub>Important cache item purchase - for DB logging</sub>|<sub></sub>|<sub>현금성 아이템 구매에 사용 - DB에 기록 용도</sub>
<sub>B28</sub>|<sub>ComUdtMemberItemPurchase</sub>|<sub>Return In App Purchase item </sub>|<sub></sub>|<sub>인앱 구매 철회 </sub>
<sub>B29</sub>|<sub>AddUseMemberItem</sub>|<sub>Item deletion(set DeleteYN flag) or update item</sub>|<sub></sub>|<sub>아이템 삭제(DeleteYN flag 변경) or 업데이트</sub>
<sub>B30</sub>|<sub>UdtReturnItem</sub>|<sub>Remove item - No IAP item</sub>|<sub></sub>|<sub>자동 아이템 철회 - 인앱이나 PG 제외한 일반처리</sub>
<sub>B31</sub>|<sub>admin page behavior</sub>|<sub>Get Return IAP list</sub>|<sub>Admin task</sub>|<sub>인앱 구매 철회 요청 리스트 조회</sub>
<sub>B32</sub>|<sub>admin page behavior</sub>|<sub>Get a Return IAP request</sub>|<sub>Admin task</sub>|<sub>구입 철회 요청 1개 항목 조회</sub>
<sub>B33</sub>|<sub>admin page behavior</sub>|<sub>Update a Return IAP request</sub>|<sub>Admin task</sub>|<sub>구 철회 요청 항목 수정</sub>
<sub>B34</sub>|<sub>admin page behavior</sub>|<sub>Delete purchase log(set DeleteYN flag)</sub>|<sub>Admin task</sub>|<sub>구매 기록 삭제 (Delete flag 수정)</sub>
<sub>B35</sub>|<sub>AddUseMemberItem</sub>|<sub>Sell item and change gameinfo</sub>|<sub></sub>|<sub>보유 아이템 매각 게임상태+</sub>
<sub>B36</sub>|<sub>UdtSendGift</sub>|<sub>Give item as gift</sub>|<sub></sub>|<sub>보유 아이템 선물</sub>
<sub>B37</sub>|<sub>SelMemberGameInfo</sub>|<sub>Get member game info.</sub>|<sub></sub>|<sub>레벨,경험치,포인트 등 정보 조회</sub>
<sub>B38</sub>|<sub>webjob or redis-pending</sub>|<sub>Get my rank from leader board </sub>|<sub>DB method or Redis method</sub>|<sub>전체 게이머 중 내 랭킹 조회</sub>
<sub>B39</sub>|<sub>webjob or redis-pending</sub>|<sub>Get top 000 ranker</sub>|<sub>DB method or Redis method</sub>|<sub>탑 000 랭커 조회  redis 캐시...</sub>
<sub>B40</sub>|<sub>N/A</sub>|<sub>Set game status for real-time communication socket</sub>|<sub>No implementation</sub>|<sub>Socket 실시간 게임을 위한 게임 시작 정보 저장 </sub>
<sub>B41</sub>|<sub>AddUseMemberItem</sub>|<sub>Collect item and change member status</sub>|<sub></sub>|<sub>아이템 수집&사용 +게이머 상태 변경 </sub>
<sub>B42</sub>|<sub>AddUseMemberItem</sub>|<sub>Use item + change member game status</sub>|<sub></sub>|<sub>단독 보유 아이템 증감 + 게이머 상태 변경</sub>
<sub>B43</sub>|<sub>ModifyMultipleItems-pending</sub>|<sub>Multiple item use + change member status</sub>|<sub>Pending - multiple table data update</sub>|<sub>대량 아이템 수집/사용</sub>
<sub>B44</sub>|<sub>UdtMemberGameInfoStage</sub>|<sub>Change member status(level, point, exp point...) + stage related info.(stage clear or …)</sub>|<sub></sub>|<sub>게임 중 게이머 상태(레벨,경험치,포인트 등) 변경과 스테이지 관련 정보 저장(스테이지 클리어 등)</sub>
<sub>B45</sub>|<sub>UdtMemberGameInfoStage</sub>|<sub>After stage game, change member status + stage related info info. </sub>|<sub></sub>|<sub>게임 스테이지 종료 후 보상 (레벨,경험치,포인트  변경) + 스테이지 클리어 정보 저장</sub>
<sub>B46</sub>|<sub>SelMemberGameInfoStages</sub>|<sub>Get game stage info. of a member</sub>|<sub></sub>|<sub>게임에서 member의 게임 스테이지들 정보 리스트</sub>
<sub>B51</sub>|<sub>ComSelMember</sub>|<sub>Get Member</sub>|<sub>Common table procedure</sub>|<sub>Member조회</sub>
<sub>B52</sub>|<sub>ComUdtMember</sub>|<sub>Modify Member</sub>|<sub>Common table procedure</sub>|<sub>Member수정</sub>
<sub>B53</sub>|<sub>ComSelMemberItem</sub>|<sub>Get MemberItem</sub>|<sub>Common table procedure</sub>|<sub>MemberItem 조회</sub>
<sub>B54</sub>|<sub>ComUdtMemberItem</sub>|<sub>Modify MemberItem</sub>|<sub>Common table procedure</sub>|<sub>MemberItem 수정</sub>
<sub>B55</sub>|<sub>ComSelItemList1</sub>|<sub>Get 1 ItemList</sub>|<sub>Common table procedure</sub>|<sub>ItemList1 조회 - 1건</sub>
<sub>B56</sub>|<sub>ComUdtItemList1</sub>|<sub>Modify 1 ItemList</sub>|<sub>Common table procedure</sub>|<sub>ItemList1 수정 - 1건</sub>
<sub>B57</sub>|<sub>ComSelMemberGameInfoes</sub>|<sub>Get MemberGameInfoes</sub>|<sub>Common table procedure</sub>|<sub>MemberGameInfoes 조회</sub>
<sub>B58</sub>|<sub>ComUdtMemberGameInfoes</sub>|<sub>Modify MemberGameInfoes</sub>|<sub>Common table procedure</sub>|<sub>MemberGameInfoes 수정</sub>
<sub>B59</sub>|<sub>ComSelMemberItemPurchase</sub>|<sub>Get MemberItemPurchase</sub>|<sub>Common table procedure</sub>|<sub>MemberItemPurchase 조회</sub>
<sub>B60</sub>|<sub>ComUdtMemberItemPurchase</sub>|<sub>Get MemberItemPurchase</sub>|<sub>Common table procedure</sub>|<sub>MemberItemPurchase 조회</sub>
<sub>B61</sub>|<sub>ComSelGiftDepository</sub>|<sub>Get GiftDepository</sub>|<sub>Common table procedure</sub>|<sub>GiftDepository 조회</sub>
<sub>B62</sub>|<sub>ComUdtGiftDepository</sub>|<sub>Modify GiftDepository</sub>|<sub>Common table procedure</sub>|<sub>GiftDepository 수정</sub>
<sub>B63</sub>|<sub>COMSelMemberGameInfoStages</sub>|<sub>Get MemberGameInfoStages</sub>|<sub>Common table procedure</sub>|<sub>MemberGameInfoStages 조회</sub>
<sub>B64</sub>|<sub>ComUdtMemberGameInfoStages</sub>|<sub>Modify MemberGameInfoStages</sub>|<sub>Common table procedure</sub>|<sub>MemberGameInfoStages 수정</sub>
<sub>B65</sub>|<sub>ComSelNotices</sub>|<sub>Get Notices</sub>|<sub>Common table procedure</sub>|<sub>Notices 조회</sub>
<sub>B66</sub>|<sub>NA - Client task</sub>|<sub>Save Notice read or not</sub>|<sub>NA - Client task</sub>|<sub>Notices는 클라이언트에 읽은 여부 기록</sub>
<sub>B67</sub>|<sub>ComSelGameEvents</sub>|<sub>Get GameEvents data</sub>|<sub>Common table procedure</sub>|<sub>GameEvents 조회</sub>
<sub>B68</sub>|<sub>NA - Admin task</sub>|<sub>Modify game event</sub>|<sub>NA - Admin task</sub>|<sub>GameEvents 수정</sub>
<sub>B69</sub>|<sub>ComSelGameEventMember</sub>|<sub>Get game event member data</sub>|<sub>Common table procedure</sub>|<sub>GameEventMember 조회</sub>
<sub>B70</sub>|<sub>NA - Admin task</sub>|<sub>Modify game event member data</sub>|<sub>NA - Admin task</sub>|<sub>GameEventMember 수정</sub>
<sub>B71</sub>|<sub>ComSelCoupon</sub>|<sub>Get coupon</sub>|<sub>Common table procedure</sub>|<sub>Coupon 조회</sub>
<sub>B72</sub>|<sub>NA - Admin task</sub>|<sub>Modify coupon</sub>|<sub>NA - Admin task</sub>|<sub>Coupon 수정</sub>
<sub>B73</sub>|<sub>ComSelCouponMember</sub>|<sub>Get coupon member</sub>|<sub>Common table procedure</sub>|<sub>CouponMember 조회</sub>
<sub>B74</sub>|<sub>NA - Admin task</sub>|<sub>Modify coupon member</sub>|<sub>NA - Admin task</sub>|<sub>CouponMember 수정</sub>
<sub>B75</sub>|<sub>NA - Admin task</sub>|<sub>Get MemberAccountBlockLog</sub>|<sub>NA - Admin task</sub>|<sub>MemberAccountBlockLog 조회</sub>
<sub>B76</sub>|<sub>NA - Admin task</sub>|<sub>Modify MemberAccountBlockLog</sub>|<sub>NA - Admin task</sub>|<sub>MemberAccountBlockLog 수정</sub>
<sub>B77</sub>|<sub>Pending</sub>|<sub>Send group push</sub>|<sub>Pending</sub>|<sub>Group 푸쉬 알림 전송 - 개발 중</sub>
<sub>B78</sub>|<sub>NA - Admin task</sub>|<sub>Admin login</sub>|<sub></sub>|<sub>관리자 로그인</sub>
<sub>B79</sub>|<sub>NA - Admin task</sub>|<sub>Set last admin member login time</sub>|<sub></sub>|<sub>최종 로그인 시각 추가</sub>
<sub>B80</sub>|<sub>NA - Admin task</sub>|<sub>admin logout</sub>|<sub></sub>|<sub>관리자 로그아웃</sub>
<sub>B81</sub>|<sub>NA - Admin task</sub>|<sub>Set last admin member logout time</sub>|<sub></sub>|<sub>최종 로그아웃 시각 추가</sub>
<sub>B82</sub>|<sub>NA - Admin task</sub>|<sub>Admin group management(Admin/Operator/Reader)</sub>|<sub></sub>|<sub>관리자 그룹 관리(Admin/Operator/Reader)</sub>
<sub>B83</sub>|<sub>NA - Admin task</sub>|<sub>Add admin member</sub>|<sub></sub>|<sub>관리자 추가</sub>
<sub>B84</sub>|<sub>NA - Admin task</sub>|<sub>Delete admin member(change delete flag)</sub>|<sub></sub>|<sub>관리자 삭제(delete flag 수정)</sub>
<sub>B85</sub>|<sub>NA - Admin task</sub>|<sub>Update admin member info</sub>|<sub></sub>|<sub>관리자 정보 수정</sub>
<sub>B86</sub>|<sub>NA - Admin task</sub>|<sub>Admin home page</sub>|<sub>Pending</sub>|<sub>관리자 초기 화면</sub>
<sub>B87</sub>|<sub>NA - Admin task</sub>|<sub>Get service status(error, warning) related info</sub>|<sub>Pending</sub>|<sub>서비스 상태(에러, 경고) 조회</sub>
<sub>B88</sub>|<sub>NA - Admin task</sub>|<sub>Get daily revenue / hourly revenue chart</sub>|<sub>Pending</sub>|<sub>일간 매출 금액 / 시간당 매출 금액 차트</sub>
<sub>B89</sub>|<sub></sub>|<sub>Get daily active user / hourly active user chart</sub>|<sub>Pending</sub>|<sub>DAU / HAU 차트</sub>
<sub>B90</sub>|<sub></sub>|<sub>Cloud Service status graph</sub>|<sub>Azure Portal</sub>|<sub>클라우드 서비스들의 상태 / 현황 그래프</sub>
<sub>B91</sub>|<sub>NA - Admin task</sub>|<sub>Member CRUD</sub>|<sub></sub>|<sub>계정 테이블 CRUD</sub>
<sub>B92</sub>|<sub>NA - Admin task</sub>|<sub>Block member login</sub>|<sub></sub>|<sub>계정 영구정지</sub>
<sub>B93</sub>|<sub>NA - Admin task</sub>|<sub>Block member login - limited time</sub>|<sub></sub>|<sub>계정 일시 정지 - 사용 가능일시 설정</sub>
<sub>B94</sub>|<sub>NA - Admin task</sub>|<sub>Delete member(change DeleteYN flag)</sub>|<sub></sub>|<sub>계정 삭제 (Delete flag 수정) </sub>
<sub>B95</sub>|<sub>NA - Admin task</sub>|<sub>Add or update member data</sub>|<sub></sub>|<sub>계정 정보 추가/수정 (CS요청 처리)</sub>
<sub>B96</sub>|<sub>NA - Admin task</sub>|<sub>Item CRUD</sub>|<sub></sub>|<sub>아이템목록 테이블 CRUD</sub>
<sub>B98</sub>|<sub>NA - Admin task</sub>|<sub>Disable an item - change HideYN flag. Member who already bought this item could use it</sub>|<sub></sub>|<sub>아이템목록 아이템 사용 중지(itemlist 테이블 HideYN flag 수정) - 아이템 기 구매자는 소유한 상태이고 사용 가능</sub>
<sub>B99</sub>|<sub>NA - Admin task</sub>|<sub>Member item data CRUD</sub>|<sub></sub>|<sub>멤버아이템 테이블 CRUD</sub>
<sub>B101</sub>|<sub>NA - Admin task</sub>|<sub>Update member item data count number</sub>|<sub></sub>|<sub>멤버의 아이템 수량 수작업 변경</sub>
<sub>B102</sub>|<sub>NA - Admin task</sub>|<sub>Gift to members or group </sub>|<sub>Pending</sub>|<sub>특정 사용자 및 그룹 대상 아이템 일괄 선물 </sub>
<sub>B103</sub>|<sub>NA - Admin task</sub>|<sub>Member game info CRUD</sub>|<sub></sub>|<sub>멤버게임정보</sub>
<sub>B105</sub>|<sub>NA - Admin task</sub>|<sub>Send Push to members or group </sub>|<sub>Pending</sub>|<sub>푸쉬알림</sub>
<sub>B106</sub>|<sub>NA - Admin task</sub>|<sub>Game Server info table CRUD</sub>|<sub></sub>|<sub>게임 서버 정보 테이블 CRUD</sub>
<sub>B107</sub>|<sub>ComInsMemberItemPurchase</sub>|<sub>Insert MemberItemPurchase Common table procedure </sub>|<sub></sub>|<sub>MemberItemPurchase 추가</sub>
<sub>B108</sub>|<sub>ComInsMemberItem</sub>|<sub>Insert MemberItem Common table procedure </sub>|<sub></sub>|<sub>MemberItem 추가</sub>
<sub>B109</sub>|<sub>ComInsMemberGameInfoStages</sub>|<sub>Insert MemberGameInfoStages Common table procedure </sub>|<sub></sub>|<sub>MemberGameInfoStages 추가</sub>