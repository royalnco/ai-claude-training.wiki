# 부록. royal-mcp(MS365 연동) 설치 가이드

> ⛔ **제공 중지 안내 (2026-11-30)**
> royal-mcp는 2026-11-30부로 제공을 중지했습니다. 이 부록의 설치 절차는 더 이상 사용하지 않습니다. Microsoft 365 연동은 Claude 공식 **Microsoft 365 커넥터**를 사용합니다. 방법은 [Day 3. 스킬·서브에이전트·크롤링](./03-스킬-서브에이전트-크롤링)을 참고합니다.
> 아래 내용은 기록 보존용이며 수정하지 않았습니다.

> Day 3에서 다룬 MCP 개념의 실전 적용 자료입니다. `royal-mcp`는 로얄앤컴퍼니 사내 MCP 서버로, MS365 Graph API(이메일·캘린더·Teams·SharePoint·OneDrive)를 Claude Code에서 직접 쓸 수 있게 연결해줍니다.
>
> 소요 시간: 약 10분 | 대상: 일반 직원 | 설치 지원: **정보관리팀**

Day 3에서 배운 것처럼, MCP 연결(토큰 발급·인증 등)은 혼자 하기엔 까다로운 부분이 있습니다. **아래 절차는 정보관리팀과 함께 진행하는 것을 기준으로 합니다.** 막히는 단계가 있으면 바로 정보관리팀에 문의하세요.

---

## 목차

1. 사전 확인
2. 설치 경로 제한
3. 설치 파일 받기
4. 패키지 설치
5. Claude Code 연결
6. 첫 실행 및 MS365 로그인
7. 보안 주의사항 — 토큰 캐시 파일 관리
8. 자주 발생하는 문제
9. 바로 써보는 프롬프트

---

## 1. 사전 확인

| 항목        | 확인 방법            | 필요 버전 |
| ----------- | -------------------- | --------- |
| Python      | `python --version` | 3.11 이상 |
| Claude Code | `claude --version` | 최신      |

Python이 없으면 [python.org](https://python.org)에서 설치합니다. 설치 화면에서 **"Add to PATH"**를 반드시 체크하세요.

---

## 2. 설치 경로 제한

설치 경로에 **한글·공백이 들어가면 안 됩니다** (Python 가상환경 경로를 인식하지 못해 오류가 납니다).

```
✅ C:\royal-mcp\
✅ D:\tools\royal-mcp\
✅ C:\Users\내계정\royal-mcp\
❌ C:\내 문서\royal-mcp\       ← 한글 포함 불가
❌ D:\My Documents\royal-mcp\  ← 공백 포함 불가
```

---

## 3. 설치 파일 받기

회사 공식 저장소(**GitHub 조직 royalnco**)에서 `git clone`으로 원하는 위치에 복제합니다.

PowerShell(또는 터미널)에서 설치할 위치로 먼저 이동한 뒤 실행하세요.

```powershell
git clone https://github.com/royalnco/royal-mcp.git
```

- Git이 없으면 [git-scm.com](https://git-scm.com)에서 설치 후 재시도하세요.
- `royalnco` 조직 저장소이므로 GitHub 계정이 royalnco 조직에 접근 권한이 있어야 합니다. 권한이 없으면 **정보관리팀**에 초대를 요청하세요.

> 막히면 그냥 Claude에게 "royalnco/royal-mcp 저장소 복제하는 것 도와줘"라고 해도 됩니다.

**Claude에게 설치까지 한 번에 맡기기**

저장소 주소만 알려 주면 Claude가 복제부터 패키지 설치, Claude Code 연결까지 알아서 진행합니다. 이 방법을 쓰면 3~5단계를 직접 하지 않아도 됩니다.

> **시작하기 전에** `TENANT_ID`·`CLIENT_ID` 값을 **정보관리팀에 문의하여 미리 받아 두세요.** 설치 도중 Claude가 이 값을 물어보며, 값이 없으면 MCP 등록 단계에서 진행이 멈춥니다.

1. 평소 업무에 쓰는 워크스페이스 폴더에서 Claude Code를 실행합니다.
2. Claude Code 채팅창에 아래 프롬프트를 붙여 넣습니다.

```
royal-mcp를 설치하고 Claude Code에 연결해줘.
- 저장소: royalnco/royal-mcp (https://github.com/royalnco/royal-mcp.git)
- 설치 위치: C:\royal-mcp
복제부터 패키지 설치, MCP 등록까지 README와 설치 스크립트를 보고 알아서 진행해줘.
TENANT_ID·CLIENT_ID가 필요하면 그때 나에게 물어봐.
```

- 설치 위치(`C:\royal-mcp`)는 워크스페이스 밖으로 지정되어 있으므로 그대로 사용하세요. 워크스페이스(OneDrive 동기화 폴더) 안에 설치하면 가상환경 파일 수천 개가 동기화됩니다.
- Claude가 명령어를 실행할 때마다 허용 여부를 묻습니다. 실행할 명령어를 확인한 뒤 허용하세요.
- Claude가 `TENANT_ID`·`CLIENT_ID`를 물어보면 미리 받아 둔 값을 입력합니다.
- Mac·Linux는 설치 위치를 `~/royal-mcp`로 바꿔서 입력하세요.
- 등록을 마치면 Claude Code를 완전히 종료하고 다시 실행한 뒤 **'6. 첫 실행 및 MS365 로그인'**부터 이어서 진행합니다.

---

## 4. 패키지 설치

운영체제에 맞는 스크립트를 실행합니다.

**Windows — PowerShell**

> ⚠ 반드시 PowerShell에서 실행하세요. 명령 프롬프트(CMD)에서는 실행되지 않습니다.
> 시작 메뉴에서 **"Windows PowerShell"**을 검색해 열거나, **Win + X** 단축키를 누른 후 **터미널(또는 Windows PowerShell)**을 실행하세요.

```powershell
cd {설치경로(royal-mcp)}
.\setup.ps1
```

> 실행 오류 시: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 입력 후 재시도

**Mac / Linux — 터미널**

```bash
cd {설치경로(royal-mcp)}
bash setup.sh
```

설치가 완료되면 화면에 **Claude Code MCP 등록 안내**가 자동으로 출력됩니다.

> 설치 과정에서 오류가 발생하면 **'8. 자주 발생하는 문제'** 항목을 먼저 참고하세요.

---

## 5. Claude Code 연결

`setup.ps1` 실행이 끝나면 화면 하단에 아래와 같은 명령어가 출력됩니다. `TENANT_ID`·`CLIENT_ID` 값을 채워 그대로 복사·실행하세요. **값은 정보관리팀에게 문의해서 받습니다.**

```powershell
claude mcp add --scope user royal-mcp `
  "{설치경로}\.venv\Scripts\python.exe" "{설치경로}\server.py" `
  --env "MCP_SERVER_NAME=royal-mcp" `
  --env "TENANT_ID=테넌트ID" `
  --env "CLIENT_ID=클라이언트ID" `
  --env "MS365_AUTO_AUTH=false"
```

> `--scope user`는 모든 프로젝트에서 공용으로 쓰는 설정입니다. 스크립트가 출력한 실제 경로(`{설치경로}` 부분이 자동으로 채워진 값)를 그대로 복사하면 편리합니다.

실행 후 **Claude Code를 완전히 종료하고 다시 실행**해야 설정이 적용됩니다.

---

## 6. 첫 실행 및 MS365 로그인

Claude Code를 실행한 뒤 채팅창에 입력합니다.

```
> ms365 로그인해줘
```

아래와 같이 코드와 URL이 반환됩니다.

```
verification_uri: https://microsoft.com/devicelogin
user_code: XXXX-XXXX
```

1. 브라우저에서 `https://microsoft.com/devicelogin` 접속
2. 코드(`XXXX-XXXX`) 입력
3. 본인 `@iroyal.kr` 계정으로 로그인
4. 최초 로그인 시 "앱 권한 동의" 화면이 뜨면 **수락**을 클릭합니다. (이메일·캘린더·Teams·SharePoint 접근 권한 동의 — 이후 로그인 시에는 표시되지 않음)

로그인 완료 후 이메일·캘린더·Teams·SharePoint·OneDrive 기능을 바로 쓸 수 있습니다.

### 연결 상태 확인

로그인을 마친 뒤에는 채팅창에 `/mcp` 명령어를 입력해 연결 상태를 확인합니다.

```
> /mcp
```

목록에 아래와 같이 `royal-mcp · ✔ connected`가 표시되면 정상적으로 연결된 것입니다.

```
royal-mcp · ✔ connected
```

만약 목록에 `royal-mcp` 항목 자체가 보이지 않는다면, 아래 두 가지를 순서대로 확인합니다.

1. **`TENANT_ID`·`CLIENT_ID` 값 입력 여부**: 5단계에서 `claude mcp add` 명령어를 실행할 때 `TENANT_ID`와 `CLIENT_ID` 값을 정보관리팀에서 받은 실제 값으로 채워 넣었는지 확인합니다. 값이 비어 있거나 잘못 입력되어 있었다면, `claude mcp remove royal-mcp` 명령어로 기존 등록을 삭제한 뒤 '5. Claude Code 연결' 항목의 claude mcp add ... 명령어를 정확한 값으로 다시 실행합니다.
2. **`settings.local.json`의 비활성화 설정 여부**: 본인 워크스페이스 루트에 있는 `.claude/settings.local.json` 파일을 열어 `disabledMcpjsonServers` 항목에 `royal-mcp`(또는 이와 연관된 서버명)가 포함되어 있는지 확인합니다. 포함되어 있다면 해당 항목을 삭제하거나 `enabledMcpjsonServers` 항목으로 옮긴 뒤 Claude Code를 재시작합니다.

두 가지를 모두 확인했는데도 해결되지 않는다면 **정보관리팀**에 문의하세요.

---

## 7. 보안 주의사항 — 토큰 캐시 파일 관리

MS365 로그인 완료 후 인증 토큰은 로컬 파일(`token_cache.bin`)에 암호화되어 저장됩니다. 이 파일에는 **계정 접근 권한이 담겨 있으므로** 아래 사항을 반드시 지키세요.

> **절대 Git 저장소에 커밋·공유하지 마세요.** 토큰 캐시 파일이 외부에 유출되면 본인 계정(이메일·캘린더·Teams 등)이 무단으로 접근될 수 있습니다.

| 항목              | 내용                                                        |
| ----------------- | ----------------------------------------------------------- |
| 캐시 파일 위치    | `~/.royal-mcp/token_cache.bin` (사용자 홈 디렉터리)       |
| PC 공유·양도 시  | `ms365 로그아웃해줘` 실행 후 인계 (캐시 파일 자동 삭제됨) |
| 토큰 만료·초기화 | `ms365 로그아웃해줘` 후 `ms365 로그인해줘`로 재인증     |
| 보안 사고 발생 시 | 즉시**정보관리팀**에게 연락                           |

---

## 8. 자주 발생하는 문제

| 증상                                      | 해결                                                                                                                                       |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `python` 명령 없음                      | [python.org](https://www.python.org/)에서 Python 3.11 이상 설치 (설치 시 **"Add Python to PATH"** 체크 필수) 후 PowerShell 재시작     |
| `python` 입력 시 Microsoft Store가 열림 | Python이 설치되지 않은 상태. 위와 동일하게 설치                                                                                            |
| `.\setup.ps1`가 CMD에서 실행 안 됨      | 명령 프롬프트(CMD) 대신**PowerShell**에서 실행                                                                                       |
| `.\setup.ps1` 실행 오류 (권한)          | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 실행 후 재시도                                                                     |
| Claude Code에 MCP 도구가 안 보임          | `claude mcp list`로 등록 확인 후 Claude Code **재시작**                                                                            |
| `/mcp` 목록에 `royal-mcp`가 안 보임   | 6단계 "연결 상태 확인" 참고 —`TENANT_ID`·`CLIENT_ID` 값 입력 여부와 `settings.local.json`의 `disabledMcpjsonServers` 설정을 확인 |
| 토큰 만료 (기본 1시간)                    | 다시`ms365 로그인해줘` 요청                                                                                                              |

---

## 9. 바로 써보는 프롬프트

전체 기능(50종)을 다 외울 필요는 없습니다. 아래처럼 **한국어로 부탁하면** 됩니다. 카테고리별로 대표 예시만 모았습니다.

**이메일**

```
> OO건설에서 온 메일 찾아줘.
> 방금 찾은 OO건설 발주 메일 내용 읽어줘.
> 영업팀 이철수 과장(lee@iroyal.kr)에게 메일 보내줘.
  제목: OO건설 수주 확정 건
  내용: 오늘 수주 확정됐어. 납기 7/15, 수량 500개. 생산 일정 조율 부탁해.
> OO건설 클레임 메일에 "긴급처리" 범주 달아줘.
```

**캘린더**

```
> 다음 주 내 일정 전부 보여줘.
> 내일 오후에 이철수 과장, 김품질 과장과 1시간 회의 가능한 시간 찾아줘.
> 다음 주 화요일 오전 10시~11시 품질 점검 회의 만들어줘.
  참석자: quality@iroyal.kr, prod@iroyal.kr
  Teams 온라인 링크도 만들어줘.
```

**Teams**

```
> 생산관리팀 채널에 공지 올려줘.
  내용: OO인테리어 세면기 500개 수주 확정. 납기 7/15.
> 이철수 과장(lee@iroyal.kr)에게 Teams 메시지 보내줘.
  내용: 오늘 OO건설 수주 확정됐어. 발주서 메일로 전달할게, 확인해줘.
```

**SharePoint·OneDrive**

```
> SharePoint에서 "RB-7000 사양서" 파일 찾아줘.
> SharePoint에 올린 RB-7000 카탈로그 공유 링크 만들어줘. 거래처에 보낼 거니까 보기 전용으로.
> C:\수주\20260529_OO인테리어_발주서.pdf 를
  SharePoint 수주관리 사이트 /수주발주서/2026/ 폴더에 올려줘.
```

**Excel·Word·PowerPoint 편집**

```
> 수주현황.xlsx의 "6월" 시트 B5 셀에 "OO인테리어"라고 써줘.
> RB-7000_사양서.docx 문서에서 "구버전"이라는 단어를 전부 "신버전"으로 바꿔줘.
```

**복합 프롬프트 — 업무 흐름 한 번에**

여러 도구를 이어서 쓰는 지시도 한 번에 됩니다.

```
> OO인테리어 세면기 WT-300 500개 수주 확정됐어. 납기 7월 15일.
  발주서 C:\수주\20260529_OO인테리어.pdf SharePoint 수주발주서 폴더에 올리고
  부서 공유용 링크 만들어줘.
  생산·자재·품질 Teams 채널에 수주 확정 공지하고
  7월 10일 오전 10시 납기 확인 회의 잡아줘. Teams 링크 포함해서.
```

> 더 많은 예시(이메일 분류·답장·전달, 캘린더 수정·삭제, Teams 채널 조회, 파일 관리·버전 이력 등 50종 전체)는 `royal-mcp` 프로젝트의 README를 참고하거나 정보관리팀에 문의하세요.

---

**함께 보기** → [Day 3. Skills · Subagents · MCP와 크롤링](./03-스킬-서브에이전트-크롤링)
