---
sources:
  - https://kiro.dev/docs/memory/
  - https://kiro.dev/changelog/general/memory-across-devices/
  - https://kiro.dev/changelog/ide/memory-sync-in-kiro-ide/
  - https://kiro.dev/changelog/cli/memory-sync-in-kiro-cli/
  - https://kiro.dev/changelog/ide/1-7-25/
  - https://kiro.dev/changelog/ide/1-7-43/
  - https://kiro.dev/changelog/web/
  - https://kiro.dev/changelog/general/memory-and-multiple-profiles/
---

# Memory

<span class="level">L2</span> Memory는 Kiro가 대화에서 알게 된 **선호와 사실**을 저장해 두었다가 다음 세션에서 다시 쓰는 기능입니다. 2026-11-30(IDE 1.6.2 / CLI 3.8.0)부터 같은 계정의 다른 기기와 Kiro Web으로 **동기화**할 수 있습니다.

## Steering과 무엇이 다른가

| | Steering | Memory |
|---|---|---|
| 작성 | 사람이 마크다운으로 작성 | Kiro가 대화 중에 저장 (또는 가져오기) |
| 공유 | Git으로 팀과 공유 | 개인용. 같은 계정의 내 기기끼리만 동기화 |
| 알맞은 내용 | 팀 규칙, 아키텍처, 금지 사항 | 개인 선호, 반복해서 알려 주던 사실 |

팀이 함께 지켜야 하는 규칙은 Memory가 아니라 [Steering](./steering.md)에 두세요.

## 사용 단계 (IDE 1.5.11+)

기본값은 **꺼짐**입니다. Memories 화면의 톱니바퀴 메뉴나 명령 팔레트의 **Kiro: Change Memory Setting**에서 고릅니다. 워크스페이스 설정으로는 바꿀 수 없는 사용자별 설정입니다.

| 단계 | 의미 |
|------|------|
| **Use and create new memories** | 저장된 메모리를 쓰고 새로 저장 |
| **Use but don't create** | 쓰기만 하고 새로 저장하지 않음 |
| **Don't use** (기본값) | 사용 안 함 |

신뢰하지 않은 워크스페이스에서는 메모리를 읽기만 하고 추가·수정·삭제하지 않습니다.

## 확인하고 지우기

- IDE의 **Memories** 화면에서 검색·정렬·필터링하고, 항목을 오른쪽 클릭해 지웁니다. 각 메모리를 Kiro가 몇 번 썼는지도 표시됩니다.
- IDE 1.7.43부터 **현재 창에 열려 있지 않은 저장소의 메모리까지** 모두 표시됩니다. 현재 창의 것만 보려면 **Applies to** 필터를 **This workspace**로 바꿉니다.
- 내용을 고치려면 채팅에서 Kiro에게 요청합니다.
- CLI에서는 로컬 V3 세션에서 `/memories`를 씁니다. `config`에서 사용 단계를 고르고(꺼짐은 **Off**로 표시), `list`에서 메모리별 동기화 상태를 봅니다.
- Kiro Web에서는 **Agent Config → Memory**에서 계정에 저장된 메모리를 보고 지울 수 있습니다.

## 기기 간 동기화

동기화는 기본으로 꺼져 있고, 한 번 켜면 **계정 전체**에 적용됩니다.

| 클라이언트 | 켜는 방법 |
|------------|-----------|
| IDE 1.6.2+ | Memories 화면 톱니바퀴 → **Sync memories across your account** |
| CLI 3.8.0+ (로컬 V3) | `/memories` → `config` → **Sync memories across your account**에서 `Space` |

- 세션을 시작할 때와 약 5분마다 동기화되고, 받아 온 메모리는 **다음 세션**부터 에이전트에 전달됩니다.
- IAM Identity Center나 외부 ID 공급자 프로필은 **관리자가 먼저 허용**해야 합니다. CLI에 API 키로 로그인한 경우에는 쓸 수 없습니다.
- 동기화를 켠 상태에서 지우면 클라우드와 모든 기기에서 지워집니다. 끈 상태에서 지우면 그 기기에서만 지워지고, 나중에 켜도 삭제가 반영되지 않습니다.

## 가져오기와 내보내기

IDE 1.6.2+ / CLI 3.8.0+에서 Memory를 꺼 둔 상태에서도 쓸 수 있습니다.

- **가져오기**: CLI는 `/memories`의 import, IDE는 톱니바퀴 → **Import memories…**. 안내되는 프롬프트를 Claude Code나 Codex 같은 다른 도구에 붙여 넣어 `.jsonl` 파일을 만들고 올립니다. IDE 1.7.25부터 **Next: review**에서 추가할 항목을 먼저 확인하며, **Save import**를 누르기 전에는 저장되지 않습니다.
- **내보내기**: IDE는 톱니바퀴 → **Export memories…**, CLI는 `/memories`의 export. CLI는 클립보드로 복사하거나 `kiro-memories.jsonl`로 저장합니다.
- 가져오기는 메모리 1,000개에서 멈춥니다.

::: danger 가져올 파일은 직접 읽어 보세요
Kiro는 형식·범위·비밀 값·중복을 검사하지만 **내용이 맞는지는 검사하지 않습니다.** 다른 사람이 준 파일은 특히 주의하세요.
:::

## 회사에서 쓸 때

- 동기화된 메모리는 AWS KMS로 암호화되어 `us-east-1` 또는 `eu-central-1`에 저장되며 만료되지 않습니다.
- 한 기기에서 여러 Kiro 프로필(예: 개인·회사)을 쓰면 **로컬 메모리를 함께 씁니다.** 다른 프로필의 세션에서 쓰이거나 그 프로필의 클라우드 저장소(다른 리전일 수 있음)로 올라갈 수 있습니다. 분리하려면 Memory를 끄거나 OS 계정을 나누세요.
