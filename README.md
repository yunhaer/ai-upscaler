# AI 화질 업스케일러 (2배·4배 고화질 복원)

흐릿한 사진·썸네일·일러스트·캡처를 **서버 전송 없이 브라우저 안에서만** AI로 2배·4배 업스케일하는 무료 정적 웹도구입니다.
수익화 웹도구 4호이며, GitHub Pages에 그대로 올릴 수 있는 단일 HTML 구성입니다.

- 배포 주소 (2026-12-16 배포 완료): **https://yunhaer.github.io/ai-upscaler/**
- 개인정보처리방침: https://yunhaer.github.io/ai-upscaler/privacy.html
- 이전 도구: [1호 주식 평단가·양도세 계산기](https://yunhaer.github.io/stock-calc/) · [2호 CB·유상증자 희석 시뮬레이터](https://yunhaer.github.io/dilution-sim/) · [3호 이미지 용량 압축·리사이즈](https://yunhaer.github.io/image-tools/)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 도구 본체 — 단일 HTML 안에 CSS + JS(CORE 순수 로직 + DOM) 포함. 115KB |
| `privacy.html` | 개인정보처리방침 (사진 미전송, AI 모델 CDN 다운로드, AdSense·쿠키, EXIF 제거) |
| `og-image.png` | 1200×630 SNS 공유 썸네일 (`ai-upscaler-tests/make_og.py`로 생성) |
| `robots.txt` | 전체 허용 + sitemap 주소 |
| `sitemap.xml` | index / privacy 2개 URL |
| `README.md` | 이 문서 |

## 기능

- **드래그 앤 드롭 & 파일 선택** — JPG · PNG · WebP, 최대 30MB / 4000만 화소
- **처리 모드 2종**
  - **AI 정밀 복원** — `@tensorflow/tfjs` 4.22.0 + `@upscalerjs/esrgan-slim` 1.0.0 초해상도 모델(ESRGAN 경량)을 CDN에서 내려받아 브라우저 WebGL로 추론. 2배(`models/x2`)·4배(`models/x4`) 모델 각각 사용.
  - **초고속 선명 확대 (1초)** — 다운로드 0MB. Lanczos3 리샘플링 + 언샤프 마스크 + 경계 보존 노이즈 완화를 순수 JS로 실행.
  - AI 엔진·모델을 불러오지 못하거나 WebGL이 없으면 **자동으로 초고속 모드로 폴백**하고, 어떤 모드로 처리했는지와 사유를 화면에 표시합니다.
- **배율** — `2배`(기본) / `4배`
- **용도 프리셋 3종** — 저화질 사진 복원 / 일러스트·애니 선명하게 / 텍스트·캡처 또렷하게
  (프리셋마다 노이즈 완화·샤프닝 강도, AI 마무리 샤프닝 강도가 다릅니다)
- **모바일 브라우저 보호**
  - 타일 분할 처리 (`tileConfig`: 2배 모바일 96px·패드 8, 데스크톱 160px·패드 12 / 4배 모바일 64px·패드 8, 데스크톱 128px·패드 12) + 패딩 겹침으로 이음새 최소화
  - 진행률 바 + `타일 8 / 24 처리 중...` 라벨 + **취소** 버튼(타일마다 취소 확인)
  - **자동 안전 상한** — 예상 출력이 1600만 화소(휴대폰에서는 800만 화소)를 넘으면 원본을 비율로 줄여 상한 안에 맞추고, 실제 처리할 입력/출력 해상도를 시작 전에 안내
  - 경고 — 결과 800만 화소 초과 또는 1500px 이상 이미지를 4배로 키울 때
- **전/후 비교** — 슬라이더 비교(원본을 결과 크기에 맞춰 확대해 같은 크기로 비교) / 나란히 비교 / **2배 돋보기**(포인터 위치를 2배 확대해 원본·결과를 반으로 나눠 표시)
- **출력** — PNG 무손실(투명도 유지) / WebP / JPEG(투명 부분은 흰색), 품질 슬라이더 60~100%
- **투명 PNG** — RGB는 업스케일(AI 또는 Lanczos), 알파 채널은 Lanczos로 함께 확대해 유지
- **안심 배지** — "내 사진이 서버로 전송되지 않고 기기 안에서만 처리됩니다"
- **첫 실행 안내** — AI 엔진(tf.js 1.4MB) + 모델(2배 0.90MB / 4배 0.93MB) = 약 2.4MB(압축 전송 약 1.1MB), 보통 Wi-Fi에서 3~15초
- **SEO/수익화** — 한국어 메타태그, OG/Twitter, canonical, JSON-LD(`WebApplication` + `FAQPage`), FAQ 아코디언 7문항, 애드센스 배치 자리 3곳(`class="ad-slot"`), 다크모드, 인쇄 스타일

## 검증된 AI 엔진·모델 CDN (HTTP 200 + CORS)

2026-12-16 직접 `curl`로 HTTP 200, `access-control-allow-origin: *`, 크기를 확인한 URL만 코드에 넣었습니다.
(전체 표는 `ai-upscaler-tests/cdn-report.json`, 재검증은 `python3 web-tools/ai-upscaler-tests/verify_cdn.py`)

| 자산 | URL | 크기 |
|---|---|---|
| tf.js 4.22.0 (jsDelivr 우선) | `https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.22.0/dist/tf.min.js` | 1,469,843 B (gzip 전송 291,305 B) |
| tf.js 4.22.0 (unpkg 예비) | `https://unpkg.com/@tensorflow/tfjs@4.22.0/dist/tf.min.js` | 1,469,843 B |
| ESRGAN-slim x2 model.json | `https://cdn.jsdelivr.net/npm/@upscalerjs/esrgan-slim@1.0.0/models/x2/model.json` | 12,336 B |
| ESRGAN-slim x2 weights | `.../models/x2/group1-shard1of1.bin` | 888,300 B |
| ESRGAN-slim x4 model.json | `.../models/x4/model.json` | 12,336 B |
| ESRGAN-slim x4 weights | `.../models/x4/group1-shard1of1.bin` | 933,804 B |

- 두 CDN 모두 `*` 경유의 `.../models/` 베이스 + `x{2|4}/model.json` 경로를 사용하며, 같은 자산이 unpkg에도 있습니다.
- 모델은 표준 Keras 레이어(Conv2D·Activation·Concatenate·Add·UpSampling2D)만 사용해 커스텀 레이어 등록 없이 `tf.loadLayersModel`로 바로 로드됩니다.
- 실제 Chromium(headless + SwiftShader WebGL)에서 모델 로드·타일 추론·4배 모델까지 동작을 확인했습니다(`run_browser_test.py`).

## 동작 개요

1. 파일을 읽어 원본 크기의 캔버스에 그립니다. `estimate()`가 예상 출력·안전 상한을 계산합니다.
2. **AI 모드**: `tfjs` 스크립트 → 모델(`x2`/`x4`)을 jsDelivr에서, 실패하면 unpkg에서 내려받습니다. 이미지는 타일로 나눠 패딩을 포함해 모델에 넣고, 내부 영역만 잘라 출력 캔버스에 붙입니다. 진행률은 타일마다 갱신되며 `await yieldFrame()`으로 화면을 갱신하고 취소를 확인합니다. 마지막에 프리셋별 약한 마무리 샤프닝을 적용합니다.
3. **고속 모드**: 노이즈 완화(3×3 경계 보존) → 가로 Lanczos3 → 세로 Lanczos3 → 언샤프 마스크(3×3 이항 블러)를 128행 밴드 단위로 실행하며 진행률을 표시합니다.
4. 결과 캔버스를 선택 형식으로 인코딩(`toBlob`)해 Blob URL로 다운로드하고, 전/후 비교와 2배 돋보기에 사용합니다.

## 검증

테스트 스크립트는 `web-tools/ai-upscaler-tests/`에 있습니다.

```sh
# 전체: Node 로직/DOM → 정적 → CDN HTTP 200 → 실제 브라우저(Chromium+WebGL)
sh web-tools/ai-upscaler-tests/run_all.sh

# 개별 실행
node web-tools/ai-upscaler-tests/run_tests.js          # 244 checks (미니 DOM + 실제 픽스처 픽셀)
python3 web-tools/ai-upscaler-tests/check_static.py     # 마크업/SEO/JSON-LD/요구 기능/파일 구성
python3 web-tools/ai-upscaler-tests/verify_cdn.py       # 외부 CDN URL HTTP 200·CORS·크기
python3 web-tools/ai-upscaler-tests/run_browser_test.py # 실제 Chromium: AI 타일 추론·4배·알파·취소·폴백·다운로드
```

- Node가 PATH에 없으면 Playwright 드라이버에 포함된 Node(`/workspace/.local/lib/python3.12/site-packages/playwright/driver/node`)를 사용합니다(`run_all.sh`가 자동 탐색).
- `run_browser_test.py`는 Chromium용 공유 라이브러리(`/workspace/.local/sysroot`)와 Playwright 브라우저가 필요합니다. 없으면 `run_all.sh`는 브라우저 단계를 건너뛰고 경고를 남깁니다.
- 스크린샷과 결과 PNG는 `web-tools/ai-upscaler-tests/artifacts/`에 남습니다.
- 픽스처 재생성: `python3 web-tools/ai-upscaler-tests/make_fixtures.py`, OG 이미지: `python3 web-tools/ai-upscaler-tests/make_og.py`
- 페이지 조각(`head.html`·`body.html`·`app.js`)을 고쳤을 때는 `sh web-tools/ai-upscaler-tests/build.sh` 로 `index.html`을 다시 합칩니다. (`index.html`을 직접 고쳐도 동작에는 문제없지만 조각과 달라집니다.)

### 최근 검증 결과 (2026-12-16)

- Node 검증: `NODE PASS 244 / FAIL 0`
- 정적 검증: `STATIC PASS 128 / FAIL 0`
- CDN 검증: `CDN CHECK 10 / 10 OK` — tf.js·모델 model.json·가중치 shard 를 jsDelivr·unpkg 양쪽에서 HTTP 200 + CORS `*` (`cdn-report.json`)
- 실제 브라우저 검증: `BROWSER PASS 51 / FAIL 0` (모바일 390×844 · 데스크톱 1280×900)
  - AI 2배(120×80 → 240×160, 모바일 타일 2개): 진행 라벨 `타일 1 / 2` → `타일 2 / 2`, 이음새 점프 없음, AI 결과가 Lanczos 결과와 다름
  - AI 4배(8×8 → 32×32, x4 모델), 투명 PNG 알파 유지, 취소, CDN 차단 시 고속 폴백, 다운로드 파일명·PNG 매직, 돋보기·나란히 비교, 1500px 4배 경고, 데스크톱 레이아웃

## 배포

GitHub Pages 저장소 `yunhaer/ai-upscaler`의 루트에 이 폴더의 파일 6개를 올리고 `Settings → Pages → Branch main / (root)`를 켜면 됩니다.
`canonical`, `og:url`, `og:image`, `sitemap.xml`, `robots.txt` 모두 `https://yunhaer.github.io/ai-upscaler/` 기준으로 맞춰져 있습니다.

- 배포 상태: **2026-12-16 배포 완료** — `main` / `/ (root)`, Enforce HTTPS 켜짐.
  `/`·`/privacy.html`·`/robots.txt`·`/sitemap.xml`·`/og-image.png` 모두 HTTP 200(라이브 응답이 이 폴더 원본과 바이트 단위로 동일).
- 라이브 브라우저 검증(2026-12-16, Windows Chrome + 실제 픽스처): AI 2배 `photo.png` 120×80 → 240×160(결과가 로컬 헤드리스 AI 결과와 99.97% 동일 픽셀), AI 4배 `alpha.png` 32×32 → 128×128(알파 유지),
  `big.png` 420×300 → 840×600은 160px 타일 6개로 나눠 처리되며 `타일 2 / 6` 진행률·취소 버튼이 실제로 표시됨. 비교 슬라이더·나란히 보기·2배 돋보기 정상.
  페이지가 요청한 외부 자원은 jsDelivr의 tf.js·모델 3건뿐이며 사진 데이터 요청은 0건. 스크린샷과 산출물은 `../ai-upscaler-live-2026-12-16/`에 있습니다.

## 주의

- AI 업스케일은 없는 디테일을 추정해 채우는 기술입니다. 글자·문서처럼 정확성이 중요한 이미지는 결과를 원본과 꼭 대조하세요(페이지에도 안내 문구 있음).
- AI 정밀 복원은 WebGL이 필요합니다. 없으면 초고속 모드로 자동 전환됩니다.
- 첫 실행 다운로드 용량은 약 2.4MB(비압축 기준, gzip 전송 약 1.1MB)이며, 이후에는 브라우저 HTTP 캐시를 사용합니다.
- 광고는 아직 넣지 않았고 자리(`class="ad-slot"`) 3곳만 마련해 두었습니다. AdSense 코드를 넣을 때 privacy.html의 "도입 예정" 문구를 함께 갱신하세요.
