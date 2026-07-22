# 도구 목록 & browsermcp 전용 규칙 (참조)

> SKILL.md 절대 규칙 12의 상세 근거. 실제로 도구를 쓰는 단계에 도달했을 때 이 파일을 읽는다.
> 이 표의 접근 방법은 **2026-07-21 이 세션에서 browsermcp로 직접 실측 확인**한 내용이다. chrome-devtools MCP로 접근하면 이 표와 다른(더 나쁜) 결과가 나오므로 절대 chrome-devtools MCP를 쓰지 않는다.

---

## 왜 browsermcp만 쓰는가 (핵심 발견)

이 세션에서 서브 에이전트들이 Crunchbase·SpyFu·G2·AlternativeTo·Capterra를 **chrome-devtools MCP**로 조사했을 때는 전부 "완전 차단"(캡차·anti-scraping 리다이렉트)으로 결론 났다. 하지만 같은 도구를 이 프로젝트의 `.mcp.json`에 연결된 **browsermcp**로 재조사하자 대부분 차단 없이 정상 작동했다. 두 도구의 차이(퍼시스턴트 실제 크롬 프로필 vs 매번 새로 뜨는 격리된 CDP 세션)가 봇 탐지 결과를 갈랐다.

**결론: 이 스킬의 모든 브라우저 작업은 browsermcp로만 한다. chrome-devtools MCP나 다른 브라우저 자동화 도구로 대체하지 않는다.**

---

## 도구별 접근 방법 (실측 결과)

| 도구 | 용도 | 접근 방법 | 실측 결과 |
|------|------|---------|---------|
| **Google Trends** | 검색 관심도 추세(Step 5) | browsermcp 필수 + **screenshot**(snapshot 불가, JS 렌더링) | curl/WebFetch는 즉시 HTTP 429. browsermcp + 구글 로그인 세션이면 차단 없이 정상 로드. 절대 검색량 아닌 상대 지수(0~100). 롱테일 문구는 데이터 희소·잡음 가능 |
| **Crunchbase** | 인접시장 투자(Step 3), 경쟁사 펀딩(Step 4-나) | browsermcp, **로그인 불필요** | 회사 프로필 정상 로드. Growth/Heat Score·펀딩 라운드 수·리드투자자·투자자 수·경쟁사명(FAQ)까지 보임. 정확한 $금액·날짜·설립일은 흐림 처리(Pro 전용) → "미측정(Pro 전용)" 표기. `news.crunchbase.com`(기사)은 완전 무료지만 대형 트렌드 위주만 다룸 |
| **SpyFu** | 경쟁사 광고비 추세(Step 4-나) | browsermcp, **로그인 불필요** | 도메인 개요 페이지 완전 정상 로드. Est. Monthly PPC Clicks·Ad Budget·유기/유료 경쟁사·CPC까지 무료로 보임. curl은 빈 SPA 껍데기만 반환 |
| **G2.com** | 유료 리뷰 수(Step 3), 경쟁 비교(Step 4-가) | browsermcp, **세션당 1회 사람이 캡차 통과 필요** | DataDome 슬라이더 캡차가 뜸 → **절대 스스로 풀지 말고(규칙 14)** 사용자에게 통과 요청(규칙 2·7·14). **한 번 풀면 이후 같은 세션의 모든 제품 페이지가 캡차 없이 열림**(실측: Slack→Notion 확인) |
| **AlternativeTo.net** | 경쟁 제품 목록(Step 4-가) | browsermcp 또는 WebFetch 둘 다 가능 | browsermcp로 차단 없이 정상 로드 확인. curl은 Cloudflare 403 |
| **Capterra** | 리뷰·가격·경쟁 비교(Step 4-가) | browsermcp, **단 사이트 내 검색(`/search`)은 절대 금지** | 제품 URL을 알면(WebSearch로 먼저 확보) browsermcp로 정상 로드. `/search`를 자동화로 건드리면 **세션 전체가 도메인 차원에서 하드 블록**(robots.txt에도 `Disallow: /search` 명시) |
| **Product Hunt** | 최근 출시 확인(Step 4-가) | WebFetch 우선(안정적) → browsermcp는 요청별 간헐적 차단(재현성 낮음) | curl은 항상 403. WebFetch가 가장 안정적 |
| **AppSumo** | 가격·Q&A 신호(Step 3) | WebFetch/curl (완전 정적, 로그인 불필요) | Next.js `__NEXT_DATA__`에 실데이터 포함, curl만으로 가격·리뷰·Q&A 전부 확인됨. 차단 없음 |
| GitHub API / Docker Hub / npm / pypistats | OSS 경쟁자 확인(Step 4, 경쟁자가 OSS일 때만) | 공개 API 직접(curl) | 완전 무료, 차단 없음 |

---

## ❌ 죽은·막힌 도구 워치리스트

> 이 스킬이 실제로 쓰는 8개 도구 중 2026-07-21 기준 완전히 죽거나 영구 차단된 곳은 없다(G2·Capterra는 캡차/검색제한이 있을 뿐 우회 가능). 아래는 향후 도구 추가 시 확인 절차를 남겨두는 빈 표다 — 새로운 도구가 죽거나 막힌 것으로 확인되면 여기 추가한다.

| 소스 | 상태 | 확인일 |
|---|---|---|
| (해당 없음) | — | — |

---

## 세션 내 운영 규칙

0. **Browser MCP 탭은 항상 포그라운드에 있어야 한다.** Browser MCP와 연결된 브라우저 창이 다른 창 뒤로 숨으면(백그라운드) 클릭 등 동작에서 타임아웃 오류가 빈번히 발생한다. 이런 타임아웃이 반복되면 사이트 차단이 아니라 창이 백그라운드에 있을 가능성을 먼저 의심하고, 사용자에게 브라우저 창을 포그라운드로 유지해달라고 요청한다.
1. **브라우저 작업은 파이프라인 전체에서 순차로만.** 여러 아이디어를 동시에 검증 중이어도, 브라우저 도구를 쓰는 서브 에이전트를 동시에 여러 개 띄우지 않는다 — 탭이 서로 간섭해 결과가 오염된다(실측: 서로 다른 조사가 동시에 브라우저를 열자 페이지 ID가 예측 불가하게 바뀜).
2. **G2 캡차는 파이프라인 초반에 한 번만 처리한다.** 여러 경쟁사를 조회할 계획이면, 첫 G2 접근 시점에 **절대 스스로 풀려고 시도하지 않고(규칙 14, NON-NEGOTIABLE)** 사용자에게 캡차 통과를 요청하고, 이후로는 재요청 없이 진행한다.
3. **Capterra 검색창은 어떤 이유로도 자동화로 건드리지 않는다.** 정확한 제품 URL이 필요하면 WebSearch로 `"capterra [제품명]"` 검색해 URL을 얻는다.
4. **Crunchbase·SpyFu 다중 도메인 조회 시 자연스러운 간격을 둔다.** 짧은 시간에 연속 조회하면 anti-scraping 위험이 있다(SpyFu는 URL 이름 자체가 "pretty-please-slow-the-scraping"인 차단 페이지를 가짐).
5. **막히면 조용히 넘어가지 않는다(규칙 2).** browsermcp로도 안 되면 사용자에게 상황을 그대로 보고하고 결정을 기다린다.
