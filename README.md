# 초1 핵심 어휘 60일 완성 · 복습 퀴즈

초등 1학년 핵심 어휘 60일(300개 항목 · 낱말 375개)을 복습하는 웹 퀴즈입니다.
하루 5항목 플래시카드(뜻 · 예문 · 비슷/반대 배지)와
**3지선다(①②③) 2문항 + O/X 1문항(총 180문항)** 퀴즈, 오답 노트, 틀린 문제만 다시 풀기,
처음부터 다시 풀기(전체 초기화)를 담고 있습니다.

- 주소(배포 예정): https://chac99775-collab.github.io/sulsul-vocab-g1/
- 학습 기록은 브라우저 `localStorage`의 `sulsul_vocab_g1_state_v1` 키 하나에만 저장됩니다.
  (같은 github.io 주소에 다른 학년 페이지가 올라가도 기록이 섞이지 않습니다.)
- 만든 곳: 엄마표 학습 자료실 · 술술 풀리는 한자
- 빌드: `web_vocab_g1/build_web.py`가 `web_src.html` + `vocab_book_g1/book_data.py`로 `index.html`을 만듭니다.
- 홈 하단의 `📖 인쇄용 84쪽 PDF 교재 보러 가기` 버튼은 `build_web.py`의 `BOOK_URL`(현재 https://blog.naver.com/narcoticsh)로 연결됩니다. 크몽 승인 후에는 이 값만 바꿔 다시 빌드하면 됩니다.
- 검증: `web_vocab_g1/test_web.py` (Playwright · Chromium, 로컬 128개 항목 통과 · console/page error 0).
  이 환경에서는 Chromium 실행에 `LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu`가 필요합니다.
- 초1 전용: 보기는 항상 3개(①②③)이며 3지선다 2 + O/X 1 구성입니다. 2쪽 PDF의 QR은 이 주소로 연결됩니다.
