# QA Report — 2026-12-20 (보내기 전 최종 검토 · 파일/코드/문서 기준)

> 대상: 서주완 ♡ 최윤경 / 2027-04-17(토) 오전 11시 / 파티움하우스 수원 2층 그레이스켈리홀
> 입력: `index.html`(468줄), `style.css`(1559줄), `script.js`(1345줄), `firestore.rules`, `images/` 18개, `audio/bgm.mp3`, `_workspace/01~05`, 이전 리포트(2026-11-21)
> 범위: 이번 회차는 역할 분담으로 **브라우저 도구 미사용**(오케스트레이터가 실기기형 버튼 테스트 담당). curl·node·python·git 으로만 검증했고, **파일은 이 리포트 외에 수정하지 않았다.**

## 요약

- **전체 결과: FAIL (1건, 경미)** — 하객에게 나가는 정보(이름·함자·서열·일시·장소·주소·계좌·교통편·공유 문구)는 전부 일치한다. 유일한 FAIL은 이전 글꼴 잔재 `Nanum Myeongjo` 가 style.css:21 대체 글꼴 목록에 남은 것(한 줄 삭제로 해결).
- 배포본 = 로컬: HEAD·origin/main 동일(385da33), 배포된 index/style/script·이미지 18개·bgm 전부 바이트 단위 동일.
- 방명록: 거부되어야 할 요청 13건 모두 403. 목록 읽기(limit 20) 200, 현재 글 0개. 통과하는 쓰기 요청은 보내지 않았다(테스트 후에도 0개 확인).

| 카테고리 | PASS | FAIL | WARNING |
|----------|------|------|---------|
| 1. 정보 정합성 | 21 | 1 | 1 |
| 2. 계좌 | 5 | 0 | 0 |
| 3. 자산 | 6 | 0 | 2 |
| 4. 배포본 = 로컬 | 4 | 0 | 0 |
| 5. 코드 건전성 | 6 | 0 | 7 |
| 6. 접근성·가독성 | 8 | 0 | 4 |
| 7. 방명록 보안 | 4 | 0 | 2 |
| 8. 공개 저장소 | 3 | 0 | 0 |
| 9. 문서 상태 | — | — | 6 |

- 회귀: 없음. 이전 리포트 WARNING 중 해결된 것 — og:image 절대 URL, 보조 버튼 테두리 대비(#7A8445 3.90:1), 05 문서 제목 예시 이름, README 데모 주소. 남은 것 — `TARGET_HOUR` 죽은 상수, 키보드로 갤러리 사진 확대 불가, 예식 후 D+ 문구, PNG 용량. 이전에 QA가 넣은 `@media (max-height: 760px)` 히어로 보정은 유지됨(style.css:1517-1521).

### 실행한 자동 검증 (출력 요약)

```
node --check script.js                         → OK
HTML 파서: 미닫힘 0, 잘못된 닫힘 0, 중복 id 0     CSS 중괄호 322/322
script.js 의 #id 선택자 → 전부 index.html 에 존재
잔재 grep (김민준|박서연|인터컨티넨탈|2026.10|오후 2시|가을|장미|Pretendard|Nanum|rsvp|tmap|
          gallery-placeholder|share-card.png|share-card-2|TODO|console.log)
          → style.css:21 "Nanum Myeongjo" 1건, 나머지 0
계좌 6행: digits(\D 제거) === data-copy → 6/6 MATCH, aria-label 에 이름 포함 6/6
로컬 참조 21개 → 21/21 존재 | <img> width/height vs 실제 픽셀 17/17 일치
배포 curl: / · index · style.css?v · script.js?v · bgm · images 18개 → 전부 200
배포 vs 로컬 diff(줄바꿈 무시): index/style/script SAME, images 18 + bgm md5 SAME
달력: 2027-04-01 = 목(4), 04-17 = 토(6) | D-day(2026-12-20 기준) = 118
Firestore: runQuery limit20 200(글 0) / 거부 테스트 13건 403
git: HEAD = origin/main = 385da33, 미추적 print/ 만 | .env → .gitignore:3, 이력에 없음, sk-/AIza 패턴 0
```

## 1. 정보 정합성

| 항목 | 확정 값 | HTML/JS 값 (위치) | 결과 |
|------|---------|-------------------|------|
| `<title>` | 주완 ♡ 윤경 — 2027.04.17 | index.html:7 동일 (카피 page_title 일치) | PASS |
| meta description | 서주완 최윤경… 2027년 4월 17일 토요일 오전 11시, 파티움하우스 수원 2층 그레이스켈리홀 | index.html:9 (카피 일치) | PASS |
| og:title / twitter:title | 서주완 ♡ 최윤경 결혼합니다 | :13, :21 | PASS |
| og/twitter description | 2027년 4월 17일 토요일 오전 11시 · 파티움하우스 수원 2층 그레이스켈리홀 | :14, :22 | PASS |
| og:image / twitter:image | images/share-card-3.png (절대 URL) | :15, :23, 실제 1200×630 = meta :16-17 | PASS |
| og:url | https://joowop.github.io/wedding-letter/ | :18 | PASS |
| 히어로 | SAVE THE DATE 04 . 17 . 2027 / 서주완 & 최윤경 / 일시·장소 | :70-78 | PASS |
| 신랑 소개 | 서정표 · 이순영 의 장남 / 서주완 | :112-113 | PASS |
| 신부 소개 | 최상덕 · 김순옥 의 차녀 / 최윤경 | :120-121 | PASS |
| 영문 이름 | 없음 | 0건 | PASS |
| 달력 | APRIL 2027, 17일(토) 강조 | :139 caption, script.js:380-399 (1일=목, 17=토 `today sat`) | PASS |
| D-day | 2027-04-17 기준 | script.js:17 `TARGET_DATE_STR`, 자정 기준 일수 → 118(오늘) | PASS |
| D-day 보조 캡션 | 일시·장소 | :149-151 (카피 calendar_message 일치) | PASS |
| 오시는 길 이름·홀·주소·지번 | 파티움하우스 수원 / 2층 그레이스켈리홀 / 효원로 289 / 인계동 1124-5번지 | :298-301, :320 | PASS |
| 자가용·주차·지하철 | 카피 02:71-87 | :318-329 (문구 일치, "10번출구"→"10번 출구" 띄어쓰기만) | PASS |
| 시내버스 4노선 | 13-1·92-1 / 51 / 80·81 / 81 + 하차 정류장·출구 | :332-353 전부 일치 | PASS |
| 시외버스 6노선 | 3007·3002 / 7000·7001 / M5342(61번 환승) / 4000 | :357-390 전부 일치 | PASS |
| 섹션 순서 | hero, greeting, couple, calendar, account, gallery, venue, guestbook, share | :61→431 동일, RSVP 없음 | PASS |
| 카피 섹션 사용 | greeting, account_message, gallery_message, guestbook_message, share_message | :93-100, :160-164, :238-241, :399-403, :434-436 | PASS |
| 카카오 공유 | title/desc = 카피 kakao_share, 이미지 share-kakao-3.png | script.js:14-16 (800×800 = :1026-1027 imageWidth/Height) | PASS |
| 푸터 | 2027 . 04 . 17 / 주완 & 윤경 | :446-447 | PASS |
| 글꼴 | Gowun Batang(400/700) + Allura + Cormorant | index.html:28 링크는 정확. **style.css:21 `--font-ko` 대체 목록에 "Nanum Myeongjo" 잔존** | **FAIL** |
| 예식 후 문구 | 카피: "함께 걸어가는 {n}번째 날" | script.js:419 "함께 걸어가는 날 +" | WARNING (예식 다음 날부터만 보임, 이전부터) |

## 2. 계좌

| 항목 | 결과 | 근거 |
|------|------|------|
| 6행 표시 번호 숫자만 = `data-copy` | PASS | 서주완 110610845780 / 서정표 3510303626543 / 이순영 3520618839013 / 최윤경 3021980173261 / 최상덕 110432250485 / 김순옥 9002139589681 — 6/6 MATCH (index.html:172-225) |
| 예금주·은행명 | PASS | 신한은행·농협·농축협·NH농협은행·신한은행·새마을금고, 확정 표와 동일 |
| 복사 버튼 이름 | PASS | aria-label "신랑 아버지 서정표 계좌번호 복사" 형식, 보이는 글자 "복사" 포함(2.5.3 충족) |
| `setupCopy` 숫자만 복사 | PASS | script.js:868 `.replace(/\D/g, '')` 후 `copyText` (clipboard → execCommand 폴백) |
| 주소 복사는 문자열 그대로 | PASS | script.js:881-890 `btn.dataset.copyText` 그대로, index.html:314 "경기 수원시 팔달구 효원로 289" |

## 3. 자산

| 항목 | 결과 | 근거 |
|------|------|------|
| 로컬 참조 존재 | PASS | index.html 20개 + script.js 1개(share-kakao-3.png) 전부 존재. style.css 는 로컬 url() 없음 |
| `<img>` width/height = 실제 픽셀 | PASS | 17/17 (hero 1024×1280, divider 1536×512, corner 1024², gallery 11장 각 실측값, venue-map 1122×838) |
| alt | PASS | 장식 이미지는 aria-hidden, 사진·약도는 의미 있는 alt, lightbox img 는 열 때 alt 주입 |
| 배포본 200 | PASS | /, index.html, style.css?v=20261220e, script.js?v=20261220e, audio/bgm.mp3(audio/mp3), images 18개 전부 200 |
| 외부 의존성 HTTPS·200 | PASS | Google Fonts CSS, Kakao SDK 2.7.2, Firestore REST 모두 HTTPS, 200 |
| 공유 이미지 크기 | PASS | share-card-3.png 1200×630(1.24MB), share-kakao-3.png 800×800(1.14MB) |
| 미참조 파일 | WARNING | `images/og-thumbnail.png`(1.49MB) — 어디서도 참조 안 함. 지워도 되고 둬도 동작 영향 없음 |
| 페이지 무게 | WARNING (하객 체감 가능) | 첫 화면 hero-illustration.png 1.70MB(fetchpriority high) + floral-corner 1.17MB + floral-divider 0.76MB, 그리고 `<audio preload="auto">`(index.html:41)로 bgm.mp3 2.73MB 를 재생 여부와 무관하게 즉시 받음. 모바일 데이터에서 첫 화면이 늦고 데이터 소모가 큼. 제안: preload="metadata"(재생 시작은 지금 로직 그대로), PNG 3장을 WebP/JPEG 로 변환 |

## 4. 배포본 = 로컬

| 항목 | 결과 | 근거 |
|------|------|------|
| git status | PASS | `?? print/` 만 (의도됨) |
| HEAD = origin/main | PASS | fetch 후 둘 다 385da33 |
| index/style/script 내용 | PASS | 배포본 curl → `diff --strip-trailing-cr` 동일 (31581/44528/53865 bytes) |
| 이미지·음악 | PASS | 18개 + bgm md5 동일. Pages `cache-control: max-age=600`, css/js 는 `?v=20261220e` 로 캐시 우회 |

## 5. 코드 건전성

| 항목 | 결과 | 근거 / 제안 |
|------|------|-------------|
| `node --check` | PASS | |
| HTML 태그 균형·중복 id | PASS | 미닫힘 0, 중복 id 0 |
| CSS 중괄호 | PASS | 322/322 |
| 없는 요소를 찾는 선택자 | PASS | script.js 의 #id 전부 존재, 클래스 선택자도 정적 HTML 또는 JS 생성 요소 |
| console.log·TODO | PASS | 0 |
| reduced-motion 분기 | PASS | 무한 애니메이션 6종(meshDrift·branchSway×2·kenBurns·scrollBounce·eqBounce) 모두 style.css:1532-1557 에서 정지, 캔버스는 script.js:97 에서 미생성, 자동 넘김 :496, lightbox 넘김 :672 즉시 전환 |
| 죽은 코드 | WARNING | script.js:18 `TARGET_HOUR`(미사용, 이전부터), :522 `const w`(미사용), :822 `window.openLightbox`(지역 함수 :837 만 사용), :10 "PLACEHOLDERS — 실제 운영 시 채워주세요" 주석(이미 채워짐), index.html:138 `table data-target`(JS 는 상수 사용). 동작 영향 없음 |
| lightbox: 넘김 애니메이션 중 추가 스와이프 | WARNING (하객 체감 가능) | `slideTo` 는 `sliding` 동안(약 400ms) 무시(:668)하는데, touchmove(:766-768)는 그 사이에도 `img.style.transform = translateX(dx)` 를 쓰고 touchend(:790-796)는 `slideTo` 가 무시돼도 바로 return 한다. 빠르게 연속으로 넘기면 사진이 끈 만큼 옆으로 밀린 채 멈춰 있다(다음 터치 때 풀림). 제안: :760 분기 맨 앞에 `if (sliding) return;` 을 넣어 애니메이션 중에는 손가락이 사진을 잡지 않게 하거나, :790 분기에서 `if (sliding) { img.style.transform = ''; ... return; }` 처리 |
| lightbox: 확대 이동 가장자리 | WARNING (경미) | :756-759 는 `panStart` 기준으로 origin 을 계산하고 `clampPan` 이 잘라낸다. 가장자리 너머로 끌다 반대로 돌아오면 넘어간 거리만큼 사진이 움직이지 않는 "끈적한 가장자리" 구간이 생긴다. 제안: :759 `setTransform()` 직후 `panStart = { x: t.clientX - originX, y: t.clientY - originY }` 로 기준을 다시 잡기. 화면 회전 시 재클램프 없음(경미) |
| lightbox 기타 논리 | PASS (확인) | single 모드: 축이 항상 'y'(:764), 화살표 무시(:696), 카운터 숨김 — 올바름. 확대 상태 더블탭: 1배로 복귀·origin 0(:730-733) — 올바름. 두 손가락 이후 남은 한 손가락은 끝까지 무시(:754, :777-787), touchcancel 정리(:813) — 올바름 |
| 갤러리 본문 스와이프 축 고정 없음 | WARNING | script.js:519-535 는 세로 스크롤 중 손가락이 옆으로 50px 넘게 흔들리면 사진이 넘어간다(lightbox 와 달리 축 고정 없음, 이전부터). 제안: lightbox 와 같은 방식으로 처음 8px 이동 방향 고정 |
| 키보드로 갤러리 사진 확대 | WARNING (이전부터) | :552-555 는 ←/→ 만 처리. 제안: `if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openLightbox(idx); }` |
| 링크 복사 폴백 | WARNING (하객 체감 가능) | :1006 `navigator.clipboard.writeText(location.href)` 만 사용 — 계좌 복사와 달리 execCommand 폴백이 없어, clipboard API 가 막힌 인앱 브라우저에서 "복사에 실패했습니다". :1043-1044 최종 폴백은 결과를 기다리지 않고 성공 토스트를 띄움. 또 `location.href` 라 해시·쿼리(#venue 등)가 붙은 주소가 복사될 수 있음. 제안: 두 곳 모두 `copyText(SHARE_URL)` 결과로 토스트 분기, :1039 `url: SHARE_URL` |
| 데스크톱 lightbox 이전/다음 | WARNING (경미) | 마우스 사용자는 lightbox 안에서 사진을 넘길 버튼이 없음(키보드 ←/→ 만). 모바일 하객에겐 무관 |

## 6. 접근성·가독성

| 항목 | 결과 | 근거 |
|------|------|------|
| 노랑·연두 글자색 | PASS | `color:` 선언에 primary/secondary/#F2C230/#B4C77A 사용 0건(면·테두리·포커스링에만). hover 노랑 면 위 브라운 7.68:1 |
| 대비 | PASS | text/bg 12.45, muted/bg 5.39, muted/surface 4.95, accent/bg 5.60, accent/surface 5.14, 올리브 버튼 위 크림 5.60(눌림 #4F5A24 7.21), 버스 태그 5.60, lightbox 카운터 약 6.1 |
| 13px 미만 한글 | PASS | 13px 미만은 style.css:168 `.section-eyebrow` 12px, :310 `.hero-savedate` 11px 두 곳뿐이고 둘 다 영문 |
| heading 계층 | PASS | h1(히어로) → h2 ×8 → h3(오시는 길 5개) |
| 버튼·링크 이름 | PASS | 음악·복사·지도·주소 복사·공유·갤러리 이전/다음·lightbox 닫기·약도 카드 모두 이름 있음 |
| lightbox 모달 | PASS | role=dialog, aria-modal, 포커스 트랩(닫기 1개), Esc, 닫으면 포커스 복귀 |
| D-day 낭독 | PASS | aria-live + 카운트업 중 aria-busy |
| reduced-motion | PASS | 5번 표 참고 |
| 계좌 버튼 좁은 폭 넘침 위험 | WARNING (확인 요청) | `.acc-group summary` 는 `white-space: nowrap`(style.css:990), 축소 규칙은 `max-width: 340px` 에만 있음(:1042-1045). 341~359px 폭(예: 갤럭시 Z 폴드 커버 화면 약 344px)에서 아이콘+"신랑측 계좌번호"(17.5px)+"눌러서 보기 ⌄"(14.5px)의 추정 폭 약 260px 이 사용 가능 폭 약 250px 을 넘을 수 있음. 펼친 행의 `.acc-digits` nowrap 번호(17.5px)도 같은 폭에서 빠듯함. 브라우저로 344px 확인 요청. 넘치면 :1042 조건을 `max-width: 360px` 으로 |
| `<details>` "눌러서 보기/접기" 낭독 | WARNING (경미) | 숨는 쪽이 display:none 이라 중복은 없음. 다만 이름이 "신랑측 계좌번호 눌러서 보기, 접힘" / "… 접기, 펼침" 처럼 상태를 두 번 말함. 제안: index.html:168, :204 의 `.acc-see` 에 `aria-hidden="true"` (네이티브 펼침 상태로 충분) |
| 음악 버튼 상태 표현 | WARNING (경미) | script.js:938-939 가 aria-pressed 와 label("재생"↔"일시정지")을 함께 바꿔 "배경음악 일시정지, 눌림" 처럼 읽힘. 제안: label 을 "배경음악"으로 고정하고 aria-pressed 만 토글 |
| 계좌 버튼 포커스 링 | WARNING (경미) | style.css:1008 노랑 3px 링이 offset 2px 로 크림 위에 그려져 1.62:1(올리브 대비는 3.46:1). 키보드 사용자만 해당. 제안: `outline-color: var(--color-text)` 또는 offset 0 |

## 7. 방명록 보안

규칙(firestore.rules) 재검토: get 허용, list 는 limit ≤ 50, create 는 필드 3개 정확히·이름 1~20자·내용 1~300자·`createdAt == request.time`, update/delete 거부, 그 외 경로 전부 거부. 의도대로다.

| 요청 (실서버) | 기대 | 결과 |
|---------------|------|------|
| runQuery guestbook limit 20 (페이지와 동일) | 200 | **200, 현재 글 0개** — PASS |
| runQuery limit 51 / limit 없음 / GET 목록 / 다른 컬렉션(users) 조회 | 403 | 403 ×4 — PASS |
| 생성: 이름 21자 / 빈 메시지 / 메시지 301자 / 임의 날짜(2027-04-17) / createdAt 없음 / 추가 필드 / 이름이 숫자 / 다른 컬렉션(notes) | 403 | 403 ×8 (PERMISSION_DENIED) — PASS |
| 삭제(guestbook, 존재하지 않는 id) | 403 | 403 — PASS (`delete: if false` 가 존재 여부와 무관하게 거부) |
| 기존 문서 수정 | 403 | **미실행** — 글이 0개라 대상 문서가 없음. 규칙상 `update: if false` |
| 테스트 후 글 개수 | 0 | 0 (흔적 없음) |
| 공백만 있는 이름·메시지 | — | WARNING: 페이지는 trim 후 검사(script.js:1238-1253)하지만 규칙은 `size() >= 1` 만 봐서 API 직접 호출로는 "   " 글이 가능. 제안: 규칙에 `&& request.resource.data.name.matches('.*\\S.*')`(message 도 동일) |
| 서버측 도배 제한 | — | WARNING: 30초 쿨다운은 브라우저 localStorage 기준(:1257)이라 우회 가능. 문제 글은 Firebase 콘솔에서 삭제하는 운영 방식(규칙 주석)으로 수용 가능. 예식 전후로 가끔 확인 권장 |

## 8. 공개 저장소

| 항목 | 결과 | 근거 |
|------|------|------|
| `.env` 제외 | PASS | `git check-ignore -v .env` → `.gitignore:3:.env`, `git log --all -- .env` 이력 0 (파일 내용은 열지 않음) |
| `sk-` 긴 키 패턴 | PASS | 추적 파일 0, 커밋 이력 전체 0 |
| 기타 키 패턴 | PASS | `AIza…` 0. 카카오 JS 키(script.js:12)·Firebase 프로젝트 ID(:1053)는 공개 가능한 값 |

## 9. 문서 상태 (수정하지 않음, 목록만)

- WARNING `_workspace/01_concept-director_concept-sheet.md` — :80 "갤러리 (5장…)", :85 "갤러리 사진 5장 placeholder", :55·:88·:95·:155 Nanum Myeongjo/Pretendard 글꼴, :58·:112·:148·:169 RSVP, :131-138·:167 이미지 9장·gallery-placeholder. 섹션 순서(:74-83)는 현재와 일치. :38 korean_serif 는 Gowun Batang 으로 갱신돼 있어 문서 안에서 서로 모순.
- WARNING `_workspace/02_copy-writer_copy.md` — :16 한글 보조 "(Nanum Myeongjo)", :176-199 rsvp_message·RSVP 폼 라벨 잔존, :216 방명록 placeholder "축하의 마음을 한 줄 남겨주세요" ≠ 페이지 "축하의 마음을 남겨 주세요"(index.html:414), :222 "비밀번호 (4자리 — 수정/삭제용)" 필드는 페이지에 없음, :288 공유 헤더 "청첩장 공유하기" ≠ 페이지·:339 "청첩장 공유", :269 D+ 문구 ≠ script.js:419.
- WARNING `_workspace/03_image-artist_manifest.md` — :17-21 gallery-placeholder-1~5 가 "성공"으로만 표기(파일은 삭제됨), :22 og-thumbnail 용도가 "og:image·카카오 공유"로 남음(실제는 share-card-3.png / share-kakao-3.png, og-thumbnail 은 미참조), :16 floral-corner 용도 "rsvp 카드 코너", share-card-3·share-kakao-3 생성 기록이 표에 없음.
- WARNING `_workspace/04_motion-designer_motion-spec.md` — :90 `.rsvp` 섹션, :525·:644·:693 RSVP, :674 "이미지 6장 이하", :802 "갤러리 5장 … 2~5장 lazy", :808 "한글 폰트 (Nanum Myeongjo) 서브셋".
- WARNING `_workspace/05_frontend-developer_summary.md` — :3 갱신 일자 2026-11-21, :14 index.html 386줄(현재 468), :18 외부 의존성 Nanum Myeongjo·Pretendard, :80-84 줄 번호 낡음(약도 225-231 → 현재 304-309, 갤러리 167-201 → 244-286, 계좌 313-367 → 167-231, 방명록 script.js:936-1187 → 1093-1299, style.css:1075-1195), :105 og-thumbnail 로 바꾸라는 배포 안내(이미 share-card-3 사용), :135 카운터 "Pretendard 12px"(현재 Gowun 13px), :136 약도 안내 "12px muted"(현재 14px 700 본문색), :195 "예금주 / 은행 / 계좌번호 세 줄"(현재 마크업은 이름 줄 + 은행·번호 한 줄).
- WARNING `CLAUDE.md` 변경 이력 — 2026-11-22 Gowun Batang 교체, 2026-12-20 섹션 순서·계좌 버튼·lightbox 변경이 기록되지 않음(하네스 문서, 정보성).

## 발견된 이슈와 수정 제안

### FAIL (보내기 전 수정)
- [ ] **style.css:21** 이전 글꼴 잔재 `"Nanum Myeongjo"` 가 `--font-ko` 대체 목록에 남음. Google Fonts 가 늦거나 막힐 때 나눔명조가 설치된 기기에서는 확정 글꼴(고운바탕 하나)과 다른 글꼴로 보일 수 있다. → `--font-ko: "Gowun Batang", "Apple SD Gothic Neo", "Malgun Gothic", serif;` 로 한 단어 삭제. 수정 후 `?v=` 값 갱신(index.html:30).

### WARNING — 하객이 체감할 수 있는 것 (우선순위 순)
- [ ] **script.js:760-773, 790-796** lightbox 에서 빠르게 연속으로 넘기면 사진이 옆으로 밀린 채 멈춤 → touchmove 스와이프 분기 앞에 `if (sliding) return;`.
- [ ] **script.js:1004-1012, 1043-1044** 링크 복사에 폴백 없음·실패해도 성공 토스트 가능·해시 포함 주소 → `copyText(SHARE_URL)` 사용, 결과로 토스트 분기. :1039 도 `SHARE_URL`.
- [ ] **style.css:990, 1042** 341~359px 폭에서 계좌 버튼 글자 넘침 가능 → 브라우저 344px 확인, 넘치면 `@media (max-width: 360px)`.
- [ ] **index.html:41** `preload="auto"` 로 2.7MB 음악을 무조건 내려받음 + PNG 3장 3.6MB → `preload="metadata"`, 이미지 WebP/JPEG 변환 검토.
- [ ] **script.js:519-535** 갤러리 본문에서 세로 스크롤 중 사진이 넘어갈 수 있음 → 축 고정.

### WARNING — 그 밖
- [ ] script.js:18, :522, :822, :10, index.html:138 죽은 코드·낡은 주석 정리.
- [ ] script.js:756-759 확대 이동 가장자리 기준 재설정.
- [ ] script.js:552-555 Enter/Space 로 갤러리 사진 확대.
- [ ] index.html:168, :204 `.acc-see` 에 aria-hidden / script.js:938-939 음악 버튼 label 고정 / style.css:1008 포커스 링 색.
- [ ] firestore.rules:19-24 공백만 있는 이름·메시지 거부 규칙(선택, 콘솔 재게시 필요).
- [ ] images/og-thumbnail.png 미참조(삭제 또는 유지 결정).
- [ ] script.js:419 예식 후 문구를 카피에 맞출지 결정.
- [ ] `_workspace/01~05`, CLAUDE.md 문서 갱신(9번 목록).

## 검증하지 못한 것

- 실제 화면 렌더링·375/344/320px 가로 넘침·터치 제스처·클립보드 동작·음악 자동재생·카카오 공유 창: 브라우저 도구 미사용(오케스트레이터 담당). 6번 계좌 버튼 폭은 계산 추정치다.
- 카카오 디벨로퍼스의 사이트 도메인 등록 여부, 카카오톡 미리보기 캐시 상태.
- Firebase 콘솔에 실제로 게시된 규칙 원문(동작으로만 확인, 로컬 firestore.rules 와 결과가 일치).
- 기존 문서 수정(update) 거부 — 글이 0개라 대상 없음.
- 히어로 일러스트 위 muted 글자 대비 — 이미지 배경이라 픽셀 샘플링이 필요.
