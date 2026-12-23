---
sources:
  - https://kiro.dev/docs/cli/headless/
  - https://kiro.dev/docs/getting-started/authentication/
  - https://kiro.dev/blog/introducing-headless-mode/
  - https://kiro.dev/changelog/cli/2-0/
  - https://kiro.dev/docs/cli/agent-harness/
  - https://kiro.dev/changelog/cli/3-0/
  - https://kiro.dev/docs/permissions/
  - https://kiro.dev/changelog/cli/3-11/
---

# Headless 모드 (스크립트·CI 연동)

<span class="level">L3</span> Headless 모드는 대화형 화면 없이 프롬프트를 실행하고 결과를 표준 출력으로 내보낸 뒤 종료합니다. 셸 스크립트나 CI 파이프라인에서 Kiro를 호출할 때 씁니다. CLI 2.0부터 지원합니다.

## 기본 사용법

```bash
# 프롬프트를 인자로 전달
kiro-cli chat --no-interactive "build.gradle 의 의존성 목록을 마크다운 표로 출력해 줘"

# 파이프로 전달
printf '%s\n' "src/main/java 의 TODO 주석을 파일별로 정리해 줘" | kiro-cli chat --no-interactive
```

- Headless 모드에서는 TUI를 쓸 수 없습니다.

::: warning 어떤 하네스로 실행되나 (CLI 3.0.0+)
대화형은 V3가 기본이지만, Headless는 다릅니다.

- `--trust-all-tools`, `--cloud`, `--repo`를 쓰는 스크립트 → **V3**
- 그 밖의 스크립트 → **V2**
- Classic을 지정한 Headless 실행은 Headless 기본값으로 옮겨지고 알림이 출력됩니다.

CI 결과가 로컬과 다르면 어느 하네스로 실행됐는지 먼저 확인하세요. 하네스를 고정하려면 `--v2`/`--v3` 플래그를 쓸 수 있습니다. → [CLI V3와 V2 하네스](./v2-vs-v3.md)
:::
- 도구 승인을 사람이 할 수 없으므로 필요한 도구를 미리 신뢰해야 합니다.

```bash
# 필요한 도구만 신뢰 (권장)
kiro-cli chat --no-interactive --trust-tools=read,grep "..."

# 모든 도구 신뢰 (격리된 CI 러너에서만)
kiro-cli chat --no-interactive --trust-all-tools "..."
```

`--trust-tools`는 V3에서 도구 ID(`read_file`, `grep_search` 등)를 받고, CLI 3.3.0부터는 `read`, `write`, `grep` 같은 V2 이름과 `@서버/도구`, `@builtin`, 와일드카드도 받습니다. V3에서 웹 검색을 허용하려면 `--trust-tools=web_search`를 씁니다(3.6.2+). MCP 서버는 첫 턴 전에 `mcp.noInteractiveTimeout`까지 연결을 기다립니다(3.8.1+).

반복해서 쓰는 정책이라면 플래그 대신 범위를 좁힌 `permissions.yaml` allow 규칙을 쓰는 방법을 공식 문서가 권장합니다. → [Permissions](/features/permissions)

### 신뢰하지 않는 저장소에서 실행하기 {#untrusted}

CLI 3.11.0부터 `--workspace-trust=untrusted`를 붙이면 그 폴더의 MCP 서버, 에이전트, Hook, Steering, Skill 같은 **워크스페이스 설정을 읽지 않습니다.** 외부 기여자의 PR이나 아직 검토하지 않은 저장소를 CI에서 다룰 때 씁니다.

```bash
kiro-cli chat --no-interactive --v3 --workspace-trust=untrusted --trust-tools=read,grep "..."
```

- 사용자 수준 설정과 권한 규칙은 그대로 적용됩니다. 단, Hook은 내 것도 포함해 **하나도 실행되지 않습니다.**
- **샌드박스가 아닙니다.** 셸 명령까지 제한하려면 로컬 샌드박스를 필수로 요구하는 `--sandbox`를 함께 검토하세요.
- V3 전용이며, 그 폴더의 에이전트를 `--agent`로 지정하면 종료 코드 `4`로 끝납니다. 클라우드 세션에서는 쓸 수 없습니다.

## 인증: API 키

Headless 모드에서는 브라우저 로그인 대신 **API 키**를 씁니다.

1. [app.kiro.dev](https://app.kiro.dev/)의 **API Keys** 메뉴에서 키를 만듭니다.
2. 키를 `KIRO_API_KEY` 환경 변수로 전달합니다. 이 변수가 있으면 CLI는 브라우저 로그인 절차를 건너뜁니다.

```bash
export KIRO_API_KEY=<API_KEY>   # 로컬 테스트용. 셸 기록에 남지 않도록 주의
kiro-cli whoami                 # 어떤 인증 방식이 쓰이는지 확인
```

::: danger API 키 관리
- API 키를 코드, 설정 파일, 스크립트에 **절대 하드코딩하지 마세요.** CI의 시크릿 저장소를 쓰세요.
- 같은 머신에 브라우저 로그인 세션이 있으면 그쪽이 우선합니다. CI 러너에서는 `kiro-cli whoami`로 확인하세요.
:::

## GitHub Actions 예시: PR 변경분 요약

PR이 열리면 변경 내용을 요약해 작업 로그에 남기는 예시입니다. 저장소 **Settings → Secrets and variables → Actions**에 `KIRO_API_KEY`를 등록해 두었다고 가정합니다.

```yaml
name: kiro-pr-summary
on:
  pull_request:

permissions:
  contents: read

jobs:
  summary:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install Kiro CLI
        run: curl -fsSL https://cli.kiro.dev/install | bash
      - name: Summarize changes
        env:
          KIRO_API_KEY: ${{ secrets.KIRO_API_KEY }}
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > /tmp/pr.diff
          kiro-cli chat --no-interactive --trust-tools=read \
            "/tmp/pr.diff 파일을 읽고 변경 요약과 리뷰 시 주의할 점을 한국어로 정리해 줘"
```

::: warning TODO(확인 필요)
- 설치 스크립트가 `kiro-cli`를 설치하는 경로와, CI 러너에서 `PATH`에 추가가 필요한지 여부.
:::

## 그 밖의 플래그

| 플래그 | 의미 |
|--------|------|
| `--sandbox` | 로컬 명령 샌드박스를 필수로 요구. 켤 수 없으면 작업을 시작하지 않고 종료 |
| `--cloud` | 관리형 클라우드 샌드박스에서 실행 (V3) |
| `--repo <owner/repo>` | 클라우드 작업에 저장소 추가. 쉼표로 여러 개 지정 |
| `--require-mcp-startup` | MCP 서버가 시작되지 않으면 종료 코드 `3`으로 실패 (V3) |

PR 리뷰가 목적이라면 공식 GitHub Action이 있는 [Kiro reviewer](/features/reviewer#github-actions)도 살펴보세요.

## 활용 아이디어

| 용도 | 프롬프트 예 |
|------|-------------|
| PR 요약 | 변경 요약, 리스크, 테스트 포인트 정리 |
| 릴리스 노트 초안 | 태그 사이 커밋 로그를 사용자용 문장으로 정리 |
| 문서 점검 | README의 실행 방법이 실제 `build.gradle`과 맞는지 확인 |
| 정적 분석 결과 해설 | 정적 분석 리포트 파일을 읽고 우선순위 정리 |

자동으로 코드를 **수정해 커밋까지** 하게 하는 구성은 권한 범위가 커지므로, 처음에는 읽기 전용 작업부터 시작하세요.
