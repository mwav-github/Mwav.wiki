
제목(Title)
[BizLogin-00005]_이메일 인증 개발 건
소요기간(Duedate)
2019.03.17 ~
버 전
v0.1
담당자(정/부)(Member)
김주성
Ticket Number
BizLogin-00005
발표일자
19.08.02
컨펌여부
O
목 표(Description)
  프로모터 및 멤버의 회원가입 후 이메일 인증 개발
내용(Description)
  작업내용
회원가입시 이메일 인증을 하기 위한 모듈과 JSP 페이지
이메일 발송, 이메일 인증의 기능을 담당함
   이유
필수적으로 받는 이메일의 유효한 메일인지를 확인 하기 위한 기능
    TO-DO
이메일 템플릿과 이메일 인증 확인 페이지의 UI 개선 필요
    기타 or 이슈
이메일 발송 시 이메일의 발신자가 보이지 않음
 추가 확인이 필요




참고 URL


다음버전 작업사항


소스파일 간단설명
src/main/java/net/bizLogin/promoter/controller/PmtFacilitatorController.java
예) 카카오 로그인/아웃에 대한 컨트롤러 처리. (추후 개선 필요사항) 
src/main/java/net/bizLogin/promoter/dao/PmtFacilitatorDAO.java
src/main/java/net/bizLogin/promoter/service/PmtFacilitatorService.java
src/main/java/net/bizLogin/promoter/service/PmtFacilitatorServiceImpl.java
src/main/java/net/bizLogin/promoter/vo/PmtFacilitatorPO.java
src/main/java/net/bizLogin/promoter/vo/PmtFacilitatorSO.java
src/main/java/net/bizLogin/promoter/vo/PmtFacilitatorVO.java
src/main/resources/mapper/promoter/Promoter_SQL.xml
src/main/webapp/Promoter/Facilitator/PmtLogin.jsp
src/main/webapp/Promoter/PartsOfContent/SiteHeader/PmtSiteHeader.jsp


산출물
Trello Card : https://trello.com/c/fi4rRXEo
Slack channel : https://mwavgroup.slack.com/archives/C019Y1AD0JH
Mwav-WorkFlow : https://mwavgroup.slack.com/archives/C019AFFNYJH/p1600867308001500
DB & ERD : (변경/수정된 테이블 및 필드)
               예) PromoterValue_tbl.pmtCertifyDt
화면설계서, 스토리보드 : https://ovenapp.io/view/szTFIdUTo4bjU7XT1lghm4ShzjXlDQbz/OiEsi


