---
title: Windows 수강생 안내와 자주 나는 오류
---

# Windows 수강생 안내와 자주 나는 오류

[← 진행 가이드](./) · [앱 Code와 CLI 비교](code-vs-cli.html)

> ⓒ 2026 쮸압 · 테라룸 클로드 왕초보 실무편 1기 강의 자료입니다. 1기 수강생과 운영자만 볼 수 있으며, 복제·캡처·외부 게시·재배포를 금지합니다.

2026-12-14에⁠​‌​​‌​‌​​‌​​‌​‌​​‌​‌​‌​‌​‌​​​​​‌​‌​‌​​​​​​‌​‌‌​‌​‌​‌​‌​​​‌​​​‌​‌​‌​‌​​‌​​‌​​​​​‌​​‌‌​​​‌​​‌​‌‌​‌​​‌‌​​‌​​​‌‌​‌‌​​​‌‌​​​‌​​‌‌​​‌​⁠ 공식 문서, Claude Code GitHub 이슈와 변경 기록, 국내 커뮤니티 질문을 확인해 정리했습니다. 수강생 대부분이 Windows라는 전제로 씁니다.

## 결론 먼저

1. **Windows 수강생은 앱 Code를 기본으로 안내합니다.** 앱은 Node.js, Git, CLI 설치 없이 열리고, CLI에서 남아 있는 한글 입력 문제를 피할 수 있습니다.
2. **수업 폴더는 `C:\claude-class`로 통일합니다.** 바탕 화면이 OneDrive에 연결된 노트북이 많고, OneDrive 폴더와 한글이 든 경로에서 오류 보고가 있습니다.
3. **사전 점검을 꼭 받습니다.** 오류 대부분이 설치와 로그인 단계에서 나옵니다. 당일에 고치면 수업이 멈춥니다.
4. **회사 노트북은 미리 확인합니다.** 회사망이나 보안 프로그램이 설치를 막으면 수강생이 혼자 풀 수 없습니다. IT팀에 요청할 문장을 미리 줍니다.
5. **Git은 설치하지 않아도 됩니다.** 예전 안내에는 "Git for Windows 필수"가 많지만, 지금은 Git이 없으면 PowerShell로 동작합니다.

## Windows와 Mac, 수업에서 달라지는 것

| 항목 | Windows | Mac |
| --- | --- | --- |
| 지원 버전 | Windows 10(1809 이상)·11, 64비트(x64, ARM64). 32비트는 불가 | macOS (Intel·Apple 칩 모두) |
| 수업 폴더 | `C:\claude-class` | 바탕화면의 `claude-class` |
| [앱] 미리 보기 창 | `Ctrl+Shift+B` | `Cmd+Shift+B` |
| [앱] 새 세션 | `Ctrl+N` | `Cmd+N` |
| [앱] 모드 바꾸기 | 입력창 아래 모드 선택 (`Ctrl+Shift+M`) | 입력창 아래 모드 선택 (`Cmd+Shift+M`) |
| [CLI] 터미널 | **PowerShell** (시작 메뉴에서 "PowerShell", x86 붙은 것 말고) | 터미널 앱 |
| [CLI] 설치 명령 | PowerShell용 한 줄 (아래 사전 점검 참고) | 터미널용 한 줄 (진행 가이드 사전 점검 참고) |
| [CLI] 이미지 붙여 넣기 | `Alt+V` | `Ctrl+V` |
| [CLI] 줄 바꿈 | `Ctrl+J` (Windows Terminal 최신판은 `Shift+Enter`도 됨) | `Shift+Enter` |
| [CLI] 모드 바꾸기 | `Shift+Tab` (안 되면 `Alt+M`) | `Shift+Tab` |
| [CLI] 터미널에 붙여 넣기 | 마우스 오른쪽 클릭 또는 `Ctrl+V` | `Cmd+V` |
| 만든 파일 열기 | 파일 탐색기에서 `C:\claude-class` → `index.html` 더블클릭 | Finder에서 더블클릭 |

수업 중에는 단축키를 말할 때 "Windows는 Ctrl, Mac은 Cmd"를 매번 함께 말합니다.

## Windows 사전 점검 (수강생용 공지 문안)

```
[Windows 사전 점검] 라이브(12/21 월 20:00) 전에 해 주세요.

1. 시작 폴더 claude-class.zip을 받아 마우스 오른쪽 → 압축 풀기 → 대상 칸을 C:\ 로 바꿉니다.
   C:\claude-class 안에 CLAUDE.md가 보이면 성공입니다. (C:\claude-class\claude-class처럼 두 겹이면 안쪽 폴더를 C:\ 로 옮기세요)
   바탕화면에 풀지 마세요.
2. claude.com에서 Claude 데스크톱 앱(Windows)을 내려받아 설치하고 로그인합니다.
   유료 플랜(Pro 이상)이어야 Code 탭을 쓸 수 있습니다.
3. 앱 왼쪽 위 Code 탭 → 입력창 아래 폴더 아이콘 → Open folder... → C:\claude-class 선택
4. "안녕, 나는 제휴 마케팅을 하고 있어"라고 보내고 답이 온 화면을 캡처해 카톡방에 올려 주세요.
5. 회사 노트북이라 설치가 안 되면, 오류 화면을 캡처해 카톡방에 올려 주세요. 따로 도와드립니다.
```

CLI를 고른 Windows 수강생에게는 아래를 추가로 보냅니다.

```
[CLI 추가] 
1. 시작 메뉴에서 PowerShell을 엽니다. (x86이 붙은 것은 열지 마세요)
2. 아래 한 줄을 붙여 넣고 Enter: irm https://claude.ai/install.ps1 | iex
3. PowerShell 창을 닫고 새로 연 뒤: claude --version  → 숫자가 나오면 성공
4. cd C:\claude-class  →  claude  → 브라우저에서 로그인
```

## 자주 나는 오류와 해결 (빈도순)

### 1. `'claude' is not recognized` / `claude: 용어가 인식되지 않습니다` — CLI

가장 많이 나는 오류입니다.

- **원인:** 설치는 됐지만 설치 위치(`%USERPROFILE%\.local\bin`)가 PATH에 없거나, 설치 전에 열어 둔 창을 그대로 쓰고 있습니다.
- **해결:**
    1. PowerShell 창을 **모두 닫고 새로 엽니다.** 대부분 여기서 해결됩니다.
    2. 그래도 안 되면 설치됐는지 확인합니다: `Test-Path "$env:USERPROFILE\.local\bin\claude.exe"` → `True`면 설치는 된 것
    3. `True`인데 안 되면 [공식 문제 해결 문서의 PATH 절](https://code.claude.com/docs/en/troubleshoot-install)의 PowerShell 명령으로 PATH를 더하고 창을 다시 엽니다.
- **변형:** `claude`를 쳤는데 데스크톱 앱이 열리면, 예전 데스크톱 앱이 같은 이름으로 먼저 잡힌 경우입니다. 앱을 최신으로 업데이트합니다.
- **변형:** 업데이트 뒤 갑자기 안 되면 `claude update`를 다시 실행합니다.

### 2. 창에 맞지 않는 설치 명령을 붙여 넣음 — CLI

| 오류 문구 | 원인 | 해결 |
| --- | --- | --- |
| `'irm' is not recognized` | 명령 프롬프트(CMD)에 PowerShell 명령을 넣음 | PowerShell을 열어 다시 |
| `'&&' is not a valid statement separator` | PowerShell에 CMD 명령을 넣음 | 사전 점검의 PowerShell 명령 사용 |
| `parameter name 'fsSL'`, `'bash' is not recognized` | Mac용 명령을 넣음 | Windows용 명령 사용 |
| `does not support 32-bit Windows` | "Windows PowerShell (x86)"을 엶 | x86이 없는 PowerShell을 열기 |

창 앞에 `PS C:\...>`가 보이면 PowerShell입니다.

### 3. 회사망에서 설치가 막힘 — CLI·앱

- **증상:** `Could not create SSL/TLS secure channel`, `unable to get local issuer certificate`, `403`, `syntax error near unexpected token '<'`, `CRYPT_E_REVOCATION_OFFLINE`
- **원인:** 회사 프록시가 설치 파일 대신 안내 페이지를 주거나, 보안 검사를 위해 연결을 가로챕니다.
- **해결:** 수강생이 회사 보안을 우회하게 하지 않습니다. 아래 문장을 IT팀에 보내게 합니다. 집 PC나 개인 노트북이 있으면 그쪽을 권합니다.

```
업무 교육으로 Claude 데스크톱 앱(Anthropic)과 Claude Code를 설치해야 합니다.
claude.ai, claude.com, anthropic.com 접속과 설치 파일 실행을 허용해 주실 수 있을까요?
```

### 4. `running scripts is disabled on this system` (실행 정책) — CLI

- **원인:** npm으로 설치했을 때만 생깁니다. 수업 안내 명령(`irm ... | iex`)으로 설치하면 생기지 않습니다.
- **해결:** 수업 안내 명령으로 다시 설치합니다. 회사 노트북에서 실행 정책을 바꾸는 명령은 안내하지 않습니다.

### 5. 로그인이 안 됨 — CLI

- **증상:** 브라우저가 안 열림, `OAuth error: Invalid code`, `That doesn't look like the full code`, `403`
- **원인과 해결:**
    - **무료 플랜**이면 로그인 뒤 막힙니다. Pro 이상인지 먼저 확인합니다.
    - 브라우저가 안 열리면 터미널에 나온 주소를 복사해 브라우저에 직접 붙여 넣습니다(`c`를 누르면 복사).
    - 브라우저에 나온 코드는 **끝까지 전부** 복사해 붙여 넣습니다. 터미널에서 줄이 바뀌어 잘리는 경우가 많습니다.
    - 붙여 넣기가 안 되면 마우스 오른쪽 클릭이나 `Shift+Insert`를 씁니다.

### 6. 한글이 이상하게 입력됨 — CLI

한국 수강생에게 가장 불편한 문제입니다. 2026-12 기준 고쳐졌다는 확인이 없습니다.

- **증상:** 한글을 치면 글자가 커서가 아닌 엉뚱한 자리에 보이거나, Windows Terminal에서 한/영 전환이 안 됩니다.
- **해결:**
    - **앱 Code로 바꿉니다.** 가장 확실합니다.
    - CLI를 계속 쓰려면 메모장에 한글로 쓴 뒤 복사해 붙여 넣습니다. 수업의 부탁 문장은 원래 붙여 넣는 방식이라 큰 지장은 없습니다.

### 7. 한글이 깨져 보임 — CLI

- 명령 결과에서 한글이 깨지던 문제는 2026-12-10 버전에서 고쳐졌습니다. **`claude update`로 최신판을 씁니다.**
- 메모장에서 "ANSI"로 저장한 txt·csv 파일은 Claude가 고치기를 거부할 수 있습니다. 메모장에서 "다른 이름으로 저장 → 인코딩 UTF-8"로 다시 저장합니다.

### 8. OneDrive 바탕 화면에서 생기는 문제 — CLI·앱

- **증상:** 파일 저장 중 `EEXIST` 오류, 로그인이 반복해서 풀림
- **원인:** 바탕 화면·문서 폴더가 OneDrive로 동기화되는 노트북이 많습니다. 저장 오류는 최근 버전에서 고쳐졌지만, 설정 파일 손상 보고는 고쳐졌다는 확인이 없습니다.
- **해결:** 수업 폴더를 `C:\claude-class`에 만듭니다. 경로가 `C:\Users\이름\OneDrive\바탕 화면\...`이면 옮깁니다.

### 9. 한글이 든 폴더에서 파일을 못 찾음 — 앱

- 앱에서 경로에 한글이 있으면 파일 검색이 "No files found"를 돌려준다는 보고가 1건 있습니다. 고쳐졌는지 확인되지 않았습니다.
- 수업 폴더 이름을 영어(`claude-class`)로 정한 이유입니다. 파일 이름도 `index.html`처럼 영어로 만들게 합니다.

### 10. 데스크톱 앱 설치·실행 문제 — 앱

| 증상 | 해결 |
| --- | --- |
| 설치 중 `0x80073D28` | 관리자 권한이 없어 생김. 관리자 권한으로 다시, 회사 PC면 IT팀에 요청 |
| 설치 중 `0x80073CF6` | 이전 설치 흔적. 재부팅 후 다시 설치 |
| 회사 PC에서 설치나 실행이 막힘 | 보안 정책(AppLocker 등)이 막는 경우. IT팀에 허용 요청 |
| 화면이 비거나 멈춤 | 앱을 완전히 종료 후 다시 열기. `Alt` → Help → Check for Updates |
| `Failed to load session` | 고른 폴더가 없거나 권한이 없음. `C:\claude-class`를 다시 고르기 |
| "Another program is currently using this file" | 아직 고쳐지지 않은 문제. 재부팅 |

앱에서 무언가 설치한 뒤 인식이 안 되면, 앱을 **트레이 아이콘까지 완전히 종료**하고 다시 엽니다. 창만 닫으면 그대로입니다.

### 11. WSL을 설치하라는 글을 보고 헷갈림

- 인터넷에 "Windows는 WSL을 깔아야 한다"는 예전 글이 많습니다. 지금은 필요 없습니다.
- WSL 안에 설치한 Claude Code와 Windows에 설치한 Claude Code는 서로 다른 프로그램입니다. 수업에서는 WSL을 쓰지 않습니다.

## 당일 도우미용 진단 순서

막힌 Windows 수강생에게 이 순서로 묻습니다.

1. 앱인가요, CLI인가요?
2. 무료 플랜은 아닌가요?
3. 회사 노트북인가요? → 그렇다면 오류 캡처를 받고 쉬는 시간에 따로 봅니다.
4. 지금 폴더가 `C:\claude-class`인가요? (앱: 입력창 아래 폴더 이름, CLI: 창 앞의 경로)
5. [CLI] 창을 닫고 새로 열어 봤나요?
6. [CLI] `claude doctor` 결과를 캡처해 주세요.
7. 10분 안에 안 풀리면 앱 Code로 바꿔서 수업을 따라오게 합니다.

## 강사에게 Windows가 없을 때

강사가 Windows로 직접 테스트하지 않아도 수업은 진행할 수 있습니다. Windows 화면은 수강생에게 받고, 강사는 맥에서 같은 흐름만 익혀 둡니다.

1. **맥에서 앱 Code로 4교시를 끝까지 해 봅니다.** 앱 화면은 Windows와 Mac이 거의 같고, 단축키만 Cmd가 Ctrl로 바뀝니다.
2. **사전 점검 캡처를 Windows 화면 자료로 씁니다.** 수강생이 올린 캡처 중 잘 나온 것을 골라(이름·이메일은 가리고) 오프닝에서 "Windows는 이렇게 보입니다"로 보여 줍니다.
3. **먼저 신청한 Windows 수강생 1~2명에게 사전 점검을 하루 일찍 부탁합니다.** 막힌 곳이 나오면 이 페이지를 고쳐 나머지 수강생 공지에 반영합니다.
4. **당일 Windows 문제는 이 페이지로 답합니다.** "자주 나는 오류" 표와 "당일 도우미용 진단 순서"를 열어 두고, 10분 안에 안 풀리면 앱 Code로 바꿔 따라오게 합니다.
5. **수업에서 단축키를 말할 때는 둘 다 말합니다.** "미리 보기는 Ctrl+Shift+B, 맥은 Cmd+Shift+B"처럼 말합니다.

## 출처

공식 문서
- [설치 안내](https://code.claude.com/docs/en/setup)
- [설치 문제 해결](https://code.claude.com/docs/en/troubleshoot-install)
- [문제 해결](https://code.claude.com/docs/en/troubleshooting)
- [데스크톱 앱](https://code.claude.com/docs/en/desktop)
- [터미널 단축키](https://code.claude.com/docs/en/interactive-mode)
- [Windows용 Claude 데스크톱 배포](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows)
- [변경 기록(CHANGELOG)](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

GitHub 이슈 (자동 종료된 것은 고쳐졌다는 뜻이 아님)
- [한글 입력 위치 #16322](https://github.com/anthropics/claude-code/issues/16322) · [한/영 전환 #73064](https://github.com/anthropics/claude-code/issues/73064) · [한글 붙여 넣기 깨짐 #65394](https://github.com/anthropics/claude-code/issues/65394)
- [OneDrive EEXIST #31744](https://github.com/anthropics/claude-code/issues/31744) · [OneDrive 설정 손상 #29153](https://github.com/anthropics/claude-code/issues/29153)
- [한글 경로 파일 검색 #84966](https://github.com/anthropics/claude-code/issues/84966) · [앱 파일 사용 중 오류 #53247](https://github.com/anthropics/claude-code/issues/53247)

국내 커뮤니티
- [Windows 설치 따라 하기 (extrememanual)](https://extrememanual.net/60882)
- 인프런 질문: [PATH](https://www.inflearn.com/community/questions/1829588) · [회사망](https://www.inflearn.com/community/questions/1830554) · [Git Bash](https://www.inflearn.com/questions/1799503)

---

ⓒ 2026 쮸압 · 무단 복제·배포 금지
