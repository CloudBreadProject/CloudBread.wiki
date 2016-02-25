This documnet is deplcated in CloudBread 2.0.0 replease.
Please, visit new wiki document home. [CloudBread Project wiki](https://github.com/CloudBreadProject/CloudBread/wiki)  
* * *

###CloudBread 프로젝트는
클라우드 기반 무료 오픈소스 프로젝트로, 모바일 게임과 모바일 앱에 최적화된 게임 서버 엔진입니다. 모든 서비스는 마이크로소프트의 클라우드 서비스인 Azure에 최적화되어 동작하며, 안정성과 확장성을 목표로 개발 중입니다.




###클라이언트 게임 개발자 / 서버 개발자 장점
- 100여개의 비즈니스 로직 기본 제공.
- 파라미터에 맞춰 API를 호출하면 바로 게임 서버로 동작
- 호출 구조 파악을 위한 테스트앱 제공(Android, Windows 8 스토어앱)
- REST API 호출 함수 만들 필요 없음.(Microsoft Azure Mobile Service 클라이언트 라이브러리 이용)
- 클라우드의 장점인 최소 단위부터 최대 규모까지 확장성 제공
- IaaS보다 진화한 PaaS 클라우드
- 데이터 암호화 여부 선택 가능
- 기본 관리자 도구 제공
- 배치 작업을 위한 Worker role 프로세스 기본 제공
- 주기적으로 캠프/해카톤 진행 예정


###클라우드 아키텍처를 기본으로 제작 - PaaS / DaaS 서비스
- PaaS, DaaS 로 서비스 즉시 배포 가능.
- 관리되는 클라우드 서비스로 프론트 엔드 게임 서버, DB서버 등 가상머신(Virtual Machine) 유지관리 작업 없음
- 스케일 아웃(Scale out)을 위해 개별 가상머신 유지보수 작업 없음
- 서비스 규모 변경(Scale Up 또는 Scale Out)시 앱 구조 변경 없음
- 개발/테스트/배포 통합 개발 환경 - Visual Studio 
- 기본 테스트 툴 제공(Android, Windows 8)
- Stateless – HTTP Web API 방식을 이용하는 모바일 특화 게임 서버 엔진


###글로벌 서비스 아키텍처
- 설계 부터 클라우드 및 글로벌 서비스에 최적화된 프레임워크 적용
   Stateless Mobile Web Framework : Azure Mobile Service
   Transactional Data processing : Azure SQL Database
   NoSQL – Azure Table Storage Service 또는 Redis 캐시
   Task/Job processing : Worker Role /w Queue & Job Scheduler
   Global Traffic load balancer : Traffic manager
   Reliable transaction processor : Service Bus
- Region 별로 무한 확장 가능한 클러스터 구조 
  각 지역 DC에 하나 또는 여러 클러스터로 배치 가능
- 클라우드 서비스가 제공하는 글로벌 트래픽 분산, Region별 오토스케일(Auto Scale) 볼륨 자동 조정 및 라우팅 최적화 기능
- 글로벌 분산 DB 데이터 동기화
- 검증된 오픈소스 프레임워크 사용


###게임 서버 보안
- Microsoft 앱 보안 프레임워크로 Azure Mobile Service 보안 기능 적용
- SSL(Secure Socket Layer)기본 연결
- 프론트엔드 게임 서버와 클라이언트 통신 데이터는 암호화 선택 가능
- 배포앱 내장 인증키(AuthKey 방식)
- 표준 암호화 데이터 처리(AES256, SHA512)
- DB 데이터 암호화 선택 가능 (모든 사용자 데이터를 암호화해서 저장 가능)
- 관리자 페이지 관리 그룹별 보안 정책 적용(관리자그룹/오퍼레이터그룹/리더그룹)
- Log 데이터 암호화(Entity 단위) 가능


###기본 관리자 페이지
- 기본 관리자 화면제공
- DAU, 시간별 접속자, 구매 현황 데이터 기본 제공(Worker와 연동 필요)
- 이벤트/쿠폰/선물 관리 제공
- Activity 로그 분석 제공
- 어뷰징 규칙 설정 및 접속제한(구현 중)
- MVC 모델 + ORM을 이용해 필요할 경우 빠른 관리자 페이지 추가 제작


###Unity3D에서 게임서버 API를 호출할 경우 오픈소스 참조
- A suite of Azure Mobile Services plugins for Unity3D, cross platform with common interfaces, with examples -  https://github.com/bitrave/azure-mobile-services-for-unity3d
