# KOKOMADEDA 페이지 이동 시 깜빡임·느린 로딩 개선 작업 요청

## 1. 배경

- 사이트: https://kokomadeda.com (Shopify, 일본어 쇼핑몰)
- 라이브 테마: `KOKOMADEDA Independent` v0.1.0, 커스텀 테마(테마 스토어 테마 아님)
  - Shopify 관리자에 표시되는 테마 이름: `MR.VIET 모션 배너 시안 2026-11-30` (테마 ID 189106520379, asset 경로 `/cdn/shop/t/18/`)
  - 대부분의 화면이 Shopify **Custom Liquid 섹션**을 쌓아서 만들어져 있음
- 테마 원본: `theme_export__kokomadeda-com-mr-viet-2026-11-30__05DEC2026-1228pm.zip`
  - 저장소 `goldcatcher9090/juscorp`의 `claude/kokomadeda-page-flicker-0js0mo` 브랜치에 업로드 예정
- 증상
  1. 페이지를 옮길 때마다 화면이 깜빡임(흰 화면 → 헤더가 다른 모양으로 그려졌다가 바뀜)
  2. 모바일에서 페이지 로딩이 오래 걸림
- 목표: 원인을 근본적으로 고치고, 수정 전후 수치를 같은 방법으로 측정해 비교

## 2. 이미 확인된 원인 (2026-12-04~05 실측)

### 2-1. 깜빡임: CSS가 본문 곳곳에 흩어져 있음

메인 → `/collections/food` 이동을 프레임 단위로 녹화한 결과:

| 시점 | 화면 |
|---|---|
| 776ms | 완전히 흰 화면 |
| 796ms | 헤더가 **한 줄짜리**로 그려짐 (검색창이 가로 배치, 카트·카테고리 메뉴 없음) |
| 808ms | 헤더가 **두 줄짜리**로 바뀜 ← 눈에 보이는 깜빡임 |
| 944ms | 상품 목록이 나타나고, 이후 카드 배치가 한 번 더 바뀜 |

- 메인 페이지 HTML 안에 `<style>` 블록 53개(약 200KB)가 있고, `<head>`에 있는 건 21KB뿐
- 헤더 레이아웃 CSS가 헤더 HTML보다 200~340KB 뒤에 나옴
  - 예: `#km-header1 .km-linkedHead{…}`, `#km-header1 .km-actions .km-cartB…`(34KB 블록)
- 브라우저는 받은 만큼 먼저 그리기 때문에, 헤더가 스타일이 덜 적용된 상태로 한 번 그려졌다가 다시 그려짐
- 확인함: `@view-transition{navigation:auto}`만 넣어서는 **해결되지 않음** (주입 후 재녹화해도 흰 화면과 헤더 바뀜이 남음). 새 페이지가 처음 그려지는 시점에 이미 미완성 상태이기 때문

### 2-2. 느린 로딩: HTML이 너무 크고 JS가 메인 스레드를 막음

모바일 측정값(iPhone 13 에뮬레이션, CPU 4배 감속, 4G 조건, 같은 탭에서 연속 이동, 3회 중간값):

| 페이지 | FCP | LCP | load | TBT | HTML(원본/gzip) |
|---|---|---|---|---|---|
| 메인 `/` | 1.56s | 1.64s | 3.45s | **1.52s** | 879KB / 206KB |
| 컬렉션 `/collections/food` | 1.18s | 2.10s | 3.42s | 0.34s | 1.06MB / 221KB |
| 상품 `/products/numbuzin-no5-glutathione-c-serum-30ml` | 0.80s | 1.77s | **5.35s** | **1.45s** | 1.23MB / 275KB |
| 상품 (LION 커피 코나 198g) | 0.75s | 1.57s | 4.04s | **1.37s** | 1.28MB / 277KB |
| 검색 `/search?q=コーヒー` | 1.08s | 1.94s | 2.57s | 0.76s | 1.07MB / 229KB |
| FAQ / 스토리 / 특전 | 0.9~1.4s | 1.5~1.6s | 1.8~2.3s | 0.3~0.7s | 790~860KB |

- PC는 대체로 양호: FCP 0.5~1.0s, TBT 0~40ms
- Shopify 서버 처리 시간(`server-timing: processing`): 페이지당 160~330ms, 검색만 415~676ms
- 모든 페이지가 `cf-cache-status: DYNAMIC`

원인(영향이 큰 순서):

1. **HTML이 너무 큼 (모든 페이지 공통, 최대 원인)**
   - 인라인 JS 약 620KB와 인라인 CSS 약 200KB가 HTML 안에 들어 있음
   - HTML 안의 코드는 브라우저가 캐시하지 못해서, 페이지를 옮길 때마다 다시 받고 다시 해석함
   - 상품 페이지 트레이스(모바일 4배 감속): HTML 해석 775ms, **스타일 재계산 177회(795ms), 레이아웃 계산 54회(1,246ms)**
2. **상품 레이아웃을 JS가 계산함**
   - `updateProductLayout`(상품 템플릿 인라인 스크립트, `.km-layout`, `.km-buybox`, `.km-info > .km-shipping-mobile`를 다룸)가 `clientWidth`와 CSS 변수(`ultra-gallery-min`, `wide-info-min`, `brand-rail-width` 등)를 `getComputedStyle`로 읽어 `ultrawide / wide / 기본` 모드와 column gap을 정함
   - 이 함수가 CPU를 약 284ms 사용
   - 그려진 뒤에 레이아웃이 바뀌어 **PC CLS 0.28~0.53** (`SECTION.km-info`, `DIV.km-image-wrap`)
3. **메인 페이지 위젯 JS가 한꺼번에 실행됨**: 인라인 JS 합계 약 960ms
   - 최근 본 상품 `render()`, 배너 슬라이더 `draw()`/`updateButtons()`, 추천·랭킹 등
   - 화면 아래쪽 위젯도 첫 로딩 때 즉시 실행됨
4. **검색 페이지**
   - 서버 응답이 가장 느림
   - 약 2초 뒤 `search_recommended` 섹션이 끼어들어 결과 목록 전체가 밀림 (CLS 0.87~0.95)
5. **기타**
   - 메인 배너 슬라이더(`.km-banner-slider`)가 로드 후 높이가 바뀜 (CLS: PC 0.10, 모바일 0.30)
   - 강제 레이아웃 호출이 많음: `getPropertyValue` 384ms, `getBoundingClientRect` 157ms (상품 페이지)
   - Judge.me 리뷰 앱이 XHR로 JS를 받아 `Function()`으로 실행(약 120ms)
   - Shopify 플랫폼이 메인 페이지에서 결제용 legacy JS 약 550KB를 preload함 (테마에서 바꾸기 어려움)
   - 웹폰트 `KM Sans`(`font-display:swap`)를 `km-fonts.css`에서 불러옴. 이 `<link>`가 **두 번** 중복으로 들어가 있음

문제 없는 것: 이미지(lazy 로딩, 크기, webp 모두 적절), alt, H1, canonical, 모바일 가로 스크롤, 페이지 이동 중 오류

### 2-3. 기타 품질 이슈 (우선순위 낮음)

- `/collections/cosmetic`, 검색, 404 페이지의 meta description이 사이트 기본 문구 그대로임
- 상품 페이지 `<title>`에 상점 이름이 두 번 들어감 (예: `ナンバーズイン 5番 …｜KOKOMADEDA｜ショッピングはKOKOMADEDA`)
- 모바일에서 쿠키 동의 배너가 화면의 약 60%를 가림
- 라이브 테마 이름이 `…시안…`이라, 시안용 테마가 그대로 게시된 것인지 확인 필요

## 3. 작업 요청 (우선순위 순)

> 작업 브랜치: `claude/kokomadeda-page-flicker-0js0mo` (저장소 `goldcatcher9090/juscorp`)
> 먼저 zip을 `theme/` 폴더에 풀고, 원본 상태 그대로 한 번 커밋한 다음 수정을 시작할 것. 그래야 변경 내역을 diff로 비교할 수 있음.

### 작업 1. 인라인 CSS·JS를 asset 파일로 분리 (효과 최대)

- 섹션과 스니펫 안의 `<style>`을 모아서 `assets/km-*.css`로 옮기기
  - 헤더와 공통 레이아웃 CSS는 `layout/theme.liquid`의 `<head>`에서 `stylesheet_tag`로 불러오기
  - 특정 템플릿에서만 쓰는 CSS는 해당 템플릿에서만 불러오기
- `<script>`를 `assets/km-*.js`로 옮기고 `defer`로 불러오기
  - Liquid 값이 필요한 부분은 `data-` 속성이나 작은 JSON `<script type="application/json">`으로 넘기기
- `km-fonts.css` 중복 `<link>` 제거
- 목표: 페이지당 HTML 약 1MB → 200KB 이하. 헤더가 첫 화면부터 최종 모양으로 그려질 것

### 작업 2. 상품 레이아웃을 CSS로 처리

- `updateProductLayout`이 하는 모드 판정(ultrawide / wide / 기본, column gap)을 CSS grid와 미디어 쿼리 또는 컨테이너 쿼리로 옮기기
- 리뷰·브랜드 레일·카테고리 레일이 있는지는 Liquid에서 class로 미리 붙이기
- 목표: PC 상품 페이지 CLS 0.1 미만, 해당 JS 제거

### 작업 3. 메인 페이지 위젯 지연 실행

- 화면 아래쪽 위젯(최근 본 상품, 추천, 랭킹 등)은 `IntersectionObserver`로 화면에 가까워질 때 초기화
- 배너 슬라이더는 첫 슬라이드의 높이를 CSS `aspect-ratio`로 미리 잡아두기
- 목표: 모바일 메인 TBT 1.5s → 0.6s 이하, 모바일 CLS 0.1 미만

### 작업 4. 검색 페이지

- `search_recommended` 섹션은 높이를 미리 잡아두거나, 결과 목록 아래에 붙도록 위치 고정
- 검색 템플릿의 Liquid 반복과 중첩을 줄여 서버 처리 시간 단축
- 목표: 검색 CLS 0.1 미만

### 작업 5. 강제 레이아웃 줄이기

- JS에서 값 읽기(`getComputedStyle`, `getBoundingClientRect`, `clientWidth`)와 쓰기(style 변경)를 섞지 말고 모아서 처리
- 필요하면 `requestAnimationFrame` 안에서 처리

### 작업 6. 마무리: 부드러운 페이지 전환 (작업 1~5 이후)

`layout/theme.liquid`의 `<head>`에 추가:

```html
<style>@view-transition{navigation:auto}</style>
<script type="speculationrules">{"prefetch":[{"where":{"and":[{"href_matches":"/*"},{"not":{"href_matches":["/cart*","/checkouts/*","/account*"]}}]},"eagerness":"moderate"}]}</script>
```

### 주의사항

- 라이브 테마를 직접 수정하지 말고, 복제한 테마에서 확인한 뒤 게시할 것
- 디자인과 기능은 그대로 유지(시각적 변경 없음)할 것. 장바구니, 카트 레일, 쿠폰, 검색 자동완성, 리뷰 모달을 꼭 회귀 테스트할 것
- Shopify 테마 편집기의 섹션 설정(`{% schema %}`)이 깨지지 않게 할 것

## 4. 측정 방법 (수정 전후 비교용)

- 도구: Playwright + Chromium
- 순서: 같은 탭에서 아래 10개 경로를 순서대로 이동하고, 이 이동을 3회 반복해 중간값 사용
  `/` → `/collections/food` → `/products/numbuzin-no5-glutathione-c-serum-30ml` → `/collections/cosmetic` → LION 커피 상품 → `/search?q=コーヒー` → `/pages/faq` → `/pages/story` → `/pages/benefits` → `/`
- PC: 1366×850
- 모바일: `devices['iPhone 13']`, CDP `Emulation.setCPUThrottlingRate {rate:4}`, `Network.emulateNetworkConditions {latency:150, download 9Mbps, upload 1.5Mbps}`
- 수집 항목
  - Navigation Timing: TTFB, DCL, load, HTML 크기
  - `server-timing` 헤더의 `processing`
  - PerformanceObserver: FCP, LCP, CLS, longtask(TBT = Σ(duration−50ms))
- 깜빡임 확인: CDP `Page.startScreencast`로 페이지 이동을 녹화해 프레임을 비교
- 원인 분석: CDP `Profiler`(스크립트별 CPU 시간), Chrome 트레이스(`devtools.timeline`)로 ParseHTML, UpdateLayoutTree, Layout 횟수와 시간 확인
- 기존 측정은 미국 클라우드의 헤드리스 Chrome에서 했음. judge.me API, shop.app, Shopify 분석 서버는 네트워크에서 막힌 상태로 측정함

## 5. 완료 기준

- 페이지 이동 녹화에서 헤더가 한 번에 최종 모양으로 그려질 것
- 페이지당 HTML 200KB 이하 (gzip 전 기준)
- 모바일 TBT: 메인·상품 0.6s 이하
- CLS: 모든 페이지 0.1 미만
- 위 2-2 표와 같은 형식으로 수정 전후 비교표 제출
