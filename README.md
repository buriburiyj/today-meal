# 오늘급식 (today-meal)

**우리 학교 급식·시간표·날씨를 한눈에, 매일 아침 메일로** — [오늘급식](https://today-meal.buriburiyejun.workers.dev/)

학교를 고르면 오늘·이번 주 급식과 시간표, 날씨·미세먼지·옷차림, 학원 일정, 디데이, 공부 기록을 한 화면에서 보여 주는 정적 웹앱입니다. 서버는 Cloudflare Worker인 [gitupsik-mail](https://github.com/buriburiyj/gitupsik-mail)이 맡습니다.

## 기능

- **급식** — NEIS 급식 API로 오늘·주간 식단 표시, 알레르기 성분 강조·내 알레르기 저장
- **시간표** — 학년·반을 고르면 오늘 수업과 주간 시간표 표시
- **날씨·미세먼지** — 현재 위치 기준 날씨, 기온별 옷차림 추천, particulate air quality 등급
- **학원 일정 · 디데이** — 요일별 학원 일정과 시험 디데이 관리
- **공부 기록** — 학습 항목·시간 기록, 순위
- **로그인 · 구독** — 이메일 링크로 로그인, 아침 메일 구독·해지
- **월간 달력** — `calendar.html`에서 한 달 급식·일정 보기

## 구조

```
today-meal/
├── index.html · style.css · script.js   # 메인 앱 (바닐라 JS)
├── calendar.html · calendar.js          # 월간 달력
├── manifest.json · icon*.png · icon.svg # PWA 매니페스트·아이콘
├── wrangler.jsonc                       # Cloudflare Workers Static Assets 설정
└── docs/ranking-plan.md                 # 순위 기능 계획
```

## 실행 · 배포

별도 빌드 없이 정적 파일을 그대로 올립니다.

```bash
npx wrangler deploy
```

API 주소는 `script.js`의 `WORKER_URL`에 있습니다. 로컬에서 열 때는 정적 서버(예: `python3 -m http.server`)를 쓰면 됩니다.
