# (주)세종플랜트 홈페이지 인수인계서 (Claude Desktop용)

> 작성일: 2026-12-16
> 인수인계 주체: 피클(Pickle) → **Claude Desktop**
> 대상 사이트: **https://sejongplant.kr/**

---

## 1. 한눈에 보는 현재 상태

- **GitHub 저장소**: `https://github.com/rmaeogh-tech/sejong-plant` (계정: `@rmaeogh-tech`, 브랜치: `main` 루트에서 GitHub Pages 서빙)
- **도메인 / DNS**: 가비아(`gabia.com`, 아이디 `sejongplant`)에서 `sejongplant.kr` 3년 등록(2026-12-15 ~ 2029-12-15). 가비아 네임서버 + GitHub Pages A/CNAME 레코드 + Let's Encrypt HTTPS 적용 완료.
- **아임웹**: 초기 가입 후 해지·카드 삭제·도메인 연결 해제 완료(과금 0원).
- **검색 등록**: 구글 서치 콘솔 & 네이버 서치어드바이저 소유확인, `robots.txt`, `sitemap.xml` 제출 완료.
- **현재 라이브 버전 (`v2-corporate`, 커밋 `9bb75d1`)**:
  - 대기업 스타일 100vh 풀스크린 영상 히어로 + 스크롤 등장 모션 + 여백 중심 레이아웃
  - 히어로 배경 무음 루프 영상 `assets/hero-plant.mp4` (7.33초, 2.85MB)
  - 3대 핵심 사업 분야: 플랜트사업(공장 설비 전경) · 기계설비사업(대형 터보 송풍기) · 환경오염방지사업(스크러버 2기)
  - 대기·수질 12대 유지보수 역량
  - 43개 대표 고객사 5개 산업군 **로고 타일**(공식 로고 15곳 은은한 그라데이션 워터마크 + 호버 시 컬러, 미보유 28곳 산업군 컬러 2글자 이니셜 배지 — TSP는 `TS` 배지)
  - 등록특허 **11건** (2025년 `10-2816395` 보강 기능을 갖는 스파이럴 형상의 집진 덕트 포함, 리스트 최상단)
  - 문의·회사정보에 **공장 주소 2곳** — 성주공장(경북 성주군 성주읍 성산9길 116-2) · 구지공장(대구광역시 달성군 구지면 달성2차동3로 17)
  - 현장 시공 갤러리 6컷
  - **5개 국어(KR · EN · 中文 · FR · DE)** 완벽 지원 (190키 일치)

---

## 2. 절대 건드리면 안 되는 규칙 (금세현 상무님 확정 사항)

1. **매출액 수치·문구 금지**: 해외 ODA 수주용 홈페이지이므로 `176억`, `101억` 등 매출 수치를 넣지 마세요. (KPI 2번째 칸은 `43 주요 고객사`)
2. **전화번호(`tel:` 링크) 금지**: 견적 문의는 회사 메일(`sejong2008@daum.net`) 단독으로 받습니다.
3. **검색엔진 소유확인 메타 태그 보존** (`<head>` 내부):
   - `<meta name="google-site-verification" content="zKRk99GEYcIvEQxvyuNwkSvTzxX4GtNNUeciKEGT-HQ" />`
   - `<meta name="naver-site-verification" content="e3f3096d218a4ecc718ae33ad9e331cc23ce7994" />`
4. **5개 국어(KR·EN·中文·FR·DE) 동시 유지**: 한국어 문구를 추가·수정할 때는 나머지 4개 언어도 반드시 같이 반영해 키 개수를 맞추세요.
5. **가짜 고객사 로고 금지**: 공식 CI가 없는 고객사는 임의로 로고를 그리지 말고 기존 `sj-nc--mono` 이니셜 배지 스타일을 유지하세요. 공식 로고 파일을 새로 받으면 `assets/clients/`에 넣고 해당 카드만 교체하면 됩니다.
6. **외부 핫링크 금지**: 모든 사진·영상·로고는 저장소 내 `./assets/...` 상대경로로만 연결하세요.

---

## 3. 버전 히스토리 및 롤백 방법

임원진 선호에 따라 **직전 클래식 버전(`v1-classic`)**과 **현재 대기업 스타일(`v2-corporate`)**을 Git 태그로 이중 보존해 두었습니다.

| 태그 | 커밋 | 특징 |
|---|---|---|
| `v2-corporate` (현재) | `9bb75d1` | 대기업 스타일 리뉴얼 + 영상 히어로 + 사업분야 실사 + 고객사 43곳 로고 타일 + 특허 11건 + 공장 주소 2곳 |
| `v1-classic` (직전) | `f35ce36` | 아이콘 일러스트 히어로 + 클래식 카드형 + 매출액 제거 완료본(5개국어 180키) |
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

---

## 4. 저장소 파일 구조

- `index.html` — 배포용 단일 HTML (인라인 CSS/JS + 5개국어 i18n JSON 포함)
- `assets/` — 밴드 현장 사진 WebP 12장 + 사업분야 전용 2장(`13-biz-plant-site-overview.webp`, `14-biz-mech-blower-fan.webp`) + `01-hero.jpg` + `hero-plant.mp4` + `logo-white.png`
- `assets/clients/` — 공식 고객사 로고 15종(SVG/PNG/WebP)
- `robots.txt`, `sitemap.xml` — 검색 크롤링 설정 (`lastmod: 2026-12-16`)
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
