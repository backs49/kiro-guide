---
sources:
  - https://kiro.dev/docs/powers/
  - https://kiro.dev/docs/powers/installation/
  - https://kiro.dev/docs/powers/create
  - https://kiro.dev/blog/introducing-powers/
  - https://github.com/kirodotdev/powers
  - https://kiro.dev/changelog/ide/1-4-236/
  - https://kiro.dev/changelog/cli/3-9/
---

# Powers

<span class="level">L3</span> Power는 **에이전트 지시문 + (선택) Steering + (선택) MCP 설정**을 하나로 묶어 필요할 때만 활성화되게 만든 확장 패키지입니다. 처음부터 모든 도구를 로드하지 않고, 관련 요청이 왔을 때만 켜지므로 컨텍스트 낭비가 적습니다.

## 설치

| 방법 | 설명 |
|------|------|
| 공식 Powers 목록 | [kiro.dev/powers](https://kiro.dev/powers)에서 **Add to Kiro** 버튼 |
| IDE Powers 패널 | 목록에서 검색·설치 |
| 사용자 지정 Power | Powers 패널의 **Add Custom Power**에서 GitHub·GitLab 저장소 또는 로컬 폴더 지정 |

IDE 1.4.236(2026-11-18)부터 공개 **GitLab** URL로도 Power를 설치하고 Skill을 가져올 수 있습니다. 사내(self-hosted) GitLab은 먼저 설정 `kiroAgent.powers.trustedGitLabHosts`에 호스트를 추가해야 합니다.

::: danger 설치 전에 확인
공식 문서도 Power를 설치하기 전에 **소스와 요청하는 접근 권한을 검토**하라고 권장합니다. 특히 MCP 서버를 포함한 Power는 내 PC에서 프로그램을 실행합니다.
:::

## 제거

- IDE: Powers 패널에서 **Uninstall**
- CLI:

```bash
/powers uninstall <POWER_NAME>
# 또는
kiro-cli powers uninstall <POWER_NAME>
```

## 형식

Power는 두 가지 형식이 있습니다. 설치 경험은 같습니다.

| 형식 | 설명 |
|------|------|
| Agent Plugins 형식 (`plugin.json`) | 새 형식 |
| `POWER.md` 형식 | 이전(legacy) 형식 |

`POWER.md`는 **front matter + 에이전트 지시문**으로 이루어지며, front matter가 언제 Power가 활성화될지 정합니다. Steering 파일과 MCP 설정은 선택 사항이라 단순한 Power는 `POWER.md` 하나로 충분합니다.

`plugin.json`의 필수 필드는 `$schema`, `name`(kebab-case), `version`, `description`, `author`(최소한 `name`), `keywords`(활성화에 쓰는 단어)입니다. 폴더 구조는 다음과 같습니다.

```text
<power 이름>/
├── plugin.json          # 필수
├── mcp.json
├── hooks.json           # 1.1 형식, CLI 3.9.0+
├── dev.kiro/
│   ├── INSTRUCTIONS.md  # POWER.md 본문에 해당
│   └── steering/
└── skills/<스킬 이름>/SKILL.md
```

::: warning TODO(확인 필요)
이전 형식인 `POWER.md` front matter의 필수 키는 확인하지 못했습니다. [Create powers 문서](https://kiro.dev/docs/powers/create)와 공식 예시 저장소 [kirodotdev/powers](https://github.com/kirodotdev/powers)를 참고하세요.
:::

### Power에 Hook 넣기 (CLI 3.9.0+)

Agent Plugins **1.1** 형식의 Power는 `hooks.json`으로 Hook을 함께 배포할 수 있습니다(CLI V3).

- 이벤트: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`
- 형식은 `.kiro/hooks/*.json`과 **다릅니다.** 최상위 `hooks` 객체 아래 이벤트 이름마다 `{ "command": ..., "args": [...] }` 목록을 둡니다.
- `plugin.json`의 `$schema`는 `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json`이어야 하고, `hooks.json`과 `mcp.json`도 같은 1.1.0 버전을 써야 합니다.
- `hooks.json`이 잘못되면 Power 전체가 로드되지 않습니다.

Hook은 내 PC에서 명령을 실행하므로, 설치하기 전에 `hooks.json`을 읽어 보세요.

## 팀에서 활용하는 방법

- 팀에서 자주 쓰는 MCP 서버와 사용 규칙을 Power로 묶어 배포하면, 팀원이 MCP 설정과 Steering을 따로 맞출 필요가 줄어듭니다.
- 사내 Power 저장소는 `<YOUR_ORG>/kiro-powers` 처럼 별도 저장소로 관리하고, 변경은 PR 리뷰를 거치게 합니다.
