---
sources:
  - https://kiro.dev/docs/permissions/
  - https://kiro.dev/docs/ide/whats-new-v1/permissions/
  - https://kiro.dev/docs/cli/v3/new-features/
  - https://kiro.dev/docs/custom-agents/configuration-reference/
  - https://kiro.dev/docs/privacy-and-security/
  - https://kiro.dev/docs/ide/chat/terminal/
  - https://kiro.dev/docs/enterprise/governance/permissions/
  - https://kiro.dev/docs/cli/v3/migration-guide/
  - https://kiro.dev/changelog/cli/2-36/
  - https://kiro.dev/changelog/ide/1-4-154/
  - https://kiro.dev/changelog/cli/3-4/
  - https://kiro.dev/changelog/ide/1-7-25/
  - https://kiro.dev/changelog/ide/1-7-76/
  - https://kiro.dev/changelog/cli/3-10-3/
  - https://kiro.dev/changelog/cli/3-13/
  - https://kiro.dev/changelog/general/enterprise-management-generally-available/
  - https://kiro.dev/changelog/general/enterprise-management-local-sandbox/
---

# Permissions

<span class="level">L3</span> Permissions는 에이전트가 **어떤 도구를 승인 없이, 승인 후, 또는 전혀 쓰지 못하게** 할지 정하는 규칙입니다.

## 계층 구조 (IDE 1.0+ / CLI V3 하네스)

Kiro의 공용 기본 권한 위에 다음 규칙이 차례로 덧씌워집니다.

```text
Kiro 내장 기본값
  └─ 사용자(user) 규칙
      └─ 워크스페이스(workspace) 규칙
          └─ 에이전트(agent) 규칙
              └─ 세션(session) 규칙
```

그 위에 설정으로 바꿀 수 없는 **보안 불변 규칙(hardcoded security invariants)** 이 있습니다.

## 규칙 파일 위치

| 범위 | 위치 |
|------|------|
| 사용자 | `~/.kiro/settings/permissions.yaml` |
| 워크스페이스 | `~/.kiro/workspace-roots/<hash>/permissions.yaml` (프로젝트 폴더가 아니라 홈 디렉터리 아래에 저장) |
| 에이전트 | Custom agent 설정의 `permissions` 필드 → [Custom agents](./custom-agents.md) |
| 세션 | `/tools`, `--trust-*` 플래그 등 세션 범위 덮어쓰기 |

## 효과(effect)와 우선순위

| effect | 의미 |
|--------|------|
| `deny` | 거부 |
| `ask` | 사용자에게 확인 |
| `allow` | 승인 없이 허용 |
| `evaluate` | 판단을 다음 단계에 맡김 |

우선순위는 **`deny` > `ask` > `allow` > `evaluate`** 입니다. `deny` 규칙은 어느 범위에 있든 항상 이깁니다. 조직(Enterprise) 관리자 정책은 `deny`와 `ask`만 쓸 수 있고 `allow`는 쓸 수 없습니다.

## 규칙 작성 예

공식 문서에 나온 형태는 `rules:` 목록의 각 항목에 `capability`, `match`(glob 패턴 목록), `effect`를 짝지은 것입니다.

```yaml
# ~/.kiro/settings/permissions.yaml
rules:
  - capability: shell
    match: ["./gradlew test*", "./gradlew build*", "git status", "git diff*"]
    effect: allow
  - capability: shell
    match: ["git push*", "rm -rf*"]
    effect: deny
```

- `match`에 맞더라도 제외할 패턴은 `exclude`에 적습니다. 예: `match: ["npm *"]`, `exclude: ["npm publish*"]`
- 셸 패턴에서는 `*`만 쓸 수 있습니다(`**`, `?`, 문자 클래스는 미지원). `;`, `&&`, `||`, `|`로 이은 명령은 **나눠서 하나씩** 검사합니다.
- 패턴은 **정규식이 아니라 glob**입니다. V2 규칙에서 옮길 때는 `^`, `$`를 지우고 `.*`를 `*`로 바꾸며, 복잡한 정규식은 여러 규칙으로 나눕니다.
- V3에서 서브에이전트의 도구 호출은 **부모 세션 정책도 허용할 때만** 승인 없이 실행됩니다.

::: info 환경 변수를 설정하는 명령도 확인합니다
IDE 1.7.2 / CLI 3.10.0부터 `export A=1; ls`처럼 변수를 설정하는 셸 명령은 `allow` 규칙이 없으면 승인을 요청합니다. 스크립트가 갑자기 멈춘다면 이 변경을 확인하세요.
:::

### 규칙이 없을 때의 기본 동작

| 동작 | 기본값 |
|------|--------|
| 워크스페이스 안(`./**`) 파일 읽기 | 허용 |
| 자주 쓰는 읽기 전용 Git 명령, `pwd`·`whoami`·`uname` | 허용 |
| `.git/**`, `.vscode/**`, `*.code-workspace`, `agents`·`hooks`·`workflows`·`powers` 폴더에 쓰기 | **항상 확인** |
| Kiro의 일부 설정·상태 경로에 쓰기 | **항상 거부** |
| 그 밖의 동작 | 확인 |

## Approve for me {#approve-for-me}

**Approve for me**를 켜면 규칙이 정하지 않은 동작을 모델이 판단해, 안전하면 승인하고 위험하면 막고 애매하면 사용자에게 묻습니다. 대신 승인된 호출은 도구 카드에 "Approved for you"로 표시됩니다.

| 클라이언트 | 지원 | 켜는 방법 |
|------------|------|-----------|
| IDE | 1.4.154+ (2026-11-10) | 채팅 입력창의 권한 모드 메뉴에서 **Approve for me**. 기본값은 What's new의 "Use Approve for me by default" 또는 명령 팔레트 → [권한 모드](/ide/models-and-modes) |
| CLI V3 대화형 | 2.36.0+ | `/permissions` → **Policies**. 워크스페이스별로 저장 |

- 내부적으로는 `evaluate` 효과로 동작하므로, 이미 있는 `deny`·`ask`·`allow` 규칙이 먼저 적용됩니다. 위험한 명령은 `deny` 규칙으로 막아 두세요.
- `permissions.yaml`에서는 `policies:` 아래의 `approve-for-me` 프리셋으로 나타납니다.

### 막힌 동작을 언제 물어보나

- **IDE 1.7.76+**: 일상적인 동작을 되묻는 일이 줄었습니다. 어떤 동작을 막은 뒤 에이전트의 다음 시도도 막아야 하면 이유와 함께 사용자에게 묻습니다. 막은 횟수가 20번이 되어도 묻습니다. IDE에는 이 기준을 바꾸는 설정이 없습니다.
- **CLI 3.13.0+**: 한 번 막히면 바로 묻습니다(이전에는 세 번). 아래 전역 설정으로 바꾸며, CLI를 다시 시작하면 적용됩니다.

| 설정 | 값 | 기본값 | 사용자에게 묻는 시점 |
|------|----|--------|----------------------|
| `approveForMe.breakerConsecutiveSteps` | 0~10 | 1 | 연달아 이만큼 막혔을 때 |
| `approveForMe.breakerTotalBlocks` | 0~100 | 20 | 막은 동작이 모두 이만큼 되었을 때 |

`0`으로 두면 막아야 할 동작이 나올 때마다 묻습니다.

```bash
kiro-cli settings approveForMe.breakerConsecutiveSteps 3
```

## 재귀 삭제 보호

IDE 1.7.25 / CLI V3 3.10.3부터 `rm -rf` 같은 재귀 삭제를 실행 전에 검사합니다.

| 대상 | 동작 |
|------|------|
| 드라이브·파일 시스템 루트, 홈 폴더 | **거부**. `allow` 규칙이 있어도 실행되지 않음 |
| 워크스페이스나 홈 폴더를 포함하는 상위 폴더 | 매번 확인. 규칙으로 저장할 수 없음 |

명령 글자만 보고 판단하므로 변수, 명령 치환, `cd` 뒤의 상대 경로처럼 실행할 때 정해지는 대상은 놓칠 수 있습니다. 위험한 삭제는 계속 `deny` 규칙으로 막아 두세요.

## 신뢰하지 않는 폴더에서 Headless 실행

CLI 3.11.0부터 `--workspace-trust=untrusted`를 붙이면 그 폴더의 MCP 서버·에이전트·Hook·Steering·Skill을 건너뜁니다. **샌드박스는 아닙니다.** → [Headless 모드](/cli/headless#untrusted)

## Hook으로 승인 요청에 답하기

CLI 3.4.0 / IDE 1.4.236부터 `PreToolUse` Hook이 도구 입력을 바꾸거나 허용·확인·거부를 정할 수 있고, 새 `PermissionRequest` Hook이 승인 요청 직전에 `allow`/`deny`로 답할 수 있습니다. 어느 Hook이든 `deny`가 `allow`를 이기며, Hook의 답은 **그 호출 한 번에만** 적용되고 규칙으로 저장되지 않습니다. 정책의 `deny`나 보호 경로·조직 확인은 Hook으로 넘을 수 없습니다. → [Hooks](/features/hooks#tool-hooks)

## Capability (권한 대상)

규칙은 도구 단위가 아니라 **capability(능력) 단위**로 씁니다. 공식 문서에 나온 capability는 다음과 같습니다. 이 밖에 묶음을 뜻하는 `all`, `builtin`, `filesystem`도 있습니다.

| Capability | 의미 |
|------------|------|
| `fs_read` | 파일 읽기 |
| `fs_write` | 파일 쓰기 |
| `shell` | 셸 명령 실행 |
| `web_fetch` | 웹 페이지 가져오기 |
| `web_search` | 웹 검색 |
| `mcp` | MCP 도구 호출 |
| `subagent` | 서브에이전트 실행 |
| `skill` | Skill 사용 |
| `power` | Power 사용 |
| `context` | 컨텍스트 관련 |
| `diagnostics` | 진단 정보 |
| `sandbox_network` | 샌드박스 네트워크 접근 |

## V2와 V3 하네스 차이

| | CLI V2 하네스 | IDE 1.0+ / CLI V3 하네스 (3.0.0+ 기본) |
|---|------------------|--------------------|
| 설정 위치 | 에이전트 설정의 `toolsSettings`, `allowedTools` | `permissions.yaml`(사용자·워크스페이스) + 에이전트 설정의 `permissions` |
| 호환 | — | **`toolsSettings`를 읽지 않음** → 옮겨 써야 함 |
| 세션 중 조정 | `/tools trust-all`, `/tools reset` | `/tools`·플래그는 세션 범위 덮어쓰기, `/permissions`로 정책 관리 |

## 조직 정책 (Enterprise Management) {#enterprise}

2026-11-30에 **Enterprise Management**가 정식 출시(GA)되었습니다. 관리자가 AWS 콘솔의 **Controls** 페이지에서 권한 규칙, 설정, 배포 파일을 정책 하나로 관리합니다.

- `us-east-1`과 `eu-central-1`에서 IAM Identity Center, Okta, Entra ID 프로필에 제공됩니다. 기존 프로필을 옮기면 **되돌릴 수 없습니다.**
- 정책이 겹치면 `deny`가 이깁니다.
- 관리자는 명령과 로컬 MCP 서버의 **로컬 샌드박스**를 필수로 지정할 수 있고, 개발자는 끌 수 없습니다. CLI 3.7.0+ 또는 IDE 1.6.2+가 필요합니다. Windows에서는 IDE 1.7.76 / CLI 3.13.0으로 올린 뒤 관리자 권한으로 샌드박스 설정(`/sandbox setup`)을 다시 실행해야 합니다. 이 항목은 2026-11-17에 `us-east-1` Preview로 발표되었습니다.

## 실무 권장 설정

| 작업 | 권장 |
|------|------|
| 코드 읽기·검색 | 허용 |
| 파일 쓰기 | 프로젝트 폴더 안에서만, 처음에는 확인 |
| 셸 명령 | 빌드·테스트 명령(`./gradlew test` 등)만 허용, 나머지는 확인 |
| `git push`, 배포, DB 변경 | 항상 확인 또는 거부 |
| 웹 접근 | 필요할 때만 확인 후 허용 |

::: danger Supervised 모드는 권한 통제가 아닙니다
Supervised 모드는 변경을 검토하는 워크플로일 뿐 보안 통제가 아닙니다. 위험한 동작은 Permissions로 막으세요. → [모델 · 에이전트 동작](/ide/models-and-modes)
:::
