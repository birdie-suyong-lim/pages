# fenceops — 울타리작전 iOS 앱용 파일

- `ratios.json`: 난이도 비율표. 앱이 6시간에 한 번 받아 간다.
  - 원본은 위키 `admin/docs/울타리퍼즐/generator/ratios.json`이다. 거기서 고치고 엔진 테스트(`testPublishedFileIsValid`)를 통과한 뒤 복사해 올린다.
  - 첫 항목(2026-01-01)은 절대 고치지 않는다. 새 비율은 **며칠 뒤** 시작일을 가진 항목을 끝에 더한다.
- `privacy/`, `support/`: 개인정보처리방침·고객 지원 페이지 (앱스토어 커넥트 URL). 원본은 위키 `admin/docs/울타리퍼즐/출시/privacy.html`, `support.html`.
