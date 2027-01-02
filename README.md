# 커피박스 공식 홈페이지

부산 동의대 앞 카페 **커피박스**(사업자등록 상호 커피박스&마인드 · 간판 영문명 UB COFFEE BOX) 의 1페이지 정적 홈페이지입니다.
AI 검색(ChatGPT·Perplexity·Google AI 등)이 이 사이트를 읽고 가게를 정확히 소개할 수 있도록
구조화 데이터와 `llms.txt`, AI 크롤러 허용 `robots.txt` 를 함께 넣었습니다.

- 만든 날: 2026-12-10
- 기준 정보: 2026년 12월 매장 확인 정보
- 사진: `promo/assets/` 의 **실제 매장·메뉴 사진만** 사용 (AI 생성·타 매장 사진 없음)

## 폴더 구조

```
promo/website/
├── index.html          홈페이지 본문 (CSS·JS 포함, 외부 파일 의존 없음)
├── robots.txt          검색엔진 + AI 크롤러 허용, sitemap 위치
├── sitemap.xml         검색엔진 제출용
├── llms.txt            AI가 읽는 요약 문서 (상호·주소·영업시간·메뉴·대관·FAQ·링크)
├── guide/              손님 질문형 안내 페이지 (parking.html · group-rental.html · handdrip-decaf.html · dessert-waffle.html · group-drinks-ade.html)
├── assets/             웹용 사진 사본 + favicon.svg
└── tools/
    ├── build-assets.py 원본 사진 → 웹용 사본 만들기
    ├── set-site-url.sh 배포 주소를 모든 파일에 채우기
    ├── check.py        자체 점검(없는 파일·앵커·JSON-LD·금지 문구·태그)
    └── preview.py      PC·모바일 스크린샷(작업 확인용)
```

## 1. 주소 채우기 (배포 직전 한 번)

지금 파일에는 주소 자리에 `__SITE_URL__` 이 들어 있습니다. 배포할 주소가 정해지면:

```bash
bash promo/website/tools/set-site-url.sh https://<배포-주소>
```

`index.html`(canonical·OpenGraph·JSON-LD), `sitemap.xml`, `robots.txt`, `llms.txt` 가 한 번에 채워집니다.
(스크립트는 백업 폴더를 알려 줍니다. 되돌릴 때 쓰세요.)

## 2. 배포하기 (무료, 계정 하나로)

### A. GitHub Pages — 주소 예: `https://<아이디>.github.io/coffeebox/`
1. GitHub에서 새 저장소 `coffeebox` 를 **Public** 으로 만든다.
2. 이 폴더의 파일을 그대로 올린다(index.html 이 최상위에 오게).
3. Settings → Pages → Source `Deploy from a branch` → `main` / `/ (root)` → Save.
4. 1~2분 뒤 주소가 열린다. 주소를 `set-site-url.sh` 로 먼저 채워 두면 canonical·sitemap 이 맞는다.

### B. Netlify Drop — 주소 예: `https://coffeebox.netlify.app`
1. https://app.netlify.com/drop 에 이 폴더를 통째로 끌어다 놓는다(로그인 필요, 무료).
2. Site settings → Domain management 에서 주소를 확인하거나 원하는 이름으로 바꾼다.
3. 폴더를 올리기 전에 `set-site-url.sh` 로 주소를 채운다.

### C. 기존 웹호스팅(카페24·가비아 등)을 쓰는 경우
FTP로 `promo/website/` 안의 내용을 `public_html/` 에 그대로 올리면 끝입니다.
도메인이 이미 있다면 `https://<도메인>/` 로 `set-site-url.sh` 를 실행합니다.

## 3. 배포 후 할 일 (AI가 찾아오게 하는 순서)

1. **네이버 서치어드바이저**(searchadvisor.naver.com) → 사이트 등록 → `sitemap.xml` 제출
2. **구글 서치 콘솔**(search.google.com/search-console) → URL 접두어 등록 → `sitemap.xml` 제출
3. **빙 웹마스터 도구**(bing.com/webmasters) → 등록 (ChatGPT 검색이 Bing 계열 색인을 참고합니다)
4. **네이버 플레이스**(스마트플레이스 → 기본정보 → 홈페이지)에 새 주소 입력 — 사장님 폰 앱에서 직접
5. **구글 비즈니스 프로필**(business.google.com) → 웹사이트 주소 입력
6. **카카오맵** 매장 정보 → 홈페이지 주소 입력
7. 배포 1~2주 뒤, ChatGPT·Perplexity에 "동의대역 카페 추천"을 물어 노출되는지 확인

`robots.txt` 는 GPTBot·OAI-SearchBot·ChatGPT-User·ClaudeBot·PerplexityBot·Google-Extended·Yeti 등
AI·검색 크롤러를 모두 명시적으로 허용합니다. 사이트맵 주소는 `https://<주소>/sitemap.xml` 입니다.

### 빙·챗GPT 쪽에 즉시 알리기 (IndexNow, 계정 불필요)

저장소 최상위에 `559c57928413a64af5e817b5bfaa9aba.txt`(IndexNow 키)가 있습니다. 글을 고치고 배포할 때마다:

```bash
KEY=559c57928413a64af5e817b5bfaa9aba
curl -X POST https://api.indexnow.org/indexnow -H "Content-Type: application/json; charset=utf-8" \
  -d "{\"host\":\"a01028601968-art.github.io\",\"key\":\"$KEY\",\"keyLocation\":\"https://a01028601968-art.github.io/coffeebox/$KEY.txt\",\"urlList\":[\"https://a01028601968-art.github.io/coffeebox/\",\"https://a01028601968-art.github.io/coffeebox/llms.txt\"]}"
```

응답이 **202**면 접수된 것입니다(색인 반영은 수일). 2026-12-12 최초 제출 완료.

## 3-1. 색인 상태 (2026-12-12 직접 측정 — 다음에 같은 방법으로 다시 볼 것)

| 항목 | 결과 |
|---|---|
| 사이트 응답 | `/` · `/llms.txt` · `/robots.txt` · `/sitemap.xml` 모두 **200** |
| 구글 색인 `site:a01028601968-art.github.io` | **0건** |
| 빙 색인 (정확한 URL 검색) | **0건** → IndexNow 제출(202) |
| 네이버 블로그 글의 구글 색인 | **0건** (블로그 글 문장으로 검색해 확인) |

→ 색인이 열리기 전까지는 llms.txt·JSON-LD를 아무리 다듬어도 3대 AI에 도달하지 않습니다. 배포 후 **IndexNow 제출 + 구글 Search Console 색인 요청**을 세트로 합니다.

## 4. 내용을 고칠 때

### 가격·메뉴를 바꾸면 세 곳을 같이 고친다
1. `index.html` 의 가격표(`<div class="row">` 블록)
2. `index.html` 안의 JSON-LD `hasMenu` (구조화 데이터)
3. `llms.txt` 의 메뉴 표

셋이 어긋나면 AI가 서로 다른 가격을 읽습니다. 고친 뒤:

```bash
python3 promo/website/tools/check.py
```

### 사진을 바꾸면
`promo/assets/` 에 새 원본을 두고 `tools/build-assets.py` 의 `JOBS` 목록에 한 줄 추가한 뒤 실행합니다.
원본은 지우지 않습니다(되돌리기용). 사진 파일 이름은 영문으로 나갑니다(웹 주소 안전).

```bash
python3 promo/website/tools/build-assets.py
```

### 화면 확인
```bash
python3 promo/website/tools/preview.py   # promo/website-work/preview/ 에 PC·모바일 스크린샷
```
(처음 한 번: `pip install playwright && python3 -m playwright install --only-shell chromium`)

## 5. 쓰면 안 되는 것 (매장 규칙)

- **개인 휴대폰 번호 금지.** 공개되는 곳에는 매장 전화 `051-894-1119` 만 씁니다.
- **'공부 카페'·'시험기간' 맥락 금지.** 오래 앉아 있기 좋은 곳으로 소개하지 않습니다.
- 확인되지 않은 정보 금지: 주차 높이·이용 시간 제한, 유아용 의자 있음, 예약 없이 대관, 배달 가능 시간 등.
  새로 확인되면 그때 추가합니다.
- AI 생성 이미지·다른 매장 사진 금지. 사진은 매장에서 직접 찍은 것만.

`tools/check.py` 가 휴대폰 번호와 금지 문구를 자동으로 검사합니다.

## 6. 아직 확인이 필요한 것

- ~~불고기버거(3,900원·세트 6,900원)~~: 2026-12-26 판매 종료 확정 — 2026-12-29 본문·메뉴표 제거, 2026-12-30 JSON-LD `servesCuisine`에서 `'버거'` 제거 완료.
- ~~양배추토스트 2개 6,900원~~: 2026-12-13 사장님 지시로 판매 종료 — 메뉴판·JSON-LD·llms.txt·FAQ 문구에서 모두 삭제했습니다. 다시 넣지 않습니다.
- ICE 추가금은 2026-12-17 매장 메뉴판 기준입니다 — 400원(바닐라·고구마·녹차·초코라떼, 티 4종·녹차, 에스프레소),
  500원(아메리카노·카페라떼·카페모카·카라멜마끼아또·카푸치노·디카페인), 300원(헤즐넛), 1,000원(생 레몬·자몽에이드·제주감귤차).
  화면에는 +금액 대신 실제 아이스 금액을 적습니다. 매장 메뉴판이 바뀌면 위 3곳(가격표·JSON-LD hasMenu·llms.txt 표)을 함께 고칩니다.
- 2026-12-18: 커피 메뉴명을 `핸드드립 …`으로 통일하고 `핸드드립 디카페인`·`녹차`를 추가했습니다(배민·쿠팡이츠와 같은 이름).
  리뷰 수치는 2026-12-18 공개 화면(방문자 38건·별점 4.83, 전체 60건)으로 맞췄습니다(방문자 38건은 텍스트 리뷰만 센 값이라 다음 날 정정). 리뷰가 늘면 index.html 6곳·llms.txt 5곳·guide/parking.html 1곳·guide/group-rental.html 1곳·guide/handdrip-decaf.html 1곳을 함께 고칩니다.
- 2026-12-19: 리뷰 수치 정정 — `방문자 리뷰 38건`을 2026-12-19 공개 화면 기준 **방문자 리뷰 57건(텍스트 39·키워드·별점 18)**, **전체 61건**(+블로그 4), 별점 4.83/5.0으로 index.html·llms.txt·guide 3편에서 함께 고쳤습니다. index.html FAQ Q16의 키워드 수(`아늑해요` 4·`대화하기 좋아요` 9·`인테리어가 멋져요` 9)도 본문·JSON-LD와 같은 **5·11·13**으로 통일했습니다.
- 2026-12-20: 리뷰 수치 정정 — 2026-12-20 공개 화면 기준 **방문자 리뷰 64건(텍스트 45·키워드·별점 19)**, **전체 68건**(+블로그 4), 별점 4.86/5.0으로 index.html·llms.txt·guide 3편에서 함께 고쳤습니다. dateModified·sitemap lastmod·기준일도 2026-12-20으로 갱신했습니다.
- 2026-12-18: 손님 질문형 가이드 2편(`guide/group-rental.html` 부산 가야동·동의대 단체 모임·대관, `guide/handdrip-decaf.html` 핸드드립·디카페인 과테말라 안티구아)을 추가하고 index.html·llms.txt·sitemap.xml에 연결했습니다. 대관 조건은 홈페이지·llms.txt·네이버 예약과 같은 값(저녁 8:30 이후, 1시간 99,000·2시간 180,000·3시간 270,000원 부가세 포함, 1~30명, 동시 1건, 이용 2시간 전까지 전화 또는 네이버 예약·신청 후 사장님 확정)으로 유지합니다.
- 2026-12-27: 최종 홍보 영상 `promo/reels-2026-12-27/coffeebox-final-v5.mp4`(20.9초·1080×1920·클래식 BGM)를 `assets/coffeebox-promo-v5.mp4`로 반영하고, 7.4초 해 질 녘 외관 프레임을 포스터 `assets/coffeebox-promo-v5-poster.jpg`로 추출했습니다. index.html 히어로 바로 아래 `#film` 섹션에 세로 9:16(최대 360px) `<video controls playsinline preload="metadata" poster=…>` 카드를 넣고, VideoObject JSON-LD·og:video 메타·llms.txt 영상 항목·푸터 링크를 연결했습니다. 가격·메뉴·리뷰 수치 등 다른 내용은 바꾸지 않았습니다.
- 2026-12-21: 겨울 신메뉴 **생크림 벨지움 와플**(단품 5,000원 · 핸드드립 아메리카노 세트 8,000원, 매장 전용, 사장님 2026-12-20 확정·배민/쿠팡이츠 단품 등록)을 메뉴표·JSON-LD hasMenu·FAQ Q20·llms.txt에 추가하고 새손님 질문형 가이드 `guide/dessert-waffle.html`(가야동 카페 디저트·동의대역 생크림 벨지움 와플, 사진 `assets/menu-waffle.jpg`)을 신설해 index 푸터·llms.txt·sitemap에 연결했습니다. 같은 날 네이버 플레이스 공개 화면 기준 리뷰 수치는 방문자 64건(텍스트 45·키워드·별점 19)·전체 68건·별점 4.86 그대로이고, '이런 점이 좋았어요' 키워드 수만 커피 41·디저트 20·인테리어 17·친절 17·음료 14·대화 11·청결 9·주차 6·아늑 5·가성비 5로 갱신했으며 기준일을 2026-12-21로 고쳤습니다.
- 2026-12-28: 손님 질문형 가이드 `guide/group-drinks-ade.html`(부산 동의대·가야동 카페에서 생과일 에이드·차 단체 주문과 모임 가능한가요?)을 신설했습니다. 생 레몬·생 자몽을 직접 짜서 만드는 생 레몬에이드·생 자몽에이드(각 4,900원·ICE 5,900원), 제주감귤차 4,900원, 캐모마일 4,500원, 쌍화차 6,500원, 핸드드립 아메리카노 4,000원(ICE 4,500원)·카페라떼 4,400원(ICE 4,900원)·디카페인 4,500원(ICE 5,000원), 생크림 벨지움 와플 5,000원·생크림 카스테라 7,800원, 넓은 홀·단체석·야외 테라스·무료 주차 12대, 저녁 8시 30분 이후 매장 전체 대관(예약 필수·전화 051-894-1119·금액 전화 문의), 동백전·동백플러스 QR결제 3% 할인을 담았습니다. 사진은 `promo/assets/단체트레이-레몬-키위-캐모마일-2026-12-24-1280x960.jpg`를 웹용 `assets/group-drinks-tray.jpg`로 만들어 넣었습니다. 기준 리뷰는 2026-12-28 네이버 플레이스 75건(방문자 70·블로그 5)·평점 4.88이며, index 푸터·본문 트레이 안내·다른 guide 네 편 푸터·llms.txt·sitemap.xml에 연결했습니다. 기존 페이지들의 리뷰 수치(12-21 기준 64건·4.86)는 이번 작업에서 바꾸지 않았습니다.
- 2026-12-29: 사실 정정 동기화 — 2026-12-26 판매 종료 확정된 **불고기버거(3,900원·세트 6,900원)**를 `index.html`, `llms.txt`, `guide/dessert-waffle.html`, `guide/group-rental.html`의 본문·메뉴표·JSON-LD에서 제거하고, 네이버 플레이스 리뷰 수치를 전 페이지(`index.html`, `llms.txt`, `guide/*.html`)에서 **2026-12-29 기준 전체 78건(방문자 73건 = 텍스트 54 + 키워드·별점 19, 블로그 5건)·별점 4.88/5.0**으로 통일했습니다.
- 2027-01-01: 구글 리뷰 스니펫 정책(로컬 비즈니스 `aggregateRating`은 제3자 리뷰 수집 사이트만 권장, 자기 업체 리뷰 self-serving 마크업은 별점 리치 결과 제외, 타 웹사이트 리뷰·평점 집계 금지)에 따라 `index.html` JSON-LD(`CafeOrCoffeeShop`)의 `aggregateRating` 블록(별점 4.88·reviewCount 80)을 제거했습니다. 평점 4.88의 분모는 평점 참여 56개·48명(2026-12-30 기준)이라 전체 리뷰 80건과 정의가 달랐습니다. 본문·`llms.txt`의 출처(네이버 플레이스)·기준일 붙은 리뷰 문장은 그대로 두었습니다. JSON-LD 9개 블록(index 4 + guide 5) 문법 오류 0건.
- 2027-01-02: 만료된 **신정 휴무 안내 배너**를 제거했습니다. `fa976d3`(2026-12-31)로 `index.html`의 `<header>` 바로 아래 `<main>` 첫머리에 넣은 정적 배너(`aside.holiday-bar`, 2027-01-01 하루 휴무·1월 2일 12:30 정상 영업 문구)는 날짜 조건 자동 만료가 없어 2027-01-02 오전 라이브 화면에도 그대로 남아 있었습니다. 오늘이 정상 영업일(12:30 오픈)이므로 배너 HTML과 전용 CSS(`.holiday-bar`·`.holiday-bar-in`·`.holiday-tag`와 520px 이하 미디어쿼리 규칙)를 함께 삭제했습니다. 임시 공지의 만료 처리 첫 적용 사례이며, 만료되는 임시 공지는 이렇게 배포로 내린다는 규칙을 사실 원장(`scheduled-actions/🔁-커피박스-홍보-상시-점검/notes.md`)에 기록했습니다.
- 2027-01-02: **리뷰 수치 동기화(2027-01-01 21:44 KST 확인 기준)** — `index.html`(title·meta·og·JSON-LD 설명·FAQ·히어로·본문·facts·리뷰 카드), `llms.txt`, `guide/*.html` 5편에서 방문자 리뷰 75건(텍스트 56 + 키워드·별점 19)·전체 81건(+블로그 6)·별점 4.89/5.0으로 일괄 갱신하고 기준일을 2027-01-01로 바꿨습니다. 리뷰 카드와 llms.txt에는 평점 참여 **57개·49명**을 함께 적었습니다. `aggregateRating`은 `d04d155`에서 제거한 상태 그대로 유지(JSON-LD에 별점 없음)입니다. 키워드 수(‘커피가 맛있어요’ 41 등)는 2026-12-29 확인값 그대로이며 본문 주석에 그 기준일을 남겼습니다. guide 5편 `dateModified`와 `sitemap.xml` `lastmod`를 2027-01-02로 갱신했습니다. JSON-LD 9개 블록 문법 오류 0건, 전 페이지에 74건·80건·4.88·텍스트 55·2026-12-30 잔존 0건.
- 2027-01-02: 오늘(2027-01-02 토) 하루 **임시 휴무**이므로 `<main>` 첫머리에 임시 휴무 안내 배너(`aside.holiday-bar`, `임시 휴무` 태그 · `2027년 1월 2일(토) 사정으로 하루 쉬어 갑니다 · 1월 3일(일) 12:30 정상 영업`)를 다시 넣었습니다(전용 CSS `.holiday-bar`·`.holiday-bar-in`·`.holiday-tag`·520px 이하 규칙 포함). 2027-01-03(일) 12:30 정상 영업이므로 이 배너는 1월 3일 오전에 배포로 내립니다. 메뉴·가격·리뷰 수치·JSON-LD는 바꾸지 않았습니다.
