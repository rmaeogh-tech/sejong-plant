# (주)세종플랜트 홈페이지 인수인계서 (Claude Desktop용)

> 작성일: 2026-12-16 · 최종 갱신: 2026-12-19
> 인수인계 주체: 피클(Pickle) → **Claude Desktop**
> 대상 사이트: **https://sejongplant.kr/**

---

## 1. 한눈에 보는 현재 상태

- **GitHub 저장소**: `https://github.com/rmaeogh-tech/sejong-plant` (계정: `@rmaeogh-tech`, 브랜치: `main` 루트에서 GitHub Pages 서빙)
- **도메인 / DNS**: 가비아(`gabia.com`, 아이디 `sejongplant`)에서 `sejongplant.kr` 3년 등록(2026-12-15 ~ 2029-12-15). 가비아 네임서버 + GitHub Pages A/CNAME 레코드 + Let's Encrypt HTTPS 적용 완료.
- **아임웹**: 초기 가입 후 해지·카드 삭제·도메인 연결 해제 완료(과금 0원).
- **검색 등록**: 구글 서치 콘솔 & 네이버 서치어드바이저 소유확인, `robots.txt`, `sitemap.xml` 제출 완료 (`lastmod: 2026-12-18`).
- **현재 라이브 버전 (`v2-corporate`, 2026-12-19 개편 반영)**: 2026-12-18 모바일 가독성 개선 + 시공사진 36컷 확충 + 2026-12-19 진행 절차·PC 디자인 개편 + 2026-12-19 모바일 정리(가로 넘침 제거·갤러리 12장씩)
  - **2026-12-19 모바일 정리(커밋 `4f08c7a`)**: 390px에서 가로 넘침(`scrollWidth 419px`)을 만들던 헤더 우측(`.sj-hd-right`, 우측 404px)과 유지보수 2열 항목(`.sj-mi`, 우측 419px)을 정리해 **`scrollWidth <= 390`**(390px 프레임 실측 `scrollWidth = clientWidth = 375`, 넘침 요소 0)으로 맞춤. 모바일(720px 이하) 유지보수 12항목은 1열(`minmax(0,1fr)`)로 펼쳐 글자 폭 확보, 480px 이하 헤더는 로고 134px·`.sj-hd-in` gap 10px·`.sj-hd-right` gap 8px·`.sj-langs` gap 0·`.sj-lang-btn` 좌우 패딩 4px·`.sj-menu-btn` 38px로 한 줄 수납. 갤러리 **더 보기**는 모바일·PC 모두 **12장씩**(`pageSize()`가 항상 12 반환 → `12 / 36` → `24 / 36` → `36 / 36`). PC(1440)·태블릿(768)·DE 최장 문구에서도 넘침 0 확인
  - **2026-12-19 진행 절차·PC 화려한 개편**: `진행 절차`를 딥 네이비 그라데이션 카드(`#173a64`→`#0f2744`→`#0b1f38`)로 전환 — 상단 블루 포인트 라인, 배경 대형 숫자 워터마크(`01`~`05`), 5단계 인라인 SVG 원형 배지(상담·설계·제작·시공·시운전), PC 5열 연결 화살표+호버 엘리베이션(`translateY(-8px)`)과 글로우, 태블릿 3+2 중앙 정렬, 모바일(720px 이하) 1열 세로 타임라인·수직 연결선, 5개 카드 스태거 스크롤 등장(`.sj-rv` + `transition-delay`, 등장 후 지연값 자동 제거로 호버 반응 유지). `우리의 원칙`은 소프트 블루 그라데이션 카드·좌측 두꺼운 블루 액센트 바·배지형 라벨·점선 구분선으로 정비. PC(960px 이상) 주요사업·핵심지표·유지보수·면허/인증 패널에 상단 액센트 바 확장·호버 엘리베이션·하이라이트 추가. 5개국어 232키·기존 기능 전부 보존
  - 대기업 스타일 100vh 풀스크린 영상 히어로 + 스크롤 등장 모션 + 여백 중심 레이아웃
  - 히어로 배경 무음 루프 영상 `assets/hero-plant.mp4` (7.33초, 2.85MB)
  - 3대 핵심 사업 분야: 플랜트사업(공장 설비 전경) · 기계설비사업(대형 터보 송풍기) · 환경오염방지사업(스크러버 2기)
  - 대기·수질 12대 유지보수 역량
  - 43개 대표 고객사 5개 산업군 **로고 타일**(2026-12-17 커밋 `6e0ae90`부터 로고 항상 컬러·이름 진하게·좌측 컬러 바 상시 표시)
  - 등록특허 **11건** (2025년 `10-2816395` 보강 기능을 갖는 스파이럴 형상의 집진 덕트 포함, 리스트 최상단)
  - 문의·회사정보에 **공장 주소 2곳** — 성주공장(경북 성주군 성주읍 성산9길 116-2) · 구지공장(대구광역시 달성군 구지면 달성2차동3로 17)
  - 회사소개 사진: 하수처리장 전경 항공사진(`assets/15-env-wwtp-aerial.webp`, Wikimedia Commons · Nick Allen, CC BY-SA 4.0 — 캡션 5개국어에 출처 표기)
  - **현장 시공 갤러리 36컷** (`assets/01~12` 기존 12컷 + `assets/16~39` 밴드 `_scan`·`_alternatives`에서 새로 선별·WebP 최적화한 24컷). 분류 필터 5종(전체 · 플랜트·운송 · 환경설비 · 기계설비·덕트 · 현장 시공) + **더 보기** 버튼(모바일·PC 모두 12컷 단위), 전 이미지 `loading="lazy"`, 컷별 5개국어 캡션
  - **모바일 가독성 (720px 이하, 390px 기준)**: 본문 17px · 섹션 제목 30px · 히어로 제목 36px · 버튼 16px · 배지·라벨 13~14px. **고객사 박스 2열**(`1fr 1fr`)에 카드 최소높이 124px·이름 16.5px 굵게·모노그램 배지 46px·로고 최대 42px. 380px 이하에서는 고객사 1열.
  - **5개 국어(KR · EN · 中文 · FR · DE)** 완벽 지원 (**232키** 일치, 2026-12-18 갤러리 캡션·필터 42키 추가)

---

## 2. 절대 건드리면 안 되는 규칙 (금세현 상무님 확정 사항)

1. **매출액 수치·문구 금지**: 해외 ODA 수주용 홈페이지이므로 `176억`, `101억` 등 매출 수치를 넣지 마세요. (KPI 2번째 칸은 `43 주요 고객사`)
2. **전화번호(`tel:` 링크) 금지**: 견적 문의는 회사 메일(`sejong2008@daum.net`) 단독으로 받습니다.
3. **검색엔진 소유확인 메타 태그 보존** (`<head>` 내부):
   - `<meta name="google-site-verification" content="zKRk99GEYcIvEQxvyuNwkSvTzxX4GtNNUeciKEGT-HQ" />`
   - `<meta name="naver-site-verification" content="e3f3096d218a4ecc718ae33ad9e331cc23ce7994" />`
4. **5개 국어(KR·EN·中文·FR·DE) 동시 유지**: 한국어 문구를 추가·수정할 때는 나머지 4개 언어도 반드시 같이 반영해 키 개수를 맞추세요. (`validate.py`가 키 불일치·미사용 키를 검출)
5. **가짜 고객사 로고 금지**: 공식 CI가 없는 고객사는 임의로 로고를 그리지 말고 기존 `sj-nc--mono` 이니셜 배지 스타일을 유지하세요. 공식 로고 파일을 새로 받으면 `assets/clients/`에 넣고 해당 카드만 교체하면 됩니다.
6. **외부 핫링크 금지**: 모든 사진·영상·로고는 저장소 내 `./assets/...` 상대경로로만 연결하세요.
7. **모바일 가독성 기준 유지(2026-12-18 확정)**: 720px 이하에서 고객사 박스는 2열, 고객사명 16.5px 이상, 본문 17px 수준을 유지하세요. 글자를 다시 작게 줄이지 마세요. (2026-12-19: 720px 이하 유지보수 12항목은 1열 `.sj-maint-grid`, 480px 이하 헤더는 로고 134px·간격 축소로 한 줄 수납 — 이 상태를 깨지 마세요)
8. **갤러리 사진 추가 규칙**: 새 사진은 가로 1280px 이하 WebP(품질 80, 장당 50~280KB)로 `assets/`에 넣고, `<figure class="sj-gal-it sj-rv" data-cat="env|mech|plant|site">` + `<figcaption data-i18n="gNN">` 형식으로 추가하며 `gNN` 키를 5개국어에 모두 넣으세요. 사진이 40장을 넘으면 '더 보기' 단위(모바일·PC 모두 12장)가 그대로 동작합니다.

---

## 3. 버전 히스토리 및 롤백 방법

임원진 선호에 따라 **직전 클래식 버전(`v1-classic`)**과 **현재 대기업 스타일(`v2-corporate`)**을 Git 태그로 이중 보존해 두었습니다.

| 태그 | 커밋 | 특징 |
|---|---|---|
| `v2-corporate` (현재) | 최신 문서 커밋 (index.html은 `9831e24`) | 대기업 스타일 리뉴얼 + 영상 히어로 + 사업분야 실사 + 고객사 43곳 로고 타일 + 특허 11건 + 공장 주소 2곳 + **모바일 가독성 개선·시공사진 36컷** |
| `v1-classic` (직전) | `f35ce36` | 아이콘 일러스트 히어로 + 클래식 카드형 + 매출액 제거 완료본(5개국어 180키) |

- **2026-12-18 이전 상태(36컷 확충 직전, index.html `6e0ae90`)로 되돌리기**:
  ```bash
  git checkout 6e0ae90 -- index.html && git commit -am "rollback: 2026-12-18 이전" && git push origin main
  ```
- **`v1-classic`으로 30초 되돌리기**:
  ```bash
  git checkout v1-classic -- index.html
  git commit -am "rollback: v1-classic"
  git push origin main
  ```
- **다시 `v2-corporate`로 복구**:
  ```bash
  git checkout v2-corporate -- index.html
  git commit -am "restore: v2-corporate"
  git push origin main
  ```

### 2026-12-18 변경 커밋

| 커밋 | 내용 |
|---|---|
| `6e0ae90` | (2026-12-17, Claude Desktop) 회사소개 사진 하수처리장 전경으로 교체, 고객사 카드 항상 선명, 모바일 글자 1차 확대 |
| `55467de` | **모바일 가독성 개선 + 시공사진 36컷 확충**: 모바일 글자·고객사 카드 확대, 갤러리 필터·더 보기·lazy, `assets/16~39` WebP 24장 추가, 5개국어 42키 추가(190→232) |
| `9831e24` | 갤러리 분류 필터에서 다른 분류 사진이 숨겨지지 않던 버그 수정, 회사소개 사진 높이 `auto`(비율 유지) 보정 |

### 2026-12-19 변경 커밋

| 커밋 | 내용 |
|---|---|
| `7743e69` | **진행 절차·PC 디자인 개편**: 다크 네이비 카드 5단계(워터마크 숫자·SVG 원형 배지·연결 화살표·모바일 세로 타임라인·스태거 등장), `우리의 원칙` 블루 그라데이션 카드, PC 주요사업/핵심지표/유지보수/인증 패널 호버 디테일. `validate.py` PASS(5개국어 232키 유지) |
| `4f08c7a` | **모바일 정리**: 유지보수 12항목 1열(`.sj-maint-grid`)·480px 이하 헤더 한 줄 수납으로 가로 넘침 제거(390px `scrollWidth 419` → 레이아웃 폭과 동일 0 넘침), 갤러리 **더 보기** 모바일도 12장씩(`pageSize()` 항상 12). `validate.py` PASS(232키 유지) |

---

## 4. 저장소 파일 구조

- `index.html` — 배포용 단일 HTML (인라인 CSS/JS + 5개국어 i18n JSON 포함)
- `assets/` — WebP 사진 **39장**
  - `01~12`: 기존 밴드 현장 사진 12컷 (운송·인양·설치)
  - `13-biz-plant-site-overview.webp`, `14-biz-mech-blower-fan.webp`: 사업분야 카드 전용
  - `15-env-wwtp-aerial.webp`: 회사소개 참고 사진(CC BY-SA 4.0, 출처 표기)
  - `16~39`: 2026-12-18 신규 24컷 — 밴드 `_scan`(post20241120_01~03, post20250408_02·03·13·14·15·20·25·26·32·33·35·38·39·41·42·45·48·49)과 `_alternatives`(alt-plant-hopper-crane-lift, alt-mech-duct-riser, alt-plant-scrubber-unit-site)에서 선별. 계측기 사진·인물 사진·흐린 사진·자재 단독 컷은 제외
  - `hero-plant.mp4`, `01-hero.jpg`, `logo-white.png`
- `assets/clients/` — 공식 고객사 로고 15종(SVG/PNG/WebP)
- `robots.txt`, `sitemap.xml` — 검색 크롤링 설정 (`lastmod: 2026-12-18`)
- `HANDOFF.md` — 이 인수인계 문서

---

## 5. PC에서 Claude Desktop 첫 연결 방법 (세현님 안내용)

1. PC 폴더(예: `C:\work\`)에서 터미널을 열고 저장소를 1번만 복제합니다:
   ```bash
   git clone https://github.com/rmaeogh-tech/sejong-plant.git
   ```
2. Claude Desktop에서 방금 받은 `sejong-plant` 폴더를 열어 주시고, 첫 메시지로 이렇게 말씀하시면 됩니다:
   > "이 폴더 안의 `HANDOFF.md`를 먼저 읽고 전체 맥락과 규칙을 파악한 뒤 대기해 줘."
3. 이후 수정 후 `git commit` & `git push origin main` 시 처음 1회만 GitHub 로그인/인증을 통과하시면 그다음부턴 바로 배포됩니다.
4. 참고: `(주)세종플랜트` 밴드(`band.us`) 현장 사진은 이미 `assets/`에 들어와 있으므로 클로드가 밴드에 따로 로그인할 필요가 없습니다. 새 현장 사진이 필요할 때는 피클에게 꺼내 달라고 하시면 됩니다.
5. 작업 스크립트: `homepage/_build/corporate-template.html`(템플릿) + `homepage/_build/i18n_source.json`(5개국어 232키) → `python3 homepage/_build/build_corporate.py homepage/_build/i18n_source.json deploy/sejongplant/index.html` 로 재빌드, `python3 homepage/_build/validate.py deploy/sejongplant/index.html` 로 검증(현재 PASS). 템플릿·i18n_source는 2026-12-19 모바일 정리(커밋 `4f08c7a`) 배포본과 동기화되어 있음.
