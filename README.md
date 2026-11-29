# 100g / 200g Coffee Lab Sheet

아이폰에서 홈 화면 앱처럼 쓰는 커피 테이스팅 기록 웹앱. 파일 하나(`index.html`), 외부 CDN·프레임워크 없음.

- 앱 주소: https://savourofpark.github.io/coffee-lab-sheet/
- 아이폰 사파리로 위 주소를 연 뒤 **공유 → 홈 화면에 추가**
- 기록은 그 주소의 브라우저 저장소(localStorage, 키 `coffeeLabSheet.v1`)에 남습니다.
  주소가 바뀌면 따라오지 않으니 `백업·PDF → JSON 내보내기`로 옮기세요.
- 예전 버전(테이스팅 1세트)으로 저장한 기록은 열 때 자동으로 첫 테이스팅으로 옮겨집니다.

## 화면

| 탭 | 내용 |
|---|---|
| 원두 기록 | 01 BEAN IDENTITY · 02 100g/200g JOURNEY(소진 게이지) · 03 ICE/HOT TUNING(기본 3단계 + 원하는 만큼 추가·삭제) · 04 DAILY POUR LOG |
| 향미·커브 | 테이스팅 기록(한 봉지에 여러 번, 칩으로 전환) · 05 FLAVOR FINGERPRINT(8축 레이더) · TOP/MIDDLE/FINISH · 06 TEMP CURVE · 07 FINISH NOTE |
| 내 원두함 | 봉지 목록·전환·삭제 |
| 백업·PDF | JSON 내보내기/가져오기 · A4 인쇄/PDF · 초기화 |
