# Offpeak Lab

개인 연구 노트 사이트. HTML과 CSS만 쓰는 정적 사이트이고 빌드 과정은 없다.
`main`에 푸시하면 GitHub Pages가 1~2분 안에 https://mikkkees.github.io/offpeaklab/ 에 바로 공개한다.

## 일하는 방식

- 주인과는 한국어로, 쉬운 말로 대화한다.
- 새 글이나 눈에 띄는 변경은 먼저 화면을 보여주고, 확인을 받은 뒤 `main`에 푸시한다.
- 작업을 시작할 때 `git pull`을 한다. 다른 기기나 클라우드에서도 이 저장소를 고친다.
- 글의 주제나 주장이 불분명하면 추측하지 말고 물어본다.

## 공개하지 않는 것

이 저장소와 커밋 기록은 누구나 볼 수 있다. 아래 내용은 글, 코드, 커밋 메시지 어디에도 넣지 않는다.

- 가족의 신상 (이름, 나이, 성별, 학교, 사진)
- 주인의 실명, 직장 이름, 개인 이메일. 공개 연락처는 offpeaklab@gmail.com 하나뿐이다.
- 비밀번호, API 키, 토큰
- 직장에서 알게 된 내용이나 내부 자료. 전력시장 글은 공개 자료만 쓰고 출처를 밝힌다.

커밋 작성자 이메일은 GitHub noreply 주소를 쓴다.

## 파일

- `index.html`: 홈 (첫 화면, 주제 탭, Writing 목록, 연락처)
- `<이름>.html`: 글 한 편에 파일 하나
- `assets/style.css`: 공통 색, 머리말, 버튼, 홈
- `assets/post.css`: 글 페이지. 글에서 쓰는 색 변수는 `.page` 안에 있다.
- `assets/og.png`, `assets/og/<이름>.png`: 공유 카드 (1200×630)
- `feed.xml`, `sitemap.xml`: RSS와 사이트맵. 손으로 고친다.

## 글 쓰는 규칙

- 한 페이지에 영어(`<article id="en">`)를 먼저, 한국어(`<article id="ko">`)를 아래에 둔다. 두 글은 내용이 같아야 한다.
- 1인칭 에세이. 짧은 문장으로, 결론과 솔직한 한계를 함께 쓴다.
- 구성: 도입 문단(`.lede`), 핵심 숫자(`.stats`), 번호 붙은 소제목(`<span class="n">01</span>`), 표나 그림(`figure.chart`), 한계를 적는 상자(`.note`).
- 숫자는 실제 결과만 쓴다. 겪지 않은 일을 지어내지 않는다.
- 투자 글은 수익률보다 최대 낙폭을 먼저 다루고, 투자 권유가 아니라고 밝힌다.
- 주제는 Power markets, Philosophy, Investing, Quant, Automation 다섯 개다.

## 새 글을 올릴 때

기존 글(`floor.html`)을 복사해서 시작하고, 아래를 모두 고친다.

1. 글 파일의 `<title>`, 설명, canonical, `og:*`, `twitter:*`, `article:published_time`
2. `assets/og/<이름>.png`: 어두운 배경에 수요 곡선, 주황색 주제, 큰 제목. 기존 카드와 같은 모양으로 만든다.
3. `index.html`의 Writing: 새 글을 왼쪽 큰 자리(`.lead`)에 넣고, 원래 있던 글은 오른쪽 목록 맨 위로 내린다.
4. `index.html`의 주제 탭: 해당 주제의 글 수 ("Coming soon", "1 post", "4 posts")
5. `feed.xml` 맨 위에 항목 추가
6. `sitemap.xml`에 주소 추가, 홈의 `lastmod` 갱신

## 디자인

- 배경은 어두운 남색(`#0c0e14`), 상자는 `#141824`, 강조색은 주황(`#ff6a45`). 홈의 Writing 부분만 밝은 배경이다.
- 글 속 그림의 색에는 뜻이 있다. `--cyan`(연보라)은 안정·좋음, `--amber`(주황)는 모험·사람이 하는 일, `--loss`(분홍)는 손실이다. 색은 직접 쓰지 말고 이 변수를 쓴다.
- 글꼴은 영어 Schibsted Grotesk, 한국어 IBM Plex Sans KR.
- 푸시하기 전에 1280px와 390px 너비에서 본다. 가로 스크롤이 없어야 하고 그림 글씨가 겹치지 않아야 한다.
