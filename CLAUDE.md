# CLAUDE.md — 커트 (커뮤니티 트렌드)

한국 인터넷 커뮤니티 인기글을 모아 보여주는 **정적 사이트**. GitHub Actions가 약 10분마다 `build.py`를 실행해 크롤링·렌더링하고 GitHub Pages에 배포한다. 상시 서버는 없다.

운영 주소: https://gumoyaz.github.io/korean-community-crawler/ (프로젝트 페이지라 서브경로가 있음)

## 핵심 파일

| 파일 | 역할 |
|---|---|
| `build.py` | 진입점. 상태 복원 → 간격 가드 → 크롤 → 데일리 생성 → 데일리 음성 → `_site/` 렌더링 (privacy·sitemap·rss.xml·robots·llms.txt·404·audio 포함) |
| `tts.py` | 데일리 음성(Gemini TTS). 대본 → 합성 1회(+예비 모델) → 섹션 경계 → MP3(lameenc) → `AUDIO_DIR`(기본 `.audio/`)에 `{date}.mp3`·`{date}.json` |
| `crawler.py` | `TrendCrawler`: todaybeststory API 전량 수집, 커뮤니티별 상태(`source_health`)·전체 `status` 판정, 빠지거나 멈춘 커뮤니티만 직접 스크래핑·이슈링크로 채우기, 오전 전날 글 보충, 랭킹, 이슈 블록·튜닝 로그 반영, `export_state`/`import_state` |
| `sources_issuelink.py` | 이슈링크 2차 소스. `fetch(sources, now, cache=…)` → crawler 글 스키마(`via: 'issuelink'`), `SOURCE_MAP`(이슈링크 15곳 → source id). 어떤 실패도 예외로 올리지 않는다 |
| `issues.py` | '지금 뜨는 이슈' 계산. `build_issues(posts, ps_history, now)` → trends.json의 `issues` 블록. 손으로 관리하는 단어 목록(`STOP_WORDS`·`GENERIC`·`LINK_STOP`·`ALIAS` 등)은 모듈 상단 상수 |
| `daily.py` | 데일리 리포트 선정·프롬프트·저장 (`data/daily/YYYY-MM-DD.json`) |
| `gemini.py` | Gemini REST 호출. 모델 세대별 thinking 설정, 5xx 백오프, 예비 모델 체인(`GEMINI_FALLBACK_MODEL`, 쉼표 구분) |
| `templates/index.html` | 메인. JS가 `{base}/data/trends.json`을 읽어 이슈 보드와 피드를 렌더링. 방문 분석 이벤트(`track`) |
| `templates/daily.html` | 데일리 목록·상세·대기 페이지 (빌드 시 서버 렌더링). 상세의 읽어주기 플레이어(음성 파일 재생, 실패하면 브라우저 음성). 방문 분석 이벤트(`track`, index.html과 같은 코드) |
| `templates/privacy.html` | 분석 도구 안내(`/privacy/`). `ga_id`·`clarity_id` 유무에 따라 문구가 바뀜. `noindex`, sitemap·llms.txt 제외 |
| `.github/workflows/pages.yml` | 빌드·배포 워크플로 (+ 수집 이상 알림 `health` 잡) |
| `.github/workflows/source-probe.yml` · `tools/probe_sources.py` | 수동 실행 전용 소스 실측 프로브(러너 IP에서 TBS·직접 스크래핑·이슈링크·후보 URL의 상태·차단·행 수). 배포·state 없음 |
| `.github/workflows/watchdog.yml` | 실행 감시. 15분마다 `pages.yml` 실행 중 30분 넘게 대기(queued·waiting·requested)인 것을 취소(안 되면 force-cancel). `pages` concurrency와 따로라 막히지 않음 |
| `.github/workflows/ops-check.yml` · `tools/ops_check.py` | 운영 점검. 하루 한 번(09:23 KST) 사이트 갱신 멈춤(마지막 수집 3시간 넘음)·외부 트리거 끊김(24시간 workflow_dispatch 0회)이면 `ops-alert` 이슈를 열고, 풀리면 닫는다. 그달 첫 실행은 지난 30일 요약(실행 수·실패, 수집 이상 이슈, 데일리 유무·모델)을 `monthly-report` 이슈로 올린다. 크롤 실행 밖이라 실행이 멈춘 것도 잡는다. 검색·방문 분석은 키가 없어 넣지 않았다 |
| `tools/import_daily_db.py` | 옛 SQLite `daily.db` → JSON 변환 |
| `data/daily/` | **커밋되는** 데일리 리포트 아카이브 (Actions 봇이 커밋) |

## 실행 흐름 (pages.yml)

1. 트리거: cron-job.org의 `workflow_dispatch`(10분), `schedule`(백업), `main` push(크롤 없이 `--no-crawl` 렌더링만)
2. `Fetch audio`(checkout 바로 뒤): `audio` 브랜치(음성 스냅숏)를 얕게 받아 `.audio/`에 푼다. 브랜치가 없으면(`ls-remote` 종료 코드 2) 첫 실행으로 보고 `base=''`로 계속한다. 원격 접근 실패 등 그 밖의 실패면 `ok`가 없어 TTS·publish가 꺼진다(렌더링은 계속). 브랜치 확인은 `ls-remote origin refs/heads/audio`(전체 이름)로 한다. `--heads origin audio`는 이름 끝 일치라서 `feature/audio`가 있으면 fetch가 실패한다
3. `Install dependencies` 다음 `Install audio encoder`: `lameenc`(선택 의존성)는 `requirements.txt`가 아니라 이 스텝에서 휠로만 설치한다(`continue-on-error`). 실패해도 크롤·배포는 계속하고, 음성은 TTS 호출 전에 `encode_failed`로 멈춘다
4. `actions/cache`로 직전 `state.json` 복원. 캐시가 없으면 `STATE_URL`(사이트의 `data/state.json`), 404면 빈 상태로 시작
5. `build.py`가 `GITHUB_OUTPUT`에 `skip`, `daily_created`, `daily_date`, `audio_changed`, `audio_dates`를 쓴다. 크롤한 실행은 `health`(ok|degraded|stale), `health_detail`, `health_streak`, `health_alert`, `health_changed`, `health_notify`, `health_close`도 쓰고 Step Summary에 커뮤니티별 상태 표를 남긴다. `TTS_ENABLED`는 `Fetch audio` 성공이고 push 이벤트가 아닐 때만 `true`다
6. `skip != true`이면 state를 캐시에 저장하고 `_site` 업로드 → deploy 잡이 Pages에 배포
7. `daily_created == true`이면 `data/daily/`만 커밋·푸시 (봇 정체성, `pull --rebase` 후 push)
8. `audio_changed == true`이면 `Publish audio`(마지막 스텝): `.audio/`를 부모 없는 커밋 1개로 만들어 `audio` 브랜치를 교체한다(`--force-with-lease`, 실패해도 배포는 진행). push 트리거가 `main`만 보므로 이 push는 워크플로를 다시 띄우지 않는다
9. `health` 잡(`issues: write`, gh CLI): `health_alert == true`(알림 대상 문제 3번 연속)이면 `source-health` 라벨 이슈를 열거나(라벨이 없으면 만든다) `health_notify`(상태가 바뀜, 또는 새 장애의 첫 알림 — 이전 이슈가 남아 있어도 알리게)일 때만 코멘트한다. `health_close`(알림 중이던 문제가 없어진 실행과 그 뒤 2번, `build.HEALTH_CLOSE_RUNS`)이면 열린 이슈를 닫고 회복 코멘트를 단다(닫은 다음에 코멘트 — 닫기가 실패하면 다음 실행이 다시 닫고 코멘트가 두 번 붙지 않는다). 값은 `env:`로만 넘긴다(`run:`에 `${{ }}` 없음). 실패해도 배포와 무관하다

## 주요 설계 결정

- **정적 사이트 + 배치 크롤**: Railway 무료 기간이 끝나서 0원 구조로 옮겼다(2026-09). 서버 API(`/api/*`)는 없다. 수동 새로고침은 JSON을 다시 읽기만 한다.
- **state 이어받기**: 실행마다 새 프로세스라서 점수 이력(`post_score_history`, 6회), 직전 글 목록, AI 요약 시각, 이슈 튜닝 로그(`issue_log`)를 `state.json`으로 넘긴다. 이슈 블록은 저장하지 않고 복원할 때 같은 입력으로 다시 계산한다. 옛 state의 단어 이력(`history`)은 읽지 않는다. state를 **받지 못하면(404 제외) 실패로 끝내서** 빈 사이트가 배포되지 않게 한다.
- **지금 뜨는 이슈 (`issues.py`)**: 옛 키워드 영역(급상승 띠·급상승 키워드·단어 구름)을 대체했다(2026-09-24). 제목만 보고 규칙으로 묶으며 LLM·형태소 분석기는 쓰지 않는다. 블록은 제목을 복사하지 않고 `posts[].rank`로 글을 가리킨다. 보드에는 2곳 이상 커뮤니티에 걸친 묶음만 최대 8개 싣는다. 상태 배지와 `+N 새 글`은 점수 이력이 3라운드 이상일 때부터 나온다. 규칙 요약은 README의 '지금 뜨는 이슈'에 있다.
  - **결과가 실행마다 같아야 한다.** 매 실행이 새 프로세스라 해시 시드가 바뀐다. set 순회 순서를 결과에 쓰지 말고, 동점이면 묶음 안에서 먼저 나온 것을 고른다. 이슈 id(가장 먼저 보인 글의 URL 해시)로 프론트가 갱신 사이에 펼침·필터를 유지한다.
  - 계산이 실패하면 `crawler._empty_issues`로 빈 블록을 내고 빌드는 계속한다. `LOW_DATA_POSTS`(350)는 빈 블록도 같은 기준을 쓰도록 `crawler.py`에 두고 `issues.py`가 가져다 쓴다. `issues.py`가 `crawler`를 import하므로 `crawler`는 `_build_issues` 안에서 `issues`를 import한다(순환 import 방지).
  - 이름 다듬기(2026-10-08, `issues._tidy_name`): 묶기는 그대로 두고 보드 이름만 고친다. 끝 조사·복수(`에게`·`에서`·`라면`·`들`) 떼기, 수식어·서술어(`~한`·`~된`·`~다`·`~적인` 등, 명사 예외 `NAME_MOD_KEEP`)·말버릇(`NAME_STOP`: 만에·피셜·빡친…) 빼기, 다른 단어에 포함된 단어 빼기(축구 ⊂ 축구대표팀), 양 끝 일반명사 빼기(나라 이름·사건어는 남김, `NAME_EDGE_DROP`). 2단어 넘게 깎이거나 1단어만 남으면 단어 나열 대신 대표 글 제목(30자)을 쓴다. 구절에 없는 핵심어는 절반 넘는 글에 나올 때만 제목 속 위치에 맞춰 붙인다(0.4·늘 맨 앞 → '건강 미국 의료 민영화'). 2주치 스냅숏 12개, 이슈 104개 중 31개 이름이 바뀌었고 묶음·종류는 같다.
  - 실험 시안을 옮기면서 두 가지를 고쳤다. (1) 한 커뮤니티 안에서만 퍼나른 글은 4개 이상이어도 보드에 올리지 않는다(연재물·경기 중계처럼 제목이 비슷한 글이 한 베스트에 몰린 경우). (2) '런던'은 어미 규칙('~던')에서 보호하고 `GENERIC`에도 넣었다.
  - 프론트(`templates/index.html`): 펼침·선택·'모두 보기' 필터를 이슈 id로 갱신 사이에 유지한다. 필터 중이던 이슈가 빠지면 마지막으로 본 글 주소로 계속 거르고, 보던 이슈가 빠지면 보드에 알린다(조용히 1위로 바꾸지 않는다). 이슈 필터 중에는 탭·칩 숫자도 그 이슈 글로 센다. 머리줄 기준 시각은 배지와 같은 `last_updated`를 쓴다. `issues.as_of`는 원본 목록이 그대로여도 실행마다 바뀌어서 `last_updated`가 없을 때만 쓴다.
- **수집 상태·예비 경로 (2026-09-25)**: 기준은 '직전 게시 목록'이 아니라 커뮤니티별 고정 기대치다.
  - `source_health[source] = {status: ok|degraded|missing|blocked, last_update, last_new, n, since, via[], note?}`. degraded는 TBS 갱신이 90분 넘게 없음(06~24시), missing은 `EXPECTED_BY_HOUR`의 시각이 지났는데 TBS에 당일 글 없음(오유·가생이·인벤은 판정 안 함), blocked는 TBS에서 빠졌거나 멈췄는데 직접 스크래핑도 막혔고(4xx·챌린지·msg.html·0행) 이슈링크로도 못 채움. suspended(중단)는 문제 상태이면서 TBS 마지막 갱신이 `SUSPEND_AFTER_H`(30시간) 넘게 지났고 이번에 어느 경로로도 글이 0개인 곳이다 — 알림·partial 판정·칩에서 빠지고(글 0이라 칩이 숨음), TBS에 새 갱신이 오면 다음 실행에서 저절로 ok로 돌아온다(사용자 결정 2026-09-30: 인스티즈는 채울 방법이 없으면 빼되 돌아오면 다시 넣기. 인스티즈는 09-29 05:11부터 TBS 수집이 멈춤). health detail·Step Summary·이슈 닫기 코멘트에 '중단(목록에서 뺌 …)'으로 남는다. 한국 IP 로컬 실행은 이슈링크가 채워서 중단되지 않는다. `EXPECTED_BY_HOUR`는 09-22~25 4일치 첫 수집 시각에 여유를 둔 값이다(매일 같은 곳 2~3시간, 크게 흔들리는 곳 4시간). 3일치 + 2시간으로 잡았던 인스티즈·와이고수 06시는 09-25 06시대 첫 수집에서 missing 오탐이 나서 10시로 늦췄다. 오탐이 또 나면 운영 로그로 조정한다.
  - 전체 `status`: `ok` / `partial`(TBS 끊김·장애, 또는 missing+degraded 3곳 이상) / `stale`(TBS가 온전하지 않은데 예비 경로까지 6곳·150건 미만 → 이전 목록 유지, 이력에 안 넣음) / `stale-source`(TBS 전체 max updateDatetime이 90분 넘게 과거, 같은 목록 분기에서도, degraded처럼 06~24시에만). 예외로 끝나면 안전망이 `stale`로 둔다. 기준 시각은 `_refresh_body`에서 한 번만 정해 수집·판정·유지·보충에 같이 쓴다(01:59에 시작해 02시를 넘긴 실행이 전날+오늘 목록을 02시 이후 목록으로 보지 않게).
  - 예비 경로는 커뮤니티 단위다. 직접 스크래핑은 degraded·missing(·TBS가 온전하지 않을 때 25개 미만)인 곳만. 이슈링크는 (a) 같은 곳(매 실행) + (b) TBS 당일 글 5건 미만인 곳((a)가 같이 있어도 30분 간격, 사이에는 직전 글 재사용 — `_il_at`·`_il_sources`는 (b) 기준). 오전 보충 중(02~12시)에는 저장한 전날 상위 글이 25개인 곳(어제는 글이 넉넉했던 곳)을 (b)에서 빼서, 새벽에 TBS 첫 수집 전인 큰 커뮤니티 칸은 전날 글이 채우고 (b)는 오유·인벤·웃대처럼 어제도 적었던 곳만 받는다(`_prev_day_covered`). 중복은 `_url_key`로 없애고 건강한 TBS → 직접 → 이슈링크 → 멈춘 TBS 순으로 고른다. SLR·보배드림은 TBS(베스트 게시판 번호)와 이슈링크(원래 게시판 번호)의 주소가 달라서, 다른 경로에서 먼저 고른 같은 커뮤니티·같은 제목(`_title_key`, 공백·기호 뺀 5자 이상) 글도 뺀다(같은 경로 안에서 제목만 같은 글은 둘 다 둔다). 이번 결과에 한 글도 없는 커뮤니티(TBS가 온전하지 않으면 25개 미만인 곳)는 날짜 창 안의 이전 글을 `kept: true`로 병합한다. 날짜 판정에 TBS `targetDate`를 `target_date`로 state에 남긴다(공개 JSON에는 안 냄).
  - 점수 이력은 TBS를 끝까지(멈추지 않은 채로) 받은 라운드만 넣고, 40분 안의 라운드는 한 칸으로 덮어쓰며, 240분 넘은 칸은 버린다(칸 시각은 `post_score_times`). TBS limit은 실행마다 100/99를 번갈아 쓴다(URL별 약 10분 캐시).
  - 오전 보충: 00~02시(`MERGE_PREV_END_HOUR`, build.py `DAILY_FINAL_END_HOUR`도 같은 값) 실행이 전날 커뮤니티별 상위 25개를 `state.json`의 `crawler.prev_day`에 두고(이 동안 state.json이 평소 약 370KB에서 약 600KB로 커진다), 02~12시에 당일 글이 25개 미만인 칸만 `prev_day: true`로 채운다. 멈춤 판정은 TBS 당일 글만 센다(`_tbs_today_size`: via·kept·전날 target_date 제외, 커뮤니티당 25개까지). 19곳·350건이면 채우지 않고, 12시 전에는 저장한 전날 글을 지우지 않고 실행마다 다시 판정한다(이슈링크 (b) 글까지 세면 09-25 02:10 재현에서 첫 실행에 보충이 끝나고 전날 글이 지워졌다 — 되돌릴 수 없다). 12시에 저장 글을 비운다. `prev_day.done`은 멈춤 기준을 처음 넘은 날(로그용)이다. 이슈 보드 전체·AI 요약·정오본 데일리 입력에서 뺀다.
  - 알림(`build._health`): health는 ok|degraded|stale 그대로 내되, 연속 횟수는 알림 대상(stale·stale-source·partial, missing·blocked)만 센다. degraded(갱신 멈춤)는 채워지든 아니든 칩 표시만 한다 — 원본의 커뮤니티 수집이 멈춘 것이라 고칠 수 없고, 인스티즈가 거의 매일 몇 시간씩 멈춰서 첫 운영 하루(09-25~26)에 이슈가 4번 열렸다. 하루 넘게 멈추면 날이 바뀐 뒤 기대 시각에 missing이 되어 알리고, 여러 곳이 같이 멈추면 partial로 알린다. 다만 missing이어도 TBS 마지막 갱신이 `SUSPEND_AFTER_H`(30시간) 넘게 지났고 예비 경로(직접 수집·이슈링크)로 채워지고 있으면 알리지 않고 detail에 '오래 멈췄지만 채우는 중이라 알림 안 함'으로만 남긴다(2026-11-03, 사용자 결정) — 와이고수 TBS가 10-19~27 멈춘 동안 직접 수집으로 채웠는데도 매일 10:20 이슈가 열리고 다음 날 06시에 닫혀 일주일에 8건(#13~#20)이 됐다. 처음 멈춘 날은 30시간이 안 돼 알리고, 30시간을 넘기면 열린 이슈가 닫힌다. 못 채우면(blocked·0건) 계속 알린다. 알림 중(연속 3번 이상)이던 상태에서 KST 00~06시(`HEALTH_FROM_HOUR` 전)의 '알림 대상 없음'은 회복으로 세지 않고 직전 연속 횟수·key를 그대로 둔다(held, `health_alert` false라 잡도 안 돈다. 알리기 전 1~2번이면 평소처럼 0으로 돌린다) — 크롤러가 이 시간에 degraded·stale-source를 판정하지 않고 00~02시에는 전날 목록도 보기 때문에, 그대로 두면 저녁부터 이어진 장애가 00:10에 '회복'으로 닫혔다가 02시 뒤 missing으로 새 이슈가 열린다(09-23~24 개드립 사례 재현). 그래서 자정 전 장애는 같은 이슈에 코멘트로 이어지고, 00~06시의 진짜 회복은 06시 뒤에 닫힌다. `state.health`에 `close_left`(남은 닫기 실행 수)가 있다.
- **시간대 계약**: `post.date`는 `YYYY-MM-DDTHH:MM:SS+09:00` / `YYYY-MM-DD`(날짜만) / `''` 셋 중 하나다. KST 시각을 `Z`로 저장하지 않는다.
- **데일리 타이밍**: KST 12시 이전에는 만들지 않는다(정오본). 다음 날 00:10~01:59에 하루 전체 목록으로 최종본을 덮어쓴다. 실패하면 다음 실행에서 재시도한다(정오본은 30분, 최종본은 10분 뒤).
  - 최종본은 01:30(`DAILY_FINAL_FALLBACK_FROM`) 전까지 기본 모델만 쓰고(`gemini.generate(fallback=False)`), 실패하면 10분 뒤(`DAILY_FINAL_RETRY_MIN`) 다시 기본 모델로 시도한다. 01:30부터는 예비 모델도 쓴다(02시 전 3번). 기본 모델이 일일 한도 소진(429 PerDay, `quota_day`)이면 01:30 전이어도 바로 예비 모델로 넘어간다(2026-12-21 — Hydrogen이 한도를 다 써서 12/15·19·20 최종본이 01:30까지 밀렸다). 00:10에 3.6·3.5가 같이 503(high demand)인 날이 잦아 11/20~12/14 최종본 25개 중 8개를 Flash Lite가 썼다(2026-12-14 사용자 결정, 그때 기본은 3.6). 그동안은 정오본이 그대로 보인다. 기본 모델이 밤새 503이면 실행마다 4번(백오프 포함), 01:30까지 최대 36번 더 나간다 — 일일 한도(RPD) 값은 모른다. 정오본은 예전처럼 바로 예비 모델로 넘긴다.
- **데일리 프롬프트**: 입력(제목·본문)에 있는 사실만 쓴다. 소속·직함·반응을 추측하면 사실 오류가 난 적이 있다(2026-09-23). 조회·공감·댓글 숫자를 쓰지 않고 제목을 따옴표로 옮기지 않고 문장으로 풀어 쓴다('~습니다'체, 파일 표시·초성·말머리 제외). Helium이 처음 프롬프트로는 제목 인용과 숫자 나열 위주로 써서 2026-12-21에 더했다.
- **데일리 읽어주기 (`templates/daily.html`)**: 상세 record에 `summary.audio`(`{url, duration, sections[{title, start}], model, voice}`)가 있으면 `<audio>`로 재생하고, 없거나 재생에 실패하면 Web Speech로 읽는다. 동작 설명은 README의 '읽어주기'에 있다.
  - `build.py`가 `tts.public_audio()`로 `summary.audio`를 넣는다. `AUDIO_DIR`에 지금 리포트 내용과 맞는(`source_sha` 일치, mp3 크기 == 메타 `bytes`) 음성이 있을 때만 넣고 `_site/audio/`로 복사한다. 옛 내용의 음성(최종본으로 바뀌기 전 정오본 음성)은 싣지 않는다.
  - `sections[i]`는 `.summary-body` 바로 아래 i번째 `h2`와 짝이다. 개수가 다르거나 시각이 오름차순이 아니면 섹션 이동·강조를 끄고 재생만 한다.
  - 음성 정보는 `<script type="application/json" id="ttsAudioData">{{ summary.audio | tojson }}</script>`로 넣는다(`tojson`이 `<`·`>`·`&`·`'`를 이스케이프한다). 값이 있으면 JSON-LD에 `AudioObject`도 넣는다.
  - 사용자가 멈췄는지는 `aWant`로 따로 기억한다. 크롬은 오류로 멈출 때 페이지의 `error` 처리보다 먼저 `audio.paused`를 true로 바꾸기 때문이다. 재생 중 실패는 그 섹션부터 브라우저 음성으로 바로 이어 읽는다. 일시정지 중 실패는 소리 없이 기다렸다가(`speechFrom`) 다음 ▶에 읽는다.
  - 브라우저 음성은 기기마다 다르다. Windows 기본 Heami는 기계음에 가깝고, rate를 1.5로 올려도 약 10%만 빨라졌다(실측). 음성 파일 경로를 따로 둔 이유다.
- **해외 러너에서 되는 경로 (2026-09-25 Source probe, 미국 Azure IP)**: 이슈링크는 목록·robots.txt 대신 JS 쿠키 봇 확인 페이지(`cupid.js`)를 줘서 0건이다. 풀지 않는다(봇 차단 우회). `sources_issuelink`는 robots.txt 자리에 HTML이 오면 그 실행을 건너뛴다. 한국 IP(로컬)에서는 정상이라 로컬 테스트와 운영 결과가 다르다. 직접 스크래핑은 루리웹·클리앙·더쿠·보배·네이트판·웃대·딴지가 되고 오유·아카라이브·인스티즈·FM코리아는 막히고 MLB파크·SLR은 연결 오류다. 2026-09-26에 러너에서 접속되는 디시(실베)·뽐뿌(HOT)·인벤(오픈이슈 추천)·82쿡(많이 읽은 글 10개)·이토랜드(`/hit/list` 순위 30개, `row_is_link`)·와이고수(실시간 인기)·개드립(인기순) 파서를 더해 예비 경로가 있는 곳이 14곳이 됐다. 인스티즈는 채울 경로가 없다.
- **전체 순위 = 실제 인기 + 커뮤니티 균형 (2026-09-26, 사용자 원칙)**: `crawler._assign_ranks`가 `_popularity`(log10 추정 조회수 × 반감기 24시간)로 정렬하고 같은 커뮤니티 k번째 글에서 `RANK_SOURCE_PENALTY`(0.6)×k를 뺀다. 조회수 없는 FM코리아·개드립은 댓글×100(265로 두면 FM코리아가 상위를 독차지). 예전 방식(커뮤니티별 1등을 모두 100점으로 맞추고 0.65^n 점감)은 1~21위가 커뮤니티별 1등 하나씩이 되어, 조회 8만 더쿠 글이 20위, 글 2개뿐인 인벤 1등이 3위였다. `rank_score`는 그대로라 이슈 보드·데일리는 영향 없다.
- **소스 간 원시 조회수 비교 금지(rank_score·데일리 선정)**: FM코리아 조회수는 API의 합성값이라 0으로 둔다(이슈링크로 받은 FM코리아 글도 0 — 한 커뮤니티에 실제 조회수 글이 섞이면 TBS 글이 뒤로 밀린다). 선정은 소스별로 정규화된 `rank_score`로 한다.
- **방문 분석 (2026-09-27)**: GA4 커스텀 이벤트 28종과 Microsoft Clarity(세션 기록·히트맵)를 붙였다. 이벤트 표·맞춤 측정기준 등록 목록은 README '방문 분석'에 있다.
  - 켜는 스위치는 ID뿐이다. `build._settings`가 `GA_MEASUREMENT_ID`(`G-[A-Z0-9]{4,16}`, 대문자로 바꿈)·`CLARITY_PROJECT_ID`(`[a-z0-9]{6,20}`, 소문자로 바꾸지 않음 — 대소문자 구분 여부를 몰라서)를 검사하고, 형식이 아니면 태그를 넣지 않는다. Clarity 형식 오류는 로그에 남기되 값은 쓰지 않는다. 두 값이 스크립트 URL·JS에 그대로 들어가기 때문이다. 404(`_not_found_html`)에도 두 태그를 넣는다(깨진 유입 링크 확인용).
  - `track(name, params, opts)`는 index.html·daily.html에 **글자까지 같게** 있다(다른 것은 `TRACK_GROUP` 줄뿐 — 바꾸면 둘 다). `gtag`·`clarity`가 없으면 아무것도 안 하고, 모든 오류를 삼킨다. `opts.once`(페이지당 1회 — 이정표형), `opts.key`(같은 키 1.5초 안 1회 — 연타·같은 링크), `opts.beacon`(`transport_type: 'beacon'`). Clarity에는 이벤트 이름만 보낸다.
  - **렌더 경로에서 부르지 않는다**: `renderAll`·`renderIssues`·`renderCards`·`applyFilters`·`updateStatus`·`loadData`·`audioPaint`·`idleUI`. 10분 자동 갱신과 화면 폭 전환(WIDE_MQ)으로 다시 그려도 이벤트가 나가지 않게 한다. 사용자 조작 핸들러와 관찰자(IntersectionObserver·미디어 이벤트)에서만 부르고, 상태가 실제로 바뀔 때만(같은 탭 재클릭·접기는 없음) 보낸다. 조작 하나가 함수 여러 개를 거쳐도 이벤트는 하나다(음성 파일 실패 → 자동 이어 읽기는 `tts_fallback`만, '다시 시도'는 `refresh_click`만). `feed_depth`는 `renderCards`가 관찰 대상만 다시 등록하고 관찰자 콜백이 보낸다.
  - `feed_depth`는 본 카드 수가 아니라 내려간 깊이다. 50% 넘게 보인 카드의 목록 안 위치 최댓값(`feedMaxPos`)으로 센다. 자동 갱신·새로고침으로 다시 그린 순간 이미 화면에 있던 카드는 세지 않는다(`feedQuiet`). 서로 다른 href를 세던 첫 구현은 스크롤 없이 10분 갱신만으로 늘었다(넓은 화면 4번 갱신에 50). 읽어주기 `listened_s`는 `audio.played` 구간 합이다. `timeupdate` 차이(2초 미만)를 더하던 첫 구현은 `timeupdate`가 3초에 1번 오면 0이 됐다. 음성 파일 실패 뒤 ▶를 기다리는 동안(`speechFrom`)의 ■는 강조된 섹션과 실패 위치 진행률을 보낸다.
  - 링크는 `document`의 `click`·`auxclick`(가운데 버튼)만 잡고 `preventDefault`·`stopPropagation`을 부르지 않는다. 글은 링크의 `data-rank`로 찾는다. `loadData()`는 `{ok, changed, err, ms}`를 돌려주고, 실패를 단계(fetch → parse → render)로 갈라 `timeout`·`network`·`http_<코드>`·`bad_json`·`bad_format`·`render`로 나눈다(렌더 버그의 TypeError를 `network`로 세지 않게). 배지 문구는 `statusNote()` 하나로 화면과 이벤트(`badge`)가 같이 쓴다.
  - 파라미터 이름: 같은 뜻에는 같은 이름을 쓴다(GA4는 이름 하나에 맞춤 측정기준 하나). `source`·`medium`·`campaign`·`term`·`content`(트래픽 출처와 섞일 수 있다는 이야기 — 확인은 못 함)와 GA 예약 이름(`value`·`items`·`method`·`link_url`·`page_*` 등), 접두어 `google_`·`ga_`·`firebase_`를 피한다. 그래서 커뮤니티 id는 `community`다. 값은 문자열 100자, 불리언 `yes`/`no`, 빈 값은 뺀다.
  - 개인정보: 글 주소·글쓴이 닉네임·`user_id`는 보내지 않는다. 문자열 값의 이메일·휴대전화 모양은 100자로 자르기 전에 `[email]`·`[phone]`으로 가린다(운영 제목 599개에서 0건이었지만 안내 페이지 문장의 전제다). 정규식에 뒷보기 `(?<!…)`를 쓰지 않는다 — 사파리 16.4 미만에서 문법 오류라 스크립트 전체가 죽는다. Clarity 마스킹은 기본(Balanced)이라 닉네임이 기록에 보이고, 안내 페이지에 그렇게 적었다.
  - 페이지 구분은 GA4 기본 측정기준 '콘텐츠 그룹'이다. gtag `config`의 세 번째 인자와 `track`이 붙이는 `content_group`(`main`·`daily_list`·`daily_detail`·`daily_pending`·`privacy`·`404`), Clarity `set` 태그에 같은 값을 쓴다.
  - 안내 페이지(`templates/privacy.html`)의 '이 사이트가 더 보내는 이용 기록' 목록은 `track` 이벤트와 맞춰야 한다. 누르지 않아도 나가는 `ai_line_view`·`daily_read`·`tts_ready`까지 적었다. 이벤트를 더하면 이 목록도 고친다. 광고 문장은 '커트는 방문 기록을 광고에 쓰지 않는다'이다. 그래서 GA4 속성의 Google 신호·광고 연결은 꺼 둬야 한다. Clarity를 켜면 Microsoft 광고 사용 고지·MUID 쿠키·옵트아웃이 같이 나온다(Clarity 약관 요구). 보관 문구('2개월 또는 14개월', '합계는 기간 없이 남음')는 GA 보관 설정과 상관없이 맞게 썼다.
  - 동의 배너는 없다(한국 방문자 위주, 안내 페이지로 알림). 법률 검토는 하지 않았다.
- **내부 링크는 `{{ base }}`로 시작**한다. base는 `SITE_URL`의 경로(`/korean-community-crawler`)에서 나온다.

## 환경변수

README의 표 참고. 핵심은 `GOOGLE_API_KEY`(Secret), `GEMINI_MODEL`, `GEMINI_FALLBACK_MODEL`, `SITE_URL`, `GSC_VERIFICATION`, `GA_MEASUREMENT_ID`(Variables, GA4 `G-…` 형식이 아니면 태그를 넣지 않음), `CLARITY_PROJECT_ID`(Variables, 소문자·숫자 6~20자가 아니면 태그를 넣지 않음)이다. 음성은 `TTS_MODEL`, `TTS_FALLBACK_MODEL`, `TTS_VOICE`(Variables, 비우면 기본값)와 `AUDIO_DIR`을 쓴다. `TTS_ENABLED`는 pages.yml이 계산한다(audio fetch 성공이고 push 이벤트가 아닐 때만 `true`). Actions에서 비어 있는 vars는 `''`로 들어오는데, `build.py`가 import 전에 지워서 기본값을 쓰게 한다.

## 로컬 개발

```bash
pip install -r requirements.txt
python build.py --base "" --out _site --no-crawl     # 운영 state로 렌더링만
python build.py --base "" --out _site --force        # 직접 크롤
python -m http.server -d _site 8000
python tools/probe_sources.py --only tbs,issuelink --no-ipinfo   # 소스 실측(한국 IP). 결과 파일은 임시 폴더(--out으로 바꿈)
```

- 테스트할 때는 `DAILY_DIR`을 임시 폴더로 두어 `data/daily/`를 오염시키지 않는다. 음성도 `AUDIO_DIR`을 임시 폴더로 둔다.
- `--now ISO`는 크롤러 판정 시각(TBS 조회 날짜·`EXPECTED_BY_HOUR`·오전 보충·알림 held)에도 쓰인다. 크롤하면 이슈링크((b) 적은 곳은 거의 매번)와, 멈추거나 빠진 커뮤니티가 있으면 직접 스크래핑 요청도 나간다. 실제 요청 없이 확인할 때는 `requests.Session.request`를 가짜로 바꿔 기록한 응답을 돌려주는 식으로 한다(2026-09-25 검증 방식).
- 로컬 기본값은 `TTS_ENABLED` 미설정, 곧 **음성을 만들지 않는다**. 렌더링은 `AUDIO_DIR`에 맞는 음성이 있으면 싣는다. `--no-crawl`이면 `TTS_ENABLED=true`여도 만들지 않는다. 음성을 직접 만들어 볼 때만 `pip install lameenc==1.8.4`를 따로 설치한다(선택 의존성, pages.yml과 같은 버전).
- 분석 태그를 볼 때는 가짜 ID(`GA_MEASUREMENT_ID=G-TEST12345`, `CLARITY_PROJECT_ID=abc123test`)로 렌더링하고, 브라우저에서 googletagmanager.com·clarity.ms 요청을 가로채 빈 JS로 답한다(실제 GA로 테스트 데이터를 보내지 않게). 이벤트는 `window.dataLayer.filter(a => a[0] === 'event')`, Clarity는 `window.clarity.q`로 본다. `gtag()`가 Arguments 객체를 넣으므로 `Array.from`으로 바꿔 본다. 두 ID를 비운 렌더도 같이 본다(`gtag`·`dataLayer`·`clarity`가 없고 콘솔 오류 0).
- Windows에서는 `PYTHONUTF8=1`로 실행한다(콘솔 인코딩).
- `_site/`, `.state/`, `.audio/`, `.env`, `*.db`는 gitignore 대상이다.

## 운영 메모

- 실행이 대기에 굳는 장애: 2026-10-06 02:10 KST에 실행 하나가 시작을 못 하고 15시간 대기로 남아 `pages` concurrency를 붙잡았고, 그 뒤 dispatch가 전부 pending → 취소돼 사이트가 02:00에 멈췄다(GitHub 쪽 문제). 그 실행을 API로 취소하자 바로 돌아왔다. 같은 날 19:00~다음 날 05:20에 또 10시간 멈췄는데, `watchdog.yml`의 15분 schedule이 실제로는 몇 시간에 한 번만 돌아(10/6 16시간에 3회) 늦게 잡았다. 그래서 동시 실행 제한을 실행 전체에서 잡 단위(`pages-build`·`pages-deploy`)로 옮기고, pages.yml 실행마다 그룹 밖의 `watchdog` 잡이 먼저 돌아 30분 넘게 대기인 다른 실행을 취소한다(10분 dispatch마다 점검). `watchdog.yml`은 dispatch가 끊겼을 때를 위한 보조다.
- 호스트 루트(`https://gumoyaz.github.io/`)는 별도 리포 `gumoyaz/gumoyaz.github.io`(2026-10-07)다. 커트로 넘기는 index.html(네이버 서치어드바이저 소유 확인 메타태그 포함), 호스트 전체 robots.txt(검색엔진은 루트의 것만 읽는다 — 이 리포의 `_site/robots.txt`는 서브경로라 읽히지 않음, sitemap·rss 위치 안내), `.nojekyll`. 네이버는 호스트 단위로만 등록돼서 `https://gumoyaz.github.io`로 등록했다.
- 운영 점검(2026-11-17): `source-health` 알림은 크롤 실행 안에서 나서 실행이 멈추면 아무도 모른다. 그래서 `ops-check.yml`이 따로 하루 한 번 본다. 30일 실측(10-18~11-17): 실행 4461회 중 workflow_dispatch 4319회(10분 간격 기대치 4320), 백업 schedule은 하루 약 5회뿐이라 dispatch가 끊기면 3시간 기준에 곧 걸린다. 실행 목록 API의 `total_count`는 2500에서 잘려서 3일 구간으로 나눠 센다. 로컬 확인은 `DRY_RUN=true`(이슈를 건드리지 않음).
- 수동 실행: Actions → Build and deploy → Run workflow. "간격 가드 무시"를 체크하면 바로 크롤한다.
- 외부 트리거: cron-job.org가 10분마다 `POST /repos/gumoyaz/korean-community-crawler/actions/workflows/pages.yml/dispatches`를 호출한다.
  - 헤더에 `User-Agent`가 없으면 GitHub가 403을 준다.
  - 토큰은 이 리포만 선택한 fine-grained PAT이고, 권한은 Actions: Read and write다. 만료되면 GitHub에서 재발급해 cron-job.org 헤더를 교체한다. 교체하기 전까지는 백업 `schedule`만 돈다.
- Gemini 무료 한도는 모델마다 따로 있고, 태평양 자정(KST 16~17시)에 리셋된다. 3.8 Flash는 503(high demand)·무응답이 잦아 2026-10-11에 기본을 3.6 Flash로 바꾸고 3.8은 예비 셋째로 내렸다. 3.5는 은퇴 예정이라 3.1 Flash Lite를 예비에 넣었다(`gemini.DEFAULT_FALLBACK_MODELS`). 3.7 Flash는 같은 날 테스트 3번 모두 60~90초 무응답이라 맨 뒤다. 2026-12-14 모델 목록에 Gemini 4(Argon·Carbon·Hydrogen·Neon)가 생겼다. 무료 키로는 Hydrogen만 된다(Argon 404 '신규 사용자 불가', Carbon·Neon 429 무료 한도 없음). 같은 시각 3.6은 503이었고 Hydrogen은 짧은 질문 4.7초, 12/13 데일리 입력으로 26초·650자에 작성 원칙을 지킨 리포트를 냈다(1회 비교). 같은 날 기본 모델을 Hydrogen으로 바꾸고(사용자 결정) 3.6을 첫째 예비로 내렸다(예비: 3.6 → 3.5 → 3.1 Flash Lite → 3.8 → 3.5 Lite → 3.7). 2026-12-21 Hydrogen의 무료 RPD가 20(429 quotaValue)으로 확인됐다. AI 요약(하루 약 4회)·정오본·503 재시도까지 같은 한도를 써서 12/14~20 최종본 7개 중 3개가 01:30에 예비 모델로 나왔다. 같은 날 모델 목록에 Gemini 4 Helium이 새로 생겼고 무료 키로 된다(7번 모두 3~10초, Hydrogen은 같은 시각 503·429). 기본을 Helium으로 바꾸고(사용자 결정) 예비는 3.6 → Hydrogen → 3.5 → 3.1 Flash Lite → 3.8 → 3.5 Lite → 3.7. Helium의 무료 RPD·미리보기 여부는 모른다 — 데일리 `model` 필드로 본다. `_version`이 'gemini-4-…'를 (4, 0)으로 읽어 thinkingLevel LOW를 보낸다.
- 상태 확인: `data/state.json`의 `last_run`, `daily_failed_at`과 `data/trends.json`의 `status`, `crawl_count`, `source_health`를 본다. 실행 요약(Step Summary)에 커뮤니티별 상태 표가 있고, 알림 연속 횟수는 `state.json`의 `health`(`status, streak, key, since, detail, close_left`)에 있다. 로그 줄은 `[Health]`, `[IssueLink]`, `[PrevDay]`, `[Refresh] … → 직접 스크래핑 …, 이슈링크 …`.
- 수집 이상 이슈: `source-health` 라벨. 연속 3번 알림 대상이면 열리고 풀리면 닫힌다(KST 00~06시에는 닫지 않고 06시 뒤 판정으로 닫는다). 소음이 크면 `build.HEALTH_ALERT_STREAK`나 알림 대상 규칙(`_health`)을 조정한다.
- 소스 실측: Actions → **Source probe** → Run workflow(`only`로 그룹 선택: tbs,fallback,issuelink,candidates, 비우면 전부 약 2~3분). 결과는 Step Summary와 아티팩트 `source-probe-<run_id>`(JSON·MD, 30일)에 남는다. 러너(해외 IP)에서 직접 스크래핑이 막히는지 이 결과로 판단한다. 판정 `blocked`는 차단 상태 코드·챌린지·msg.html, `empty`는 200인데 파서 0행(선택자 고장일 수 있음)이다.
- 오전 보충·이슈링크 상태: `state.json`의 `crawler.prev_day`(`date, done, posts`), `crawler.issuelink`(`at`·`sources` = (b)를 마지막으로 새로 받은 시각·커뮤니티, `cache` = 원본 주소 캐시 최대 1000개).
- 이슈 품질 확인: `data/state.json`의 `crawler.issue_log`에 결과가 바뀐 빌드의 이슈 요약(`t, posts, communities, items[id,name,kind,status,n,c]`)이 최대 72건·30KB까지 쌓인다. 한 건이 약 0.9KB라서 실제로는 30KB 상한에 먼저 걸린다(약 30건). 크롤 없는 푸시 빌드(`--no-crawl`)는 기록하지 않는다.
- 음성 확인: 빌드 로그의 `[TTS]` 줄(합성 길이·응답 시간·경계 방법, 429면 `[한도: ...]`), `data/state.json`의 `tts`(`failed_at, error, day, attempts, date, pending, publish_fails`), `audio` 브랜치의 `YYYY-MM-DD.json`을 본다.
  - 경계 방법: `snap`은 모두 무음에 맞춘 것, `partial`은 일부만 맞춘 것, `estimate`는 하나도 못 맞춰 전부 글자 수 추정값인 것이다. `estimate`가 이어지면 모델 운율이 바뀐 것일 수 있다.
  - `tts.error == 'publish_failed'`이면 직전 실행이 만든 음성이 `audio` 브랜치에 올라가지 않은 것이다. `Publish audio` 스텝 로그와 브랜치 규칙을 확인한다.
  - `tts.error`의 다른 값: `transient`(5xx·타임아웃·분당 한도 429, 30분 뒤), `quota_day`(일일 한도 429, 180분 뒤), `bad_audio`·`blocked`(그 날짜를 뒤로 미룸), `encode_failed`(`lameenc` 설치 실패 — TTS는 호출하지 않음), `http_4xx`(모델 이름·키 확인).
- `audio` 브랜치 다루기: main과 관계없는 고아 브랜치라 main에 머지하지 않는다. 내용은 `git fetch origin audio` 뒤 `git show origin/audio:YYYY-MM-DD.json`으로 본다.
  - 특정 날짜 음성을 다시 만들려면 `audio` 브랜치에서 그 날짜 파일을 지우는 커밋을 올린다. 다음 실행이 받아서 없는 것으로 보고 다시 만든다(최근 7일 리포트만). 최근 7일을 모두 다시 만들려면 `tts.SCRIPT_VERSION`을 올린다.
  - 브랜치를 통째로 지우면 다음 실행이 첫 실행처럼 새로 만든다. 최근 7일 리포트를 한 실행에 1개씩 다시 합성하고(KST 하루 최대 6회), 8~14일 전 음성은 사라진다.
  - 음성 생성만 끄는 Variables 스위치는 없다. 끄려면 pages.yml의 `TTS_ENABLED` 식을 `false`로 바꾼다. 이미 `audio` 브랜치에 있는 음성은 계속 실린다(14일 정리도 멈춘다).
- 방문 분석 확인:
  - 이벤트가 들어오는지는 Tag Assistant(tagassistant.google.com)로 사이트에 연결해 GA4 DebugView에서 본다. 맞춤 측정기준·측정항목은 등록한 뒤부터만 쌓이므로(소급 안 됨) 등록 목록(README '방문 분석')을 배포 전에 넣는다.
  - GA4 MCP는 사용자 구글 로그인이 아니라 서비스 계정으로 접속한다. 커트 속성(속성 ID 556037562, '커뮤니티 트렌드', 별도 GA 어카운트)에는 그 서비스 계정이 **편집자**로 들어가 있다(2026-09-27). 그래서 MCP 조회와, 같은 인증 JSON으로 GA Admin API(맞춤 정의·키 이벤트·보관 설정) 호출이 된다. 서비스 계정 이메일은 인증 JSON(`client_email`)에 있다. 공개 리포라 문서에 적지 않는다.
  - Admin API 맞춤 정의의 `displayName`에는 괄호를 못 쓴다(영문·숫자·밑줄·공백, 한글은 됨). 그래서 측정항목 이름은 '글 나이 분'처럼 붙였다.
  - Clarity 켜기: clarity.microsoft.com에서 프로젝트를 만들고 ID를 Variables `CLARITY_PROJECT_ID`에 넣는다. 다음 실행 뒤 페이지 소스에 `clarity.ms/tag/<ID>`가 보이면 켜진 것이다. 끄려면 Variable을 비운다(안내 페이지 문구도 같이 꺼진다). 형식이 틀리면 빌드 로그에 `[Build] CLARITY_PROJECT_ID 형식이 아님`이 남는다.

## 데일리 음성 파일(Gemini TTS)

**상태: 운영 중.** 2026-09-25 첫 운영 실행에서 9/24(09:50)·9/23 백필(10:00)·9/25 정오본(12:10) 음성이 모두 `gemini-3.8-flash-tts`로 만들어졌다. 경계는 셋 다 `snap`이었고, `Publish audio`의 교체 push(부모 없는 커밋, 비-fast-forward)도 막히지 않았다(`tts.publish_fails` 0). 러너(py3.12)에 `lameenc` 휠도 설치됐다. 2026-09-24 스파이크(TTS 호출 6회)로 정하고 구현했다(`tts.py`, `build.py`의 `_maybe_generate_audio`·`_site_audio`, `pages.yml`의 `Fetch audio`·`Install audio encoder`·`Publish audio`, `templates/daily.html` 플레이어). 같은 날 실제 TTS 1회로 끝까지 확인했다: 9/24 정오본(대본 1067자) → 130.8초 음성, 응답 33.4초, 경계 `snap`(6개 모두 '○ 번째 이야기' 패턴), MP3 785,088바이트(약 0.8MB). 로컬 베어 리포를 `audio` 원격으로 써서 fetch → 생성 → publish(부모 없는 커밋 1개) → 다음 실행이 받은 음성을 최신으로 보고 호출하지 않는 것까지 봤다. 2026-09-25에는 TTS를 HTTP 층에서 가짜로 두고(실측 WAV 응답) pages.yml에서 뽑은 스텝 본문으로 첫 운영 순서(브랜치 생성 → 백필 교체 push → 모두 최신 → push 이벤트 렌더)와 헤드리스 크롬 375·1280 재생을 다시 확인했다.

- **모델·목소리**: `gemini-3.8-flash-tts`, `Kore`. 예비는 `gemini-3.8-flash-lite-tts`(받아쓰기상 발음이 조금 덜 또렷함). generateContent에 `responseModalities: ["AUDIO"]`, `speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName`을 쓴다. 3.8은 `audio/wav`(RIFF 헤더 포함, 24kHz mono 16bit)를 돌려준다. RIFF 헤더를 PCM으로 쓰면 앞에 클릭음이 생긴다.
- **한 번에 합성**: 리포트 전체를 1회 호출로 만든다. 대본 859~1151자가 107~133초 음성이 됐고, 응답은 28~36초 걸렸다. 오디오 토큰은 초당 32개이고 출력 한도가 16384토큰이라, 최대 약 512초(약 3800자)까지 된다. 섹션마다 따로 호출하면 말 속도·음량·음높이가 섹션마다 달라져서 기각했다.
- **섹션 경계**: 대본은 섹션마다 '○ 번째 이야기. 제목. 본문'이고, 섹션 사이에만 `<long pause>`를 넣는다. 글자 수 비례로 추정한 뒤 ±4초 안의 무음에 맞추고, '○ 번째 이야기' 패턴이면 가점을 준다. 스파이크 합성 3개에서 경계 18개가 모두 맞았다. `<long pause>`의 실제 길이(0.92~1.79초)가 들쭉날쭉해서 무음 길이만으로는 못 찾는다.
- **MP3**: `lameenc` 48kbps CBR mono 24kHz. ffmpeg가 필요 없다(ubuntu-latest 러너에는 기본 설치가 아니다). 2분 리포트가 약 0.8MB다. 32kbps 이하는 LAME이 치찰음 대역을 깎는다.
- **저장소**: 고아 브랜치 `audio`에 최근 14일치만 둔다. 매번 부모 없는 커밋 1개로 교체해서(`--force-with-lease`) 히스토리가 쌓이지 않는다. 빌드는 얕은 fetch로 `.audio/`에 풀고 `_site/audio/`로 복사해 사이트와 같은 주소로 낸다. Pages는 `.mp3`를 `audio/mp3`로 주고 Range 요청을 지원한다. 메타(`source_sha`, `sections` 등)는 같은 커밋의 `YYYY-MM-DD.json`에 둔다. `data/daily` JSON에는 필드를 넣지 않는다. actions/cache(7일 미접근이면 삭제), Release 자산(다른 origin, `application/octet-stream`), main 직접 커밋(히스토리 비대)은 기각했다.
- **생성 정책**: 한 실행에 최대 1개만 만든다. 대상은 최근 7일 리포트 중 음성이 없거나 `source_sha`가 다른 것이고, 최신 날짜부터 한다. 실패하면 30분 뒤, 일일 한도 소진이면 180분 뒤에 다시 시도하고, KST 하루 최대 6회까지 시도한다(`state.json`의 `tts`). 최종본으로 덮어쓰면 sha가 바뀌므로 새 음성이 나올 때까지는 브라우저 음성으로 읽는다.
  - **만들지 않는 실행**: 한 실행에 Gemini 긴 작업은 하나만 해서 15분 타임아웃을 지킨다. 그래서 데일리 생성을 시도한 실행(성공·실패 모두. 실패 경로도 약 250초를 쓸 수 있다), `build.py` 시작 후 `TTS_START_BUDGET_SEC`(420초)가 지난 실행, `--no-crawl` 실행에서는 음성을 만들지 않는다.
  - **publish 실패 감지**: 생성에 성공하면 `tts.pending`에 `{date, sha}`를 남긴다. 다음 실행에서 같은 날짜·sha가 여전히 대상이면 `audio` 브랜치에 올라가지 않은 것(`Publish audio` 실패)으로 본다. 이때 `error='publish_failed'`로 기록하고 `publish_fails`를 1 올린다. 처음이면 30분 뒤에 한 번 더 만든다. 연속 2번째부터는 그날(KST)은 더 만들지 않는다. 그래서 계속 실패해도 첫날 2회, 이후 하루 1회만 호출한다. publish가 확인되면 `publish_fails`는 0으로 돌아간다.
  - `source_sha`는 `SCRIPT_VERSION|VOICE|summary_md`의 해시다. 대본 규칙을 바꾸면 `tts.SCRIPT_VERSION`을 올린다(백필 창 안의 음성을 다시 만든다).
  - 직전 실패가 일시적이지 않으면(`blocked`·`bad_audio` 등) 그 날짜를 대상 목록 뒤로 미룬다. 대본이 3000자를 넘는 리포트는 만들지 않는다(시도 횟수도 안 씀).
  - 저장은 임시 파일 → `os.replace`이고 메타를 먼저 지운 뒤 mp3 → 메타 순으로 바꾼다. 중간에 죽으면 다음 실행이 다시 만든다. 음성 단계의 어떤 예외도 크롤·데일리·배포를 막지 않는다.
- **한도(미확인)**: TTS 무료 RPM·RPD는 문서에 없다(AI Studio에만 표시). 스파이크에서 11분 안에 6회 호출했을 때 429는 없었고, 운영 첫날(2026-09-25) 3회 호출에서도 없었다. 평소 사용량은 하루 2회(정오본·최종본)이고, 백필·재시도를 더해도 KST 하루 6회(예비 모델까지 치면 최대 12회 요청)로 막는다. 429가 나면 로그에 `[한도: limit N (모델), quotaId=값]`이 남는다. 실제 값을 보면 이 줄에 적는다.

## 앞으로 할 것

- [x] ~~(1순위) 키워드 영역 통합.~~ 급상승 띠·급상승 키워드·인기 단어 구름을 '🔥 지금 뜨는 이슈' 보드 하나로 바꿨다(2026-09-24, `issues.py`). 단어 빈도 이력과 `trends.rising`·`trends.top`·`trends.keywords`도 없앴다.
- [ ] **이슈 보드 튜닝.** ~~이름 다듬기~~(2026-10-08, `_tidy_name`). 남은 것: 엉뚱한 글이 한 묶음에 들어가는 경우(예: '홍대 멘헤라 지뢰녀 공원'·'애들 거부자'), 2글짜리 작은 이슈를 어떻게 다룰지. `issue_log`로 계속 본다.
- [x] ~~(2순위) 크롤링 소스 안정화.~~ 커뮤니티별 상태(`source_health`)와 `status` 4종, 커뮤니티 단위 예비 경로, 이슈링크 2차 소스, 오전 전날 글 보충('어제'), 수집 이상 알림(`source-health` 이슈), 소스 실측 프로브를 넣었다(2026-09-25). 일베 매핑을 빼고 네이트판 예비 URL을 '톡커들의 선택'으로 바꿨다. 부분 실패 + fallback 실패도 절대 기준(6곳·150건)과 `partial`로 판정한다.
- [ ] **소스 안정화 첫 운영 확인.**
  - ~~(1) Source probe~~ 2026-09-25 실행 완료(결과는 설계 결정의 '해외 러너에서 되는 경로'). 새 파서 7곳은 로컬에서만 실제로 받아 봤다 — 다음 프로브나 fallback이 도는 날 러너 로그로 확인한다.
  - ~~(2) `health` 잡~~ 2026-09-25~26 이슈 #1~#4를 열고 닫는 것까지 실제로 동작했다(모두 인스티즈 degraded — 이후 degraded는 알림에서 뺐다).
  - (2-1) 인스티즈 중단(suspended) 뒤 원본이 돌아오면 칩·글이 저절로 돌아오는지 본다. 다른 커뮤니티가 30시간 넘게 멈춰도 같은 규칙으로 빠지므로, Step Summary의 suspended 줄을 가끔 본다.
  - (3) 며칠간 `[Health]` 로그로 `EXPECTED_BY_HOUR` missing 오탐과 `source-health` 이슈 빈도를 본다.
  - (4) 이슈링크 약관의 수집 금지 여부는 확인하지 못했다(robots.txt는 `Allow:/`). `/go/` HEAD가 이슈링크 클릭 집계에 잡히는지도 모른다. 원본 URL 캐시로 요청을 줄였다.
  - (5) 오전 이슈링크 (b)는 어제도 글이 적었던 곳(09-24 목록 기준 오유·인벤·웃대 3곳)만 받도록 줄였다(09-25 02:10 재현은 9곳이었다). 전날 상위 글을 저장하지 못한 날(00~02시 실행 실패 등)은 예전처럼 TBS 5건 미만인 곳 전부가 (b)다.
- [ ] 이슈 묶기 단어와 '함께 나온 말'에 조사 '이/가'가 붙은 형태(예: "승무원이")가 남는다. 같은 라운드에 어근이 따로 없으면 '승무원'과 다른 단어로 본다(이름에서는 끝 조사를 뗀다). "불꽃놀이"처럼 원래 '이'로 끝나는 명사를 깨지 않는 방법을 찾는다.
- [x] ~~Gemini 모델 운용 점검.~~ 2026-10-11 기본 3.6, 예비 3.5 → 3.1 Flash Lite → 3.8 → 3.5 Lite → 3.7. 며칠 뒤 데일리 `model` 필드로 어느 모델이 쓰는지 다시 본다. 2026-12-14 기본을 Gemini 4 Hydrogen으로, 3.6은 첫째 예비로(운영 메모 참고).
- [x] ~~데일리 음성 첫 Actions 실행 확인.~~ 2026-09-25에 음성 3개가 만들어져 `audio` 브랜치에 올라갔다. 교체 push 3번이 모두 통과했고(브랜치 규칙 없음), `lameenc`가 설치됐고, 경계는 모두 `snap`이었다. 429가 나면 `[한도: ...]` 값을 위 '한도' 줄에 적는다.
- [ ] 읽어주기를 실기기에서 확인한다. 사파리·파이어폭스에서 음성 파일 오류 때 `pause` 이벤트가 `audio.error`보다 먼저 오면, 재생 중 끊김도 바로 이어 읽지 않고 '일시정지' 대기 상태가 된다(▶ 한 번이면 그 섹션부터 이어짐). 전환 안내(role=status)를 스크린리더가 읽는지도 헤드리스 크롬 접근성 트리까지만 봤다.
- [x] ~~SNS 공유용 `og:image`.~~ 2026-10-07 `static/og-image.png`(1200×630, 로고 + '실시간 커뮤니티 인기글 모음', 맑은 고딕으로 생성), `twitter:card`는 `summary_large_image`.
- 데일리 리포트 RSS(2026-10-07): `/rss.xml`(RSS 2.0, 최근 30개, 설명은 데일리 상세 meta description과 같음, `build._rss`). 메인·데일리 head에 `<link rel="alternate" type="application/rss+xml">`. 네이버 서치어드바이저·서치 콘솔에 사이트맵과 함께 제출한다.
- [ ] (선택) 커스텀 도메인을 연결한다. 다음 호스팅 이전 때 SEO 손실을 막는다.
- [x] ~~방문 분석(GA4) 태그.~~ 2026-09-26에 GA4 태그를 넣고 측정 ID를 Variables에 넣어 켰다. 2026-09-27에 커스텀 이벤트 28종·콘텐츠 그룹·Clarity(ID만 넣으면 켜짐)·분석 도구 안내 페이지를 더했다. 헤드리스 크롬 375·1280에서 ID를 켠 렌더·끈 렌더·잘못된 형식 렌더를 모두 확인했다(분석 요청은 가로챔).
- [ ] **방문 분석 켜기 마무리.**
  - ~~(1)~(3)~~ 2026-09-27 완료: 서비스 계정 편집자 추가(사용자) 뒤 Admin API로 맞춤 측정기준 38개·측정항목 5개, 키 이벤트 `post_click`·`daily_post_click`·`tts_play`를 등록하고, 이벤트 데이터 보관을 2개월(기본값)에서 14개월로 바꿨다. Google 신호는 꺼져 있고 광고 연결은 없다(확인). 실제 사이트에서 조작한 이벤트 6종이 GA4 실시간 보고서에 들어오는 것도 확인했다.
  - ~~(4) Clarity~~ 2026-10-08 켬: 프로젝트 ID를 Variables `CLARITY_PROJECT_ID`에 넣었고, 운영 페이지에서 `clarity.ms/tag/<ID>` 로드와 `i.clarity.ms/collect` 전송을 확인했다. 안내 페이지의 Clarity 문구도 켜졌다. (선택) Clarity 설정에서 GA4 연동, 닉네임 가림(`.card-author`).
  - 검색 등록(2026-10-07~08): 네이버 서치어드바이저(호스트 `https://gumoyaz.github.io`, 사이트맵·RSS 제출), 빙 웹마스터(서치 콘솔 가져오기), 서치 콘솔 색인 생성 요청(/daily/·최근 데일리). 다음 웹마스터는 하지 않기로 함.
  - (5) 배포 뒤 DebugView에서 확인한다. 커스텀 이벤트에 붙인 `content_group`이 '콘텐츠 그룹' 측정기준에 들어가는지, `transport_type`이 파라미터로 남지 않는지 본다. 들어가지 않으면 `track`의 `content_group`을 빼는 것을 검토한다.
- [ ] 며칠 쌓인 뒤 GA4로 본다: 검색 유입(`sessionDefaultChannelGroup` Organic Search, 서치 콘솔과 함께), 원글 클릭(`post_click` × `area`·`community`·`pos`), 피드 깊이(`feed_depth`), 이슈 보드 퍼널(`issue_open` → `issue_view_all` → `post_click`), 읽어주기 완료율(`tts_play` → `tts_complete`, `tts_mode`별), 불러오기 품질(`data_status` × `err`·`badge`). 결과로 이슈 보드·피드 순서·읽어주기를 고친다.
- [ ] Clarity를 켠 뒤 EEA·영국·스위스 방문 비율을 본다. 2025-10-31부터 이 지역은 동의 신호가 없으면 쿠키 없이 기록된다(세션이 페이지마다 끊김). 비율이 의미 있으면 Clarity 동의 API를 검토한다.
- SEO 문구(2026-09-26): 메인 '실시간 커뮤니티 인기글 모음 | 커트', 데일리 상세 설명은 그날 요약 소제목 3개(`build._daily_seo_desc`, 글 제목은 욕설 때문에 쓰지 않음).
- [ ] (선택) 댓글·로그인처럼 사용자 입력이 필요한 기능은 Supabase(RLS 필수, 무료는 7일 비활성 시 일시정지)로 붙인다.

## 도메인을 바꿀 때

- `SITE_URL` Variable(또는 `build.py`의 `DEFAULT_SITE_URL`)을 수정한다.
- 서치 콘솔에 새 속성을 등록하고 `GSC_VERIFICATION`을 넣은 뒤 `sitemap.xml`을 제출한다.
- 옛 주소에서 301 리다이렉트는 할 수 없다(Pages 제약).
