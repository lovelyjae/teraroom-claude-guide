---
title: 자동화 상세 안내 · 쿠팡 API, 스레드 자동 게시, 아침 성과 메일
---

# 자동화 상세 안내

[← 진행 가이드](./) · [강의 슬라이드](slides.html) · [시작 폴더](starter.html)

> ⓒ 2026 쮸압 · 테라룸 클로드 왕초보 실무편 1기 강의 자료입니다. 1기 수강생과 운영자만 볼 수 있으며, 복제·캡처·외부 게시·재배포를 금지합니다.

라이브⁠​‌​​‌​‌​​‌​​‌​‌​​‌​‌​‌​‌​‌​​​​​‌​‌​‌​​​​​​‌​‌‌​‌​‌​‌​‌​​​‌​​​‌​‌​‌​‌​​‌​​‌​​​​​‌​​‌‌​​​‌​​‌​‌‌​‌​​‌‌​​‌​​​‌‌​‌‌​​​‌‌​​​‌​​‌‌​​‌​⁠ 6·7교시와 그 사전 준비를 자세히 적은 페이지입니다. 2026-12-14에 쿠팡 파트너스 로그인 화면(도움말 > 파트너스 API 가이드), Meta Threads 공식 문서, Google 고객센터를 확인해 정리했습니다.

## 한눈에

| 교시 | 만드는 것 | 필요한 것 | 결과 |
| --- | --- | --- | --- |
| 6교시 (25분) | `coupang.py` | 쿠팡 파트너스 API 키 (최종 승인 회원) | 상품 주소 → 제휴 링크 → 스레드 글 |
| 7교시 (40분) | `threads.py`, `report.py`, 자동 실행 등록 | Threads 토큰, Gmail 앱 비밀번호 | 승인한 글 자동 게시, 아침 9시 성과 메일 |

**사람이 하는 일은 셋만 남깁니다.** 고르고(상품), 승인하고(글), 메일 보고 하나 바꾸기.

- 승인 없이 쓰고 바로 올리는 완전 자동은 가르치지 않습니다.
- Meta 스팸 정책은 수동이든 자동이든 아주 잦은 게시를 금지합니다.
- 광고 표시가 빠진 글이 쌓이면 제휴 활동에 문제가 생길 수 있습니다.

## 사전 준비 (수업 전, 30~60분)

라이브에서 계정 만들기와 권한 받기까지 하면 시간이 모자랍니다. 사전 점검 공지와 함께 보냅니다. 못 해 와도 라이브는 따라올 수 있고, 과제 D8~D9에 이어서 합니다(D8 전까지 준비).

### 1. 파이썬

- Windows: Microsoft Store에서 "Python" 설치
- Mac: 터미널에 `python3` 입력 → 설치 안내가 뜨면 따르기
- 확인: 창을 새로 열고 `python --version`(Windows) 또는 `python3 --version`(Mac)
- **Mac은 이 페이지와 스킬에 나오는 `python`을 모두 `python3`로 바꿔 입력합니다.** Claude에게 맡기면 알아서 python3로 실행합니다.

### 2. 쿠팡 파트너스 API 키 (최종 승인 회원만)

- 공식 문구: "파트너스 API는 최종 승인 된 쿠팡 파트너스 회원에게만 제공됩니다."
- 받는 곳: 파트너스 상단 메뉴 **추가 기능 → 파트너스 API → API 키 발급**. 최종 승인 회원은 생성 버튼을 누르면 Access Key와 Secret Key가 바로 나옵니다.
- 승인 전이면: AF ID, 광고를 올릴 곳, 광고 형태를 적어 파트너스 메일로 보내면 검토 후 안내해 준다고 적혀 있습니다.
- 최종 승인 기준(블로그들은 "누적 판매 15만 원"이라고 설명)은 공식 문구로 확인하지 못했습니다. 수업에서 숫자는 말하지 않습니다.
- 키가 없어도 6교시를 따라올 수 있습니다. 링크를 파트너스 사이트(링크 생성 → 상품 링크)에서 직접 만들어 붙여 넣습니다.

### 3. Threads 토큰

1. Meta 개발자 계정을 만들고, **Threads 사용 사례**로 앱을 만듭니다.
2. 권한 네 가지를 추가합니다.
    - `threads_basic`: 기본
    - `threads_content_publish`: 게시
    - `threads_manage_replies`: 첫 답글에 링크 달기
    - `threads_manage_insights`: 성과 메일에 반응 숫자 넣기
3. 앱 역할에서 내 Threads 계정을 **Threads 테스터**로 초대합니다. Threads 앱의 계정 설정 > 웹사이트 권한에서 수락합니다. 앱 심사는 역할이 없는 사용자에게만 필요하므로, 내 계정만 쓸 때는 심사 없이 됩니다.
4. 토큰을 받아 **긴 토큰(60일)**으로 바꿉니다. 받은 날짜를 `.env`의 `THREADS_TOKEN_ISSUED`에 적어 둡니다.

Meta 개발자 화면은 메뉴 이름이 자주 바뀝니다. 강사가 수업 전에 한 번 해 보며 캡처한 화면을 공지에 붙이는 것을 권합니다.

### 4. Gmail 앱 비밀번호

- 2단계 인증을 켠 **개인 Gmail 계정**에서만 만들 수 있습니다. 회사·학교 계정이나 고급 보호를 쓰는 계정은 메뉴가 없을 수 있습니다.
- 만드는 곳: myaccount.google.com/apppasswords
- 16자리 비밀번호가 나옵니다. `.env`의 `MAIL_APP_PASSWORD`에 넣습니다.
- Google 비밀번호를 바꾸면 앱 비밀번호도 취소되니 다시 만듭니다.

### 5. `.env`에 넣기

시작 폴더의 `.env.example`을 복사해 이름을 `.env`로 바꾸고, 메모장(Mac은 텍스트 편집기)으로 열어 `=` 뒤에 직접 붙여 넣습니다.

- **Mac:** `.env.example`은 점으로 시작하는 숨은 파일이라 Finder에 안 보입니다. Finder에서 `Cmd+Shift+.`를 누르면 보입니다. 이름을 `.env`로 바꿀 때 경고가 뜨면 "사용"을 누릅니다.
- **Windows:** 파일 탐색기 **보기 → 표시 → 파일 확장명**을 켜 두세요. 꺼져 있으면 `.env.txt`로 저장되기 쉽습니다. 복사본 이름이 `.env - 복사본.example`처럼 바뀌면 이름을 모두 지우고 `.env`만 남깁니다.

## 키 지키기

- **`.env` 파일에만 둡니다.** 시작 폴더의 `.claude/settings.json`이 Claude가 `.env`를 직접 열거나 고치지 않게 막습니다. 명령어로 여는 것까지 완전히 막지는 못하니, 키를 채팅에 붙이지 않는 것이 가장 중요합니다.
- Claude에게는 "`.env`에 넣었어"라고만 말합니다.
- **채팅창, 카톡방, 화면 공유에 붙이지 않습니다.** 실수로 붙였으면 그 키는 버리고 새로 발급합니다. 쿠팡은 파트너스에 문의하라고 안내합니다.
- `.gitignore`에 `.env`가 들어 있어, GitHub에 올려도 키는 빠집니다.
- 강사 시연 때 `.env`, 터미널 출력, 브라우저 개발자 화면에 키가 보이지 않는지 먼저 확인합니다.

## 공식 문서로 확인한 사실

### 쿠팡 파트너스 API (파트너스 도움말 > 파트너스 API 가이드)

- 인증은 HMAC 서명입니다. 서명할 내용은 `서명 시각 + 메서드 + 경로 + 쿼리`이고, 서명 시각은 GMT 기준 `yyMMddTHHmmssZ` 형식입니다.
- 헤더 형식: `Authorization: CEA algorithm=HmacSHA256, access-key=…, signed-date=…, signature=…`
- 링크 변환: `POST https://api-gateway.coupang.com/v2/providers/affiliate_open_api/apis/openapi/v1/deeplink`
- 안내된 오류: `Invalid signature`, `Request is not authorized`, `HMAC signature is expired`, `HMAC format is invalid`
- 호출 한도: 추천(Reco) v2 API만 "기본 분당 100회"로 확인했습니다. 상품 검색·리포트의 한도는 화면에서 찾지 못했습니다. **[강사 확인: API 플레이그라운드]**
- 리포트(클릭·주문·수익) API: 가이드 화면에서 주소를 직접 확인하지 못했습니다. 성과 메일의 쿠팡 칸에 쓰므로 수업 전에 플레이그라운드에서 확인합니다. **[강사 확인]**

### Threads API

- 올리는 순서: 글 컨테이너 만들기 → 약 30초 기다리기 → 게시
- 글은 500자, 링크는 5개까지입니다. API로 올리는 글은 24시간에 250개까지입니다.
- 첫 답글은 `reply_to_id`로 올립니다(`threads_manage_replies` 권한 필요).
- 반응 숫자: `GET /{게시물 id}/insights`(`threads_manage_insights` 권한 필요)로 좋아요, 답글, 리포스트, 인용을 봅니다. 조회수와 공유는 "개발 중"으로 표시돼 있습니다.
- 토큰: 짧은 토큰 1시간, 긴 토큰 60일. 갱신은 받은 지 24시간 뒤부터 할 수 있고, 60일 안에 갱신하지 않으면 다시 받아야 합니다.

### 광고 표시 (공정위 추천·보증 심사지침)

- 2024-12 개정부터 SNS에 구매 링크를 넣고 판매 실적에 따라 수수료를 받는 글도 대상입니다.
- 글 중심 매체는 **제목이나 본문 첫 부분**에 표시합니다. "수수료를 받을 수 있음"처럼 조건을 다는 표현은 명확한 표시로 보지 않습니다.
- 블로그들이 공통으로 쓰는 쿠팡 문구: "이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다." 현재 공식 문구는 파트너스 약관 및 정책에서 확인합니다. **[강사 확인]**

## 자동 실행에 대해

- 예약 게시와 아침 메일은 **내 컴퓨터의 예약 실행 기능**으로 돌립니다. Windows는 작업 스케줄러, Mac은 launchd입니다. Claude가 등록하고 끄는 법도 알려 줍니다.
- 그 시간에 컴퓨터가 꺼져 있거나 잠들어 있으면 실행되지 않습니다. 매일 켜 두는 컴퓨터에 등록합니다.
- 간단한 예약만 필요하면 Threads 앱 자체 예약 기능도 있습니다(2025-01 보도 기준, 최대 75일 앞, 답글은 예약 불가).

## 강사가 미리 할 것

- ☐ 내 계정으로 6교시와 7교시를 처음부터 끝까지 한 번 해 보기 (실제로 올라가고 메일이 오는지 확인)
- ☐ API 플레이그라운드에서 리포트 API와 호출 한도 확인 → 이 페이지의 **[강사 확인]** 고치기
- ☐ Meta 개발자 앱 만드는 화면 캡처 → 사전 준비 공지에 첨부
- ☐ 시연 화면에 키·토큰·내 실적 숫자가 나오지 않게 정리
- ☐ 사전 점검 때 "쿠팡 API 키 있음 / Threads 토큰 준비 / Gmail 앱 비밀번호 준비" 인원 세기

## 출처

- 쿠팡 파트너스: 로그인 후 도움말 > 파트너스 API (2026-12-14 확인, 로그인 필요)
- Threads API: [시작하기](https://developers.facebook.com/docs/threads/get-started) · [게시](https://developers.facebook.com/docs/threads/posts) · [답글](https://developers.facebook.com/docs/threads/retrieve-and-manage-replies/create-replies) · [인사이트](https://developers.facebook.com/docs/threads/insights) · [한도](https://developers.facebook.com/docs/threads/overview) · [긴 토큰](https://developers.facebook.com/docs/threads/get-started/long-lived-tokens)
- [Meta 스팸 정책](https://transparency.meta.com/policies/community-standards/spam/)
- [Google 앱 비밀번호로 로그인](https://support.google.com/accounts/answer/185833)
- 공정위 지침 개정: [2024-12 시행 (KDI 경제정보센터)](https://eiec.kdi.re.kr/policy/materialView.do?num=259681) · [2026-06 시행 (정책브리핑)](https://www.korea.kr/news/policyNewsView.do?newsId=148969359)

---

ⓒ 2026 쮸압 · 무단 복제·배포 금지
