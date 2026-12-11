# 설계 요약
빌로그(BILLOG) — 주문 한 줄이면 견적서부터 청구서까지. 주문 정보로 견적서·청구서를 만들고 거래처에 보내 입금까지 챙기는 모바일 서비스.

## 기존 코드 (변경 없음)
core(validate·calc·korean_amount·next_number·render·biz_no_ok) · cli. 범위 밖: 전자세금계산서, 메일 발송, 결제, PDF 변환, 세무 판단.

## 모바일 확장 설계 (docs 산출물)
- 기존 quoteinv 엔진은 그대로 두고 화면·API로 감싼다.
- 디자인: 주요색 #3346C8 + 강조색 #FFC857, Pretendard, 카드 18px, 하단 탭 5개(홈 / 문서함 / 새로 만들기 / 거래처 / 마이).
- 자세한 내용: UI·기능정의서·API·디자인시스템 docx 4종, 모바일 프로토타입 html, 디자인 이미지 3장.
