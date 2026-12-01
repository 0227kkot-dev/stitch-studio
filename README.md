# Stitch Studio — Cross-Stitch Pattern Studio

서버 없이 브라우저에서 도는 **단일 HTML 파일** 십자수 도안 변환기입니다.
Etsy에서 십자수 도안(PDF)을 파는 셀러가 자기 작품 사진을 도안으로 바꿔 쓰는 용도입니다.

- 결과물: `index.html` (약 160 KB, 외부 라이브러리·CDN·폰트·이미지 요청 0건)
- 여는 법: 파일을 더블클릭하면 끝. 서버·설치·계정 필요 없음
- 배포: 이 파일 하나를 Gumroad 상품 파일로 올리거나, 정적 호스팅에 그대로 올리면 됩니다

---

## 기능 요약

| 단계 | 무료 | PRO ($19, 1회) |
|---|---|---|
| 업로드 / 샘플 3종 / 비율 크롭 | O | O |
| 도안 크기 | 80×80칸 | 200×200칸 |
| 실 색상 | 16색 | 48색 (DMC 489색 CIELAB 매칭) |
| Confetti 잔색 제거 (0~5칸) | O | O |
| X자 텍스처 / 기호 도안 / 원본 비교 보기 | O | O |
| 칸 단위 수동 편집(브러시·지우개·스포이드) + 되돌리기 | O | O |
| JSON 프로젝트 저장/불러오기, 자동 임시저장 | O | O |
| PNG 내보내기 | 워터마크(PREVIEW) | 워터마크 없음, 2400px급 |
| 인쇄용 PDF | — | O |
| Etsy 리스팅 이미지 2종 (2000px) | — | O |

### PRO 해제
- 앱 안의 **Unlock PRO** → 코드 입력란에 `STITCH-PRO-26` (공백·대소문자 무관)
- 해제 상태는 `localStorage`에만 저장됩니다 (브라우저를 지우면 다시 잠깁니다)

### Gumroad 주소 바꾸기
`parts/js/08_ui.js`의 아래 상수만 실제 상품 URL로 바꾸고 `python3 build.py`로 다시 빌드하면 됩니다.

```js
var GUMROAD_URL = 'https://kkotthreads.gumroad.com/l/cross-stitch-studio';   /* 실제 Gumroad 상품 URL */
var UNLOCK_CODE = 'STITCH-PRO-26';                             /* ← 라이선스 코드 체계에 맞게 */
```

---

## PDF 구성

1. **표지** — 완성 목업 이미지 + `Digital Pattern Preview` 명시, 도안 크기·실 수·원단 크기·페이지 수
2. **DMC 실 리스트** — Symbol | Swatch | DMC # | Thread name | Stitches | Est. Length(m) | Est. Skeins
   (2가닥, 20% 여유분, 8m 타래 기준 계산식 명시)
3. **전체 지도** — 40×40 구역선과 `R1-C1` 라벨
4. **분할 도안** — 40×40칸 단위, 2칸 오버랩 회색 음영, 10칸 굵은 선, 열/행 번호, 실제 구역은 점선 테두리

기호는 16가지 도형 × 3가지 먹농도(테두리/채움/점) = **48종 벡터 도형**이라
흑백 인쇄에서도 서로 구분됩니다. 화면과 PDF가 같은 벡터 정의를 씁니다.

## Etsy 리스팅 이미지 2종

1. **완성 목업** — 나무 후프에 수놓은 모습 + `Digital Pattern Preview` 라벨
2. **상세 카드** — 도안 크기 / 실 수 / 원단 / 완성 크기 + 48색 스와치 + 14·16·18ct별 완성 크기 표

앱 안내 문구대로 **첫 메인 이미지는 실제로 수놓은 사진**을 쓰고, 이 2장은 보조 이미지로 쓰는 것이 안전합니다.

---

## 파일 구조

```
projects/stitch-studio/
  index.html          ← 납품 파일 (단일 HTML)
  build.py            ← parts/ 를 index.html 로 합치는 빌드 스크립트
  parts/
    style.css
    body.html
    js/01_palette.js  ← DMC 489색 (RGB/이름)
    js/02_symbols.js  ← 기호 48종 벡터 정의
    js/03_util.js     ← 색공간·ΔE2000·PRNG
    js/04_samples.js  ← 내장 샘플 3종(캔버스로 그림)
    js/05_engine.js   ← k-means → DMC 매칭 → confetti 병합
    js/06_render.js   ← X자 텍스처·기호 차트·목업·카드 렌더러
    js/07_pdf.js      ← PDF 생성기 (직접 구현, Flate 압축)
    js/08_ui.js       ← 상태·이벤트·내보내기
  test/               ← Playwright 검수 스크립트 3종 + 부가 점검
  dmc-floss.json      ← 팔레트 원본 데이터 (craft-color-codes, CC BY 4.0)
```

빌드: `python3 build.py`

## 검수

`test/round1.py` (무료 경로), `test/round2.py` (PRO 경로), `test/round3.py` (모바일·정책 점검) 세 개를
Playwright(Chromium)로 돌립니다. 결과 JSON은 `test/out/*-report.json`에 남습니다.

- 1차 52개 / 2차 37개 / 3차 29개 항목 통과
- 색 재현 품질: 원본 대비 셀 평균 ΔE2000 **2.4~4.8** (16색 기준)
- 콘솔 에러 0건, 외부 네트워크 요청 0건, 개인정보(이름·연락처·지역) 0건

## 고지

DMC is a trademark of its respective owner. Independently developed, not affiliated with or endorsed by DMC.
Colors on screen may differ from actual thread. Pattern Keeper compatibility is not guaranteed.
