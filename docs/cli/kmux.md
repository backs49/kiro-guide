---
sources:
  - https://kiro.dev/docs/cli/kmux/
  - https://kiro.dev/docs/cli/terminal-ui/
  - https://kiro.dev/docs/cli/terminal-ui/themes/
  - https://kiro.dev/docs/cli/fullscreen/
  - https://kiro.dev/changelog/cli/3-9/
  - https://kiro.dev/changelog/cli/3-10/
  - https://kiro.dev/changelog/cli/3-12/
  - https://kiro.dev/changelog/cli/3-13/
  - https://kiro.dev/docs/reference/settings/
---

# 여러 세션과 화면 설정 (kmux · 테마)

<span class="level">L2</span> CLI 3.6~3.13에서 늘어난 터미널 화면 기능을 모았습니다. 모두 **V3 하네스** 기준입니다.

## kmux: 여러 세션을 나란히 {#kmux}

CLI 3.12.0(2026-12-17)부터 한 프로젝트의 여러 Kiro 세션을 **탭과 분할 화면**으로 띄울 수 있습니다. 사이드바에는 어느 세션이 내 답을 기다리는지 표시됩니다. macOS, Linux, Windows에서 동작하며 Lite 모드와 비대화형 실행에서는 쓸 수 없습니다.

```bash
kiro-cli kmux                  # 현재 폴더에서 시작
kiro-cli kmux --resume         # 최근 프로젝트를 저장된 배치로 다시 열기
kiro-cli kmux --resume-picker  # 목록에서 고르기
```

채팅 중에는 `/kmux` 또는 `Ctrl+Q`를 두 번 눌러 들어갑니다. kmux 안에서는 **`Ctrl+Q`를 먼저 누른 뒤** 다음 키를 누릅니다.

| 키 | 동작 |
|----|------|
| `%` / `"` | 오른쪽 / 아래로 분할 |
| 방향키 | 분할 화면 사이 이동 |
| `a` | 새 세션 |
| `t` | 현재 세션에서 갈라진 대화(tangent) 시작 |
| `n` / `p`, `1`~`9` | 다음 / 이전 탭, 번호로 탭 선택 |
| `Space` | 가장 오래 기다린 세션으로 이동 |
| `x` / `&` | 화면 닫기 / 탭 닫기 |
| `b` | 사이드바 켜기·끄기 |
| `?` | 단축키 검색 |
| `d` | kmux에서 나가 채팅 하나로 돌아가기 |

- 화면을 닫아도 **작업 중인 세션은 계속 실행**됩니다. 보이지 않는 유휴 세션은 기본 30분 뒤 멈춥니다(`chat.kmux.idleStopMinutes`).
- `--resume`은 배치만 되살립니다. 끊긴 작업을 다시 실행하지는 않습니다.
- `Ctrl+Q`가 터미널과 겹치면 `chat.keybindings.kmuxPrefix`로 바꿉니다.

::: warning 세션끼리 내용을 읽을 수 있습니다
같은 프로젝트의 세션은 기본으로 서로의 대화를 찾아 읽고 메시지를 보낼 수 있습니다. 한 세션이 읽은 내용이 다른 세션으로 전달될 수 있다는 뜻입니다. 막으려면 kmux를 시작하기 전에 끄세요.

```bash
kiro-cli settings chat.sessionAwareness false
kiro-cli settings chat.sessionMessaging false
```
:::

## 백그라운드 작업 {#background-jobs}

CLI 3.9.0부터 오래 걸리는 셸 명령과 대부분의 서브에이전트가 백그라운드에서 실행되어 대화가 막히지 않습니다. 60초가 지나도 끝나지 않은 명령은 Kiro가 자동으로 옮기며, `/settings`나 `chat.enableAutoBackground`로 끌 수 있습니다.

| 키 | 동작 |
|----|------|
| `Ctrl+B` | 실행 중인 셸 명령을 백그라운드로 (입력창이 비어 있을 때) |
| `Ctrl+G` | 작업·서브에이전트 모니터 열기 |
| 모니터에서 `x` / `Ctrl+X` 두 번 | 선택한 작업 / 모든 작업 중지 |

## 전체 화면과 마우스

- `/fullscreen`으로 전체 화면과 인라인을 오갑니다. CLI 3.6부터 마지막에 고른 모드로 다음 세션을 시작합니다.
- CLI 3.10.0부터 macOS·Linux 전체 화면에서 `!` 명령(예: `!git log`)이 **라이브 터미널 카드**로 실행됩니다. `Ctrl+\`로 프로그램과 채팅 사이의 키 입력을 전환합니다. PATH에 Perl이 있어야 합니다.
- 두 번 클릭하면 단어·경로·URL, 세 번 클릭하면 한 줄을 복사합니다(3.10.0+).
- 터미널이나 tmux의 텍스트 선택을 그대로 쓰려면 마우스를 돌려줍니다. 새 세션부터 적용됩니다.

  ```bash
  kiro-cli settings chat.mouseCapture off
  ```

- CLI 3.8.1부터 tmux 3.2 이상에서는 별도 설정 없이 복사됩니다. 그래도 안 되면 `~/.tmux.conf`에 `set -g set-clipboard on`을 추가합니다.
- CLI 3.13.0에서 SSH·tmux로 접속했을 때 화면을 다시 그리는 출력량이 줄었습니다.

## 테마 (`/theme`)

CLI 3.12.0부터 `/theme`에서 **Default** 또는 **Classic** 모양과 색상 팔레트를 고릅니다.

```text
/theme                # 고르기 화면
/theme classic        # Classic 모양
/theme classic nord   # Classic 모양 + nord 팔레트
```

- 직접 만든 테마는 `~/.kiro/themes/<id>.json`에 둡니다. 필수 키는 `"version": 1`뿐입니다. 워크스페이스 폴더의 테마는 읽지 않습니다.
- Lite 모드에서는 테마가 적용되지 않습니다.

::: info 없어진 `kiro-cli theme`과는 다릅니다
`kiro-cli theme` 명령은 3.0.0에서 없어졌습니다. `/theme`은 대화형 화면에서 쓰는 새 슬래시 명령입니다.
:::
