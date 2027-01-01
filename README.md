# LinkGuard

피싱·악성 링크를 클릭하기 전에 검사하는 웹 보안 서비스입니다.

의심스러운 URL을 입력하면 외부 평판 데이터베이스 대조, URL 구조 휴리스틱 분석, AI 위험 판단, 커뮤니티 신고 신호를 종합해 **안전·주의·위험** 판정과 위험 점수, 판단 근거, 권장 행동을 제시합니다. 단순히 위험 여부만 알려주는 것이 아니라, 왜 위험한지를 근거로 보여줘 사용자가 스스로 판단할 수 있게 설계했습니다.

> 가천대학교 스마트보안학과, 코딩 동아리 Plaf 데모에서 완성도상을 수상한 1인 개발 프로젝트입니다.

## 주요 기능

- **URL 위험도 분석** — 위험 점수, 판정, 근거 목록, 권장 행동을 한 화면에 제시
- **외부 평판 조회** — VirusTotal, Google Safe Browsing, OpenPhish 피드와 대조
- **브랜드 사칭 탐지** — 네이버·카카오·쿠팡·은행·정부기관 등 공식 도메인과 비교해 사칭 여부 판별
- **리디렉션 추적** — 단축 URL과 외부 리디렉션 파라미터의 최종 목적지 확인
- **사이트 미리보기** — Playwright로 대상 페이지를 격리 캡처해 직접 접속하지 않고 화면 확인
- **커뮤니티 신고** — 악성 링크 신고를 접수하고, 관리자 확인을 거친 신고를 판정에 반영
- **분석 기록·보안 교육** — 과거 분석 결과 조회와 피싱 예방 교육 콘텐츠 제공
- **회원·요금제** — 로그인, 분석 크레딧, 지갑, 구독 플랜 관리

## 판정 방식

여러 신호를 단계적으로 합성해 최종 판정을 만듭니다.

1. **평판 데이터베이스 대조** — VirusTotal 엔진 탐지 결과, Google Safe Browsing 위협 일치, OpenPhish 피싱 피드 일치 여부
2. **URL 구조 휴리스틱 분석** — 브랜드 사칭, 단축 URL, 의심 TLD, IP 주소 직접 사용, 퓨니코드 위장, `@` 문자 위장, HTTPS 미사용, 위험 파일 확장자, 피싱 키워드 등을 항목별 가중치로 점수화
3. **AI 위험 판단** — 수집한 근거를 바탕으로 위험도를 종합 설명
4. **커뮤니티 신고 신호** — 미확인 신고는 낮은 가중치로, 관리자 확인 신고는 강하게 반영

평판 DB에 없다고 안전한 것은 아니므로, 평판 조회 결과와 로컬 휴리스틱 분석을 함께 사용합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프론트엔드 | React 19, React Router, Vite |
| 백엔드 | Node.js, Cloudflare Pages Functions |
| 데이터베이스 | Cloudflare D1 (마이그레이션으로 스키마 관리) |
| 스크린샷 | Playwright 전용 캡처 서비스, Cloudflare R2/S3 호환 저장소 |
| 배포 | Render (Docker), Cloudflare Pages |
| 테스트 | Node 내장 테스트 러너 |

## 아키텍처

```text
사용자 브라우저
  └─ React 앱 (src/)
       └─ 분석 API (/api/analyze-url)
            ├─ 평판 조회: VirusTotal · Google Safe Browsing · OpenPhish
            ├─ URL 휴리스틱 분석 (src/lib/linkRiskAnalyzer.js)
            ├─ AI 위험 판단
            ├─ 커뮤니티 신고 조회 (D1)
            └─ 스크린샷 캡처 서비스 (Playwright, 별도 컨테이너)
                 └─ R2/S3 호환 저장소에 PNG 저장
```

스크린샷 캡처는 악성 페이지에 직접 접속하는 위험한 작업이므로, 메인 앱과 분리된 전용 서비스에서 토큰 인증을 거쳐 수행합니다.

## 보안 설계

- **SSRF 방지** — 내부 주소와 로컬호스트로의 접근을 차단해, 분석 대상 URL이 서버 내부망을 찌르지 못하게 함
- **비밀값 분리** — API 키와 토큰은 코드에 넣지 않고 환경변수로 주입 (`.env.example` 참고)
- **캡처 서비스 격리** — Playwright 캡처를 별도 컨테이너로 분리하고 서비스 간 토큰 인증 적용
- **개인정보 보호** — VirusTotal 제출은 기본 비활성화. 개인정보가 포함된 URL이 외부로 전송되지 않도록 설정으로 제어

## 실행 방법

```powershell
npm.cmd install
npm.cmd run dev
```

개발 서버는 기본적으로 `http://127.0.0.1:5173/`에서 실행되며, 같은 포트에서 `/api/analyze-url`도 제공합니다. 5173 포트가 사용 중이면 다음 빈 포트를 자동으로 사용합니다.

평판 DB는 기본값으로 OpenPhish 공개 피드를 사용합니다. 환경변수를 설정하면 VirusTotal과 Google Safe Browsing 조회가 추가됩니다.

```powershell
VIRUSTOTAL_API_KEY=<your-key>
GOOGLE_SAFE_BROWSING_API_KEY=<your-key>
OPENPHISH_FEED_URL=https://openphish.com/feed.txt
```

## 테스트

```powershell
npm.cmd test
```

분석 엔진, 판정 합성, 인증, 커뮤니티 신고, 스크린샷 안전성 등을 다루는 테스트가 `test/`에 있습니다.

## 배포

두 가지 배포 경로를 지원합니다.

- **Render (Docker)** — `render.yaml` 블루프린트로 메인 웹앱과 스크린샷 캡처 서비스를 별도 컨테이너로 배포. 비밀 환경변수는 Render 대시보드에서 입력합니다.
- **Cloudflare Pages** — `npm run deploy:cloudflare`로 Pages와 Functions, D1 마이그레이션을 배포합니다. 자세한 내용은 [CLOUDFLARE.md](CLOUDFLARE.md)를 참고하세요.

스크린샷은 운영 환경에서 Cloudflare R2 또는 AWS S3에 저장할 수 있습니다 (`SCREENSHOT_STORAGE_DRIVER=s3`). 공개 URL이 없으면 24시간짜리 presigned URL을 반환합니다.

## 프로젝트 구조

```text
src/
  pages/       홈, 분석 결과, 보안 교육, 분석 기록, 요금제 등 화면
  components/  공통 레이아웃, 점수 링, 상태 배지 등 UI 컴포넌트
  lib/         URL 위험도 분석 엔진, 판정 합성, API 클라이언트
  cloudflare/  Cloudflare Functions용 API 구현
  server/      로컬 인증·신고 DB, 스크린샷 서비스, URL 안전 검사
functions/     Cloudflare Pages Functions 엔드포인트
migrations/    D1 데이터베이스 마이그레이션
server.mjs     정적 파일 제공과 분석 API를 담당하는 Node 서버
screenshot-server.mjs  Playwright 스크린샷 캡처 전용 서버
test/          자동화 테스트
```

## 한계와 향후 계획

- 평판 DB에 등록되지 않은 신규 피싱 사이트는 휴리스틱과 AI 판단에 의존하므로 오탐·미탐 가능성이 있습니다.
- 브랜드 사칭 탐지 대상과 피싱 키워드는 목록 기반이라, 지속적인 갱신이 필요합니다.
- 향후 브라우저 확장 형태로 확장해, 링크를 클릭하기 전에 자동으로 경고하는 방식을 검토하고 있습니다.
