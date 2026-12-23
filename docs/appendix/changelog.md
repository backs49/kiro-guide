---
sources:
  - https://kiro.dev/changelog/ide/
  - https://kiro.dev/changelog/cli/
  - https://kiro.dev/changelog/
  - https://kiro.dev/changelog/general/
  - https://kiro.dev/changelog/models/
  - https://kiro.dev/changelog/extensions/
  - https://kiro.dev/changelog/web/
---

# 부록: 가이드 변경 이력

이 가이드 자체의 변경 이력과, 작성 시 참고한 Kiro 버전입니다. Kiro 제품 변경 내역은 [공식 변경 로그](https://kiro.dev/changelog/)를 보세요.

## 가이드 변경 이력

| 날짜 | 버전 | 내용 |
|------|------|------|
| 2026-12-23 | 0.4.0 | 2026-11-22 이후 변경 반영(IDE 1.6~1.7, CLI 3.6~3.13): [Memory](/features/memory)·[Kiro reviewer](/features/reviewer)·[kmux와 화면 설정](/cli/kmux) 페이지 추가, 프롬프트 차단·도구 결과 전달·서브에이전트 Hook, 재귀 삭제 보호, 신뢰하지 않는 폴더의 Headless 실행, MCP client secret, 조직 디바이스 로그인, Tab Autocomplete 은퇴, 모델 배율표. 요금표를 다시 확인하고, 기존 `TODO` 일부(Skill 필수 필드, Steering `auto`, 권한 기본 동작, `plugin.json` 등)를 공식 문서로 해결 |
| 2026-11-22 | 0.3.0 | 2026-11-10 이후 변경 반영: IDE 권한 모드 메뉴(Supervised / Accept file changes / Approve for me), `PreToolUse` 입력 교체·`PermissionRequest` Hook, MCP 조직 로그인·CIMD, CLI `/copy`·`/diagram`·자동 압축 기준값, IDE 원격 개발(SSH·Dev Containers·클라우드 세션) 페이지 추가, GitLab 설치, 대화 분기, 로그인 포털, VPC 클라우드 세션, Kiro for VS Code |
| 2026-11-10 | 0.2.0 | 2026-11-02 이후 변경 반영: CLI 3.0.0(V3 하네스 기본, Classic·데스크톱 앱·자동완성 은퇴), CLI 3.1.0(압축 Hook, 세션 크레딧 표시), 워크스페이스 신뢰, Approve for me, `permissions.yaml`, IDE 1.4.86·1.4.121, Workflows 페이지 추가, 팀 플랜 정보 |
| 2026-11-02 | 0.1.0 | 초안 작성. 소개, 시작하기, 요금, IDE, CLI, 핵심 기능, 실무 레시피, Claude Code 대응표, FAQ, 참고 링크, Q Developer 이전 부록 |

## 작성 기준 Kiro 버전 (2026-12-23 확인)

::: info 확인 방법
초안 작성 환경에서는 kiro.dev에 직접 접속할 수 없어, **공식 문서·변경 로그 페이지의 내용을 웹 검색 결과로 확인**했습니다. 각 페이지 하단의 "확인 날짜"도 이 방식의 확인을 뜻합니다. `TODO(확인 필요)` 항목과 버전 정보는 실제 공식 문서에서 다시 확인하세요. 2026-11-10 갱신도 같은 방식으로, 2026-11-02 이후 변경 로그를 검색해 가이드에 영향이 있는 부분을 반영했습니다.

2026-11-22 갱신은 kiro.dev 변경 로그와 일부 문서 페이지(Hook types, Permissions, Remote SSH, Dev Containers, Compaction)를 **직접 가져와** 확인했습니다. 다만 변경 로그 각 릴리스의 Improvements·Fixes 항목 목록은 내용 없이 제목만 가져와져, 릴리스 요약문에 나온 변경만 반영했습니다.

2026-12-23 갱신도 kiro.dev 변경 로그와 관련 문서 페이지를 가져와 확인했습니다. 이번에는 릴리스별 Improvements·Fixes 목록까지 읽고 가이드에 영향이 있는 항목을 골라 반영했습니다. CLI 3.6.1 패치의 내용은 확인하지 못했습니다. 명령과 설정은 문서로만 확인했고 **실제 Kiro에서 실행해 보지는 않았습니다.**
:::

| 제품 | 버전 | 릴리스 날짜 | 비고 |
|------|------|-------------|------|
| Kiro IDE | 1.7.76 | 2026-12-22 | Approve for me 개선, 자동 압축 기준 설정 |
| Kiro CLI | 3.13.0 | 2026-12-18 | V3 하네스 기본 (3.0.0부터). V2는 `kiro-cli --v2` |

## 최근 Kiro 주요 변경 (가이드 관련)

| 날짜 | 제품 | 버전 | 내용 |
|------|------|------|------|
| 2026-12-22 | IDE | 1.7.76 | Approve for me 확인 요청 감소, 자동 압축 기준 설정, 신뢰하지 않은 워크스페이스에서 MCP 서버 시작 안 함 |
| 2026-12-18 | CLI | 3.13.0 | Approve for me가 묻는 기준 설정(`approveForMe.*`), SSH·tmux 전체 화면 개선, MCP Entra ID 로그인 설정(`oauth.resource`) |
| 2026-12-18 | General | — | 한 기기에서 여러 프로필을 쓸 때의 로컬 메모리 공유 안내 → [Memory](/features/memory) |
| 2026-12-17 | IDE | 1.7.54 | **Tab Autocomplete 은퇴**, RHEL 8·Debian 10 Remote SSH 수정 |
| 2026-12-17 | CLI | 3.12.0 | **kmux**, `/theme` → [여러 세션과 화면 설정](/cli/kmux) |
| 2026-12-16 | CLI | 3.11.1 | MCP App 화면을 브라우저로 열기(`Alt+O`), 진단 출력에서 자격 증명 제외 |
| 2026-12-15 | IDE | 1.7.43 | Reopen in Container 알림, 모든 메모리 보기, MCP 도구 호출 제한 시간, Steering 크기 경고 끄기 |
| 2026-12-15 | CLI | 3.11.0 | 조직 ID 공급자 디바이스 로그인(`--use-device-flow`), `--workspace-trust=untrusted` |
| 2026-12-14 | CLI | 3.10.3 | `PostToolUse` Hook 결과를 모델에 전달, 서브에이전트 동시 실행, 루트·홈 재귀 삭제 거부 |
| 2026-12-14 | 모델 | — | Claude Fable 5.2, Grok 4.7, GPT 6 Luna, GPT 6.2 Astra가 Active로 전환 |
| 2026-12-11 | IDE | 1.7.25 | Give Feedback 양식, 메모리 가져오기 검토, Steering 크기 경고, 재귀 삭제 검사 |
| 2026-12-10 | CLI | 3.10.2 | `/context show`에 큰 Steering 파일 표시 |
| 2026-12-09 | IDE | 1.7.2 | 채팅 탭 순서·이름 변경, Remote Environments의 Dev Containers 목록, MCP client secret, MCP 제공 Skill |
| 2026-12-09 | CLI | 3.10.1 | MCP client secret 입력, client credentials 로그인 |
| 2026-12-08 | CLI | 3.10.0 | `!` 명령 라이브 터미널 카드, `chat.mouseCapture` |
| 2026-12-07 | CLI | 3.9.0 | **백그라운드 작업**(`Ctrl+B`, `Ctrl+G`), Power에 Hook 포함 |
| 2026-12-04 | IDE | 1.6.42 | 클라우드 세션을 HTTPS Kiro 주소로 제한, 너무 큰 MCP 설치 링크 거부 |
| 2026-12-02 | IDE | 1.6.32 | 워크스페이스 신뢰 보안 수정, MCP 설치 링크 보호 강화 |
| 2026-12-01 | IDE / CLI | 1.6.8 / 3.8.1 | **Kiro reviewer (Preview)** → [Kiro reviewer](/features/reviewer) |
| 2026-12-01 | 모델 | — | Amazon Ergo Preview 제공 시작 |
| 2026-11-30 | IDE / CLI / Web | 1.6.2 / 3.8.0 | **기기 간 Memory 동기화**, 가져오기·내보내기 → [Memory](/features/memory) |
| 2026-11-30 | General | — | **Enterprise Management 정식 출시(GA)** → [Permissions](/features/permissions#enterprise) |
| 2026-11-27 | CLI | 3.7.0 | `UserPromptSubmit` Hook으로 프롬프트 차단, MCP 서버 제공 Skill |
| 2026-11-25 | General | — | 크레딧 공유 한도 설정, AWS SOC 2 Type II 보고서 범위에 포함 |
| 2026-11-24 | General | — | 지인 추천 코드 |
| 2026-11-23 | CLI | 3.6.0 | `SubagentStop` Hook, `/compact` 지시, `/recap`, V2 사용 제한 정책 |
| 2026-11-20 | IDE | 1.5.11 | **원격 개발**: Remote SSH, Dev Containers, 클라우드 세션 **Open in IDE** → [원격 개발](/ide/remote-development) |
| 2026-11-19 | 확장 | 1.5.0 | **Kiro for VS Code** (VS Code 1.145+, 모든 플랜 포함) |
| 2026-11-19 | General | — | 클라우드 세션의 Amazon VPC 연결 (Enterprise, Preview, `us-east-1`) |
| 2026-11-18 | IDE | 1.4.236 | GitLab URL로 Power·Skill 설치, Permission Request Hook, Pre Tool Use 입력 교체, MCP 조직 로그인, 채팅 위치 이동 |
| 2026-11-17 | CLI | 3.5.0 | VPC 클라우드 세션 표시, MCP 조직 로그인(`kiro-cli mcp idp setup`), 로그인 포털(`auth.portalUrl`) |
| 2026-11-16 | IDE | 1.4.215 | 대화 분기(fork), Workflow 크레딧 표시, 프랑크푸르트 리전 클라우드 세션 |
| 2026-11-16 | CLI | 3.4.0 | `PreToolUse`의 `updatedInput`, `PermissionRequest` Hook |
| 2026-11-12 | IDE | 1.4.178 | Workflow 실행 단계별 따라가기, 압축 후 Skill·Steering 다시 불러오기, 큰 Mermaid 다이어그램 가독성 |
| 2026-11-12 | CLI | 3.3.0 | `/copy N`, `/copy last N`, 자동 압축 기준값(`compaction.autoCompactionThreshold`), V2→V3 에이전트 업그레이드 시 allow 규칙 유지 |
| 2026-11-11 | CLI | 3.2.1 | 도구 호출 출력 상세도 설정, 그래픽 세션 없는 Linux 로그인 수정 |
| 2026-11-10 | IDE | 1.4.154 | **Approve for me**와 채팅 권한 모드 메뉴 (Autopilot → Accept file changes) |
| 2026-11-10 | CLI | 3.2.0 | 전체 화면 다이어그램 뷰어(`/diagram`, `Ctrl+]`), CIMD 방식 MCP 로그인, Workflow loop 추가 반복 |
| 2026-11-10 | General | — | 크레딧 공유를 Okta·Microsoft Entra ID 프로필로 확대 |
| 2026-11-05 | IDE | 1.4.121 | Pre/Post Compaction Hook, Workflow Runs 검색, 서브에이전트 메모리 |
| 2026-11-05 | CLI | 3.1.0 | `PreCompact`/`PostCompact` Hook, `/usage`·상태 표시줄에 세션 크레딧, 세션 요약(opt-in), 서브에이전트가 부모 메모리 읽기 |
| 2026-11-03 | CLI | 3.0.0 | **V3 하네스 기본**, Classic(V1)·데스크톱 앱·인라인 자동완성 은퇴, Approve for me 포함 |
| 2026-11-02 | IDE | 1.4.86 | Workflow 실행 전용 탭, Steering 파일 경고 |
| 2026-10-28 | IDE | 1.4.62 | Windows 시스템 전체 설치, 채팅에 파일 끌어다 놓기 개선 |
| 2026-10-22 | IDE | 1.4.26 | 채팅에서 Workflow 시작 빈도 조절 |
| 2026-10-15 | IDE | 1.3.11 | Markdown 파일 렌더링 리뷰 패널 |
| 2026-10-29 | CLI | 2.36.0 | Approve for me, 하위 명령 승인 규칙, ACP 엔진 설정 |
| 2026-10-05 | CLI | 2.28.0 | 클래식에서 3.0 전환, 카테고리 기반 Hook 매칭 |
| — | CLI | 2.33 | V3 워크스페이스 신뢰 |
| — | CLI | 2.13 | CLI 3.0 전역 Hook(`~/.kiro/hooks/`), Introspect 서브에이전트 |
| — | CLI | 2.8.0 | CLI 3.0 early access |
| 2026-06 | 요금 | — | Pro Max 플랜 추가 |

[Workflows](/features/workflows) 페이지를 0.2.0에서, [원격 개발](/ide/remote-development) 페이지를 0.3.0에서, [Memory](/features/memory)·[Kiro reviewer](/features/reviewer)·[여러 세션과 화면 설정](/cli/kmux) 페이지를 0.4.0에서 추가했습니다.

## 갱신 방법 (유지보수자용)

1. [IDE](https://kiro.dev/changelog/ide/)·[CLI](https://kiro.dev/changelog/cli/) 변경 로그에서 새 버전을 확인합니다.
2. `docs/.vitepress/theme/versions.ts`의 기준 버전과 확인 날짜를 고칩니다.
3. 바뀐 기능의 페이지를 고치고, 해당 페이지 front matter의 `sources`를 갱신합니다.
4. 이 페이지의 표에 변경 이력을 추가합니다.
