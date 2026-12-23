---
sources:
  - https://kiro.dev/docs/skills/
  - https://kiro.dev/docs/cli/skills
  - https://kiro.dev/docs/cli/v3/new-features/
  - https://kiro.dev/changelog/ide/1-4-178/
  - https://kiro.dev/changelog/ide/1-4-236/
  - https://kiro.dev/changelog/cli/3-7/
  - https://kiro.dev/changelog/ide/1-7-2/
---

# Skills

<span class="level">L3</span> Skill은 **재사용 가능한 작업 절차**를 폴더 단위로 묶어 두고, 요청이 맞을 때 에이전트가 불러 쓰게 하는 기능입니다. 항상 포함되는 Steering과 달리 **필요할 때만** 로드됩니다.

## 파일 위치

```text
.kiro/skills/
└── <스킬 이름>/
    └── SKILL.md
```

| 범위 | 경로 | 비고 |
|------|------|------|
| 워크스페이스 | `.kiro/skills/` | IDE, CLI, Web, 모바일 |
| 전역 | `~/.kiro/skills/` | IDE와 CLI만. 이름이 같으면 워크스페이스가 우선 |
| 다른 도구와 공유 | `.agents/skills/`, `~/.agents/skills/` | CLI 3.7.1+. 같은 범위에서 이름이 같으면 `.kiro/skills/`가 우선 |

`SKILL.md` front matter의 필수 필드는 두 개입니다.

| 필드 | 규칙 |
|------|------|
| `name` | **폴더 이름과 같아야 함.** 영문 소문자·숫자·하이픈, 64자 이하 |
| `description` | 언제 쓰는 스킬인지 설명. Kiro가 활성화 여부를 판단하는 기준. 1,024자 이하 |

- **Custom agent는 기본으로 Skill을 불러오지 않습니다.** 에이전트 설정의 `resources`에 `skill://` URI를 추가하세요.
- IDE 1.4.178부터 대화가 압축된 뒤에도 요청했던 Skill과 Steering 파일을 다시 불러옵니다.
- IDE 1.4.236부터 GitHub뿐 아니라 공개 GitLab URL로도 Skill을 가져올 수 있습니다(사내 GitLab은 `kiroAgent.powers.trustedGitLabHosts`에 호스트 추가). → [Powers](./powers.md)

## MCP 서버가 제공하는 Skill

CLI 3.7.0 / IDE 1.7.2부터 MCP 서버가 제공하는 Skill도 목록에 나타납니다. CLI에서는 `mcp/<서버>::<스킬>`(예: `mcp/docs::pdf-forms`) 이름으로 부릅니다. 불러오기 전에 확인을 요청하며, 같은 이름의 로컬 Skill이 있으면 로컬이 우선합니다.

## 예: Flyway 마이그레이션 작성 스킬

`.kiro/skills/flyway-migration/SKILL.md`

```markdown
---
name: flyway-migration
description: DB 스키마 변경(테이블·컬럼·인덱스 추가)을 요청받았을 때 Flyway 마이그레이션 파일을 규칙에 맞게 작성한다.
---

# Flyway 마이그레이션 작성 절차

1. `src/main/resources/db/migration/` 의 마지막 버전 번호를 확인한다.
2. 파일 이름은 `V<다음 번호>__<설명>.sql` 형식으로 만든다.
3. 기존 마이그레이션 파일은 절대 수정하지 않는다.
4. 롤백이 필요한 변경이면 롤백 SQL을 PR 설명에 함께 적는다.
5. JPA 엔티티 변경이 필요하면 함께 수정하고 테스트를 실행한다.
```

::: warning TODO(확인 필요)
CLI V2 하네스에서의 Skills 지원 범위는 확인하지 못했습니다.
:::

## Steering · Skill · Custom agent 중 무엇을 쓸까

| 상황 | 추천 |
|------|------|
| 모든 작업에 항상 지켜야 하는 규칙 | Steering (`always`) |
| 특정 파일 종류에만 필요한 규칙 | Steering (`fileMatch`) |
| 가끔 필요한 **절차** (마이그레이션 작성, 릴리스 노트 작성) | **Skill** |
| 도구 권한까지 다른 **역할** (리뷰어, 문서 작성자) | Custom agent |
| 외부 도구 + 지시문 + Hook을 한 번에 배포 | [Powers](./powers.md) |
