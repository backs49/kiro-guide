---
sources:
  - https://kiro.dev/docs/mcp/
  - https://kiro.dev/docs/mcp/configuration/
  - https://kiro.dev/docs/mcp/security
  - https://kiro.dev/docs/mcp/examples/
  - https://kiro.dev/docs/cli/mcp/
  - https://kiro.dev/docs/custom-agents/configuration-reference/
  - https://kiro.dev/changelog/cli/3-2/
  - https://kiro.dev/changelog/cli/3-5/
  - https://kiro.dev/changelog/ide/1-4-236/
  - https://kiro.dev/changelog/cli/3-10-1/
  - https://kiro.dev/changelog/cli/3-11-1/
  - https://kiro.dev/changelog/cli/3-13/
  - https://kiro.dev/changelog/ide/1-7-2/
  - https://kiro.dev/changelog/ide/1-7-76/
  - https://kiro.dev/changelog/ide/1-6-42/
  - https://kiro.dev/docs/mcp/usage/
---

# MCP (Model Context Protocol)

<span class="level">L3</span> MCP 서버를 연결하면 문서 검색, 이슈 트래커, DB 조회 같은 외부 기능을 Kiro 에이전트의 **도구**로 쓸 수 있습니다.

## 설정 파일 위치

| 범위 | 경로 |
|------|------|
| 워크스페이스 | `.kiro/settings/mcp.json` |
| 사용자(전역) | `~/.kiro/settings/mcp.json` |
| Custom agent 전용 | 에이전트 설정의 `mcpServers` 필드 → [Custom agents](./custom-agents.md) |

IDE와 CLI는 같은 경로의 설정을 읽습니다.

## 설정 형식

최상위 `mcpServers` 객체 아래에 서버 이름별로 정의합니다.

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

| 키 | 설명 |
|----|------|
| `command`, `args` | 서버 실행 명령과 인자 |
| `env` | 서버에 넘길 환경 변수. 비밀 값은 `${ENV_NAME}`처럼 **환경 변수 참조**로 씀 |
| `disabled` | `true`면 서버 전체 비활성화 |
| `autoApprove` | 확인 없이 실행할 도구 이름 목록 |
| `disabledTools` | 이 서버에서 쓰지 않을 도구 목록 (예: 삭제, 강제 push) |
| `requestTimeout` | 도구 호출 한 번의 전체 제한 시간(밀리초). IDE 1.7.43+ / CLI 3.12.0+. 지정하지 않으면 24시간, `0`은 제한 없음. 이와 별도로 응답이 없는 상태는 원격 5분, 로컬 30분까지 기다림 |
| `timeout` | CLI의 **연결** 제한 시간(밀리초). 도구 호출 시간이 아님 |

## CLI로 서버 추가

```bash
kiro-cli mcp add   # 이름, 범위(scope), 명령, 인자, 환경 변수를 지정
```

대화 중에는 `/mcp`로 연결 상태를 확인합니다.

::: warning TODO(확인 필요)
`kiro-cli mcp add`의 정확한 플래그 이름은 [CLI MCP 문서](https://kiro.dev/docs/cli/mcp/)에서 확인하세요.
:::

## 원격(HTTP) MCP 서버 로그인

OAuth가 필요한 HTTP MCP 서버는 다음 순서로 로그인 방식을 정합니다.

| 상황 | 동작 |
|------|------|
| 설정에 `clientId` 또는 `clientMetadataUrl`이 있음 | 그 값을 우선 사용 |
| 서버가 동적 클라이언트 등록(DCR)을 지원 | 기존처럼 DCR 사용 |
| DCR은 없고 **Client ID Metadata Documents(CIMD)** 를 지원 | CLI 3.2.0+에서 Kiro가 호스팅하는 클라이언트 메타데이터로 로그인. 별도 `oauth` 블록이 필요 없음 |
| 서버 운영자가 Kiro용 client ID를 발급함 | `kiro-cli mcp add`에 `--oauth-client-id <client-id>` 지정 (조직 레지스트리가 그 서버의 OAuth를 관리하는 경우는 제외) |
| 서버가 client secret을 요구 | IDE: 서버를 오른쪽 클릭 → **Set OAuth Client Secret…** (1.7.2+). CLI: `/mcp`에서 서버 행에 `Enter` 또는 `Ctrl+T` (V3, 3.10.1+) |
| 사용자 없이 서비스로 로그인 (client credentials) | CLI 3.10.1+ 로컬 V3에서 아래 명령으로 추가한 뒤 `/mcp`에서 secret 입력 |
| Microsoft Entra ID가 `resource` 값 때문에 로그인을 거부 | `oauth.resource`에 App ID URI(`api://<app-id>`)를 지정하거나 `false`로 보내지 않음 (CLI V3 3.13.0+) |

```bash
kiro-cli mcp add --name <이름> --url <URL> \
  --oauth-mode client-credentials --oauth-client-id <CLIENT_ID> --oauth-issuer <ISSUER>
```

::: warning client secret은 설정 파일에 쓰지 마세요
IDE와 CLI V3는 `mcp.json`의 `clientSecret`을 **무시**합니다. CLI에 입력한 값은 `~/.kiro/secrets.json`에 저장되며, 나만 읽을 수 있지만 **암호화되지는 않습니다.**
:::

::: info 업데이트 후 다시 로그인하라고 나올 때
IDE 1.7.2 / CLI 3.10.0부터 MCP 서버마다 로그인을 따로 보관합니다. 워크스페이스, 워크스페이스 에이전트, Power에 정의한 OAuth 서버는 업데이트 후 **한 번 더 로그인**해야 합니다.
:::

### 조직 로그인 (Organization sign-in)

회사가 허용한 HTTP MCP 서버들은 **조직의 ID 공급자(IdP)로 한 번만 로그인**해 함께 쓸 수 있습니다. 관리자에게 IdP의 issuer와 client ID를 받아 설정합니다.

| | CLI 3.5.0+ (V3) | IDE 1.4.236+ |
|---|---|---|
| 설정 | `kiro-cli mcp idp setup`에 issuer와 client ID 입력 | 관리자가 안내한 공급자를 사용자 MCP 설정에 추가 |
| 로그인 | `/mcp`를 열고 `Enter` | MCP Servers 화면의 **Organization sign-in** 행에서 **Sign in** |

조직 로그인으로 설정된 서버는 로그인하기 전까지 **연결되지 않은 상태**로 남습니다.

직접 설정하려면 **사용자** 설정(`~/.kiro/settings/mcp.json`)의 최상위에 `identityProvider`를 두고, 서버마다 `oauth.mode`를 `browser`(기본값), `enterprise`, `auto` 중에서 고릅니다. 워크스페이스 `mcp.json`에 둔 `identityProvider`는 무시됩니다.

```json
{
  "identityProvider": {
    "issuer": "<ISSUER_URL>",
    "clientId": "<CLIENT_ID>"
  },
  "mcpServers": {
    "<서버 이름>": {
      "url": "<MCP_SERVER_URL>",
      "oauth": { "mode": "enterprise" }
    }
  }
}
```

## 도구 화면을 브라우저로 열기 (MCP App)

CLI 3.11.1부터 자체 화면을 제공하는 MCP 도구는 도구 카드에 표시되고, `Alt+O`를 누르면 가장 최근 화면이 브라우저에서 열립니다(대화형 V3). 화면 내용은 MCP 서버가 만든 것이므로 **신뢰하는 서버의 것만** 여세요.

## Custom agent에서 MCP 도구 지정

에이전트 설정의 `tools` 목록에서 다음 표기를 쓸 수 있습니다.

| 표기 | 의미 |
|------|------|
| `*` | 내장 도구 + 모든 MCP 도구 |
| `@builtin` | 모든 내장 도구 |
| `@<서버 이름>` | 해당 MCP 서버의 모든 도구 |

`includeMcpJson`으로 워크스페이스·사용자 `mcp.json`의 서버를 포함할지 정하고, 서로 다른 서버가 같은 이름의 도구를 내놓으면 `toolAliases`로 구분합니다.

## 보안 원칙

::: danger MCP 서버는 Kiro 샌드박스 밖에서 실행됩니다
MCP 서버는 내 PC에서 내 권한으로 동작하는 프로그램입니다. 다음을 지키세요.
:::

1. **출처를 확인한 서버만** 설치합니다. 웹 페이지의 설치 링크를 눌렀다면 승인하기 전에 표시되는 서버 설정을 읽으세요. IDE 1.6.42부터 너무 커서 검토할 수 없는 링크는 거부됩니다.
2. **토큰은 하드코딩하지 않습니다.** `${GITHUB_TOKEN}`처럼 환경 변수를 참조하고, 설정 파일 권한을 `chmod 600`으로 제한합니다.
3. **`autoApprove`는 읽기 전용 도구에만** 씁니다. 쓰기·삭제 도구는 매번 확인하게 둡니다.
4. **위험한 도구는 `disabledTools`로 막습니다.**
5. **DB 연결은 읽기 전용 계정**으로, 운영 DB가 아닌 개발 DB에만 연결합니다.
6. 신뢰하지 않은 워크스페이스에서는 `autoApprove`에 있는 도구도 매번 승인을 요청합니다. CLI V3는 신뢰하기 전에는 워크스페이스의 MCP 서버를 아예 로드하지 않고, IDE 1.7.76부터는 내가 사용자 설정에 등록한 MCP 서버도 신뢰하기 전까지 시작하지 않습니다. 처음 받은 저장소는 `.kiro/settings/mcp.json`을 먼저 읽어 본 뒤 신뢰하세요.

## 조직 정책

회사가 Kiro Enterprise를 쓰면 관리자가 MCP 사용을 제한할 수 있습니다. 사용할 수 없는 서버가 있다면 관리자 정책을 먼저 확인하세요.
