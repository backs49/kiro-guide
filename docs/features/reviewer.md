---
sources:
  - https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/
  - https://kiro.dev/changelog/cli/introducing-kiro-reviewer-preview-cli/
  - https://kiro.dev/docs/reference/slash-commands/
  - https://kiro.dev/changelog/cli/3-8-1/
  - https://github.com/kirodotdev/kiro-reviewer-action
---

# Kiro reviewer (Preview)

<span class="level">L2</span> **Kiro reviewer**는 풀 리퀘스트를 열기 전에 내 브랜치의 변경을 검토하고, 발견한 문제 중 고칠 것을 골라 Kiro에게 맡기는 기능입니다. 2026-12-01에 IDE 1.6.8과 CLI 3.8.1에서 공개 프리뷰로 나왔습니다.

::: warning 프리뷰 기능입니다
- **유료 플랜 전용**이며 Free 플랜에서는 쓸 수 없습니다. 리뷰에도 크레딧이 듭니다.
- 유료 플랜이라도 아직 기능이 보이지 않는 사용자가 있을 수 있습니다.
- 프리뷰 동안에는 Claude Sonnet 5.5만 사용하고, 중국 리전에서는 제공되지 않으며, 관리자가 조직 단위로 끌 수 없습니다.
:::

## IDE에서 쓰기

1. Settings에서 **Kiro reviewer**(`kiroAgent.codeReview.enabled`)를 켜고 창을 다시 로드합니다.
2. 채팅에서 "변경 사항을 리뷰해 줘"라고 요청합니다.
3. **Kiro reviewer** 화면에서 보고서를 열고, 항목마다 **Fix** / **Accept as is** / **Respond** 중 하나를 골라 제출합니다.

언제 리뷰할지는 Kiro reviewer 화면의 톱니바퀴에서 정합니다.

| 모드 | 동작 |
|------|------|
| **Only when asked** | 요청할 때만 리뷰 |
| **All pull requests** | Kiro가 브랜치를 push하거나 PR을 열기 전에도 리뷰 |
| **Fix until clean** | 막는(blocking) 문제가 없어질 때까지 수정과 재리뷰를 반복한 뒤 PR 생성 |

## CLI에서 쓰기

`/settings features`에서 켜고 CLI를 다시 시작한 뒤, Git 저장소에서 실행합니다.

```text
/review              # 기준 브랜치와 비교해 리뷰 (다시 실행하면 마지막 리뷰를 엶)
/review new main     # main 기준으로 새 리뷰 시작
```

- CLI 3.10.1부터 `/settings`의 Features에서 IDE와 같은 방식으로 리뷰 시점(요청할 때만, PR 전에도, 깨끗해질 때까지 수정)을 고를 수 있습니다.
- 보내기 전에 저장소, 비교 기준, 포함될 파일을 보여 줍니다. `S`로 보내고 `B`로 기준 브랜치를 바꿉니다.
- 추적되지 않는(untracked) 파일은 보내지 않고, 비밀 값은 가립니다.
- 결과 화면 단축키: `a` 고칠 항목 선택, `m` 메모와 함께 선택, `x` 무시, `A` 열린 항목 전체 선택, `B` 막는 항목 선택, `S` 선택한 항목을 Kiro에게 보내 수정, `R` 재리뷰 미리보기.
- **로컬 세션의 기본 에이전트**에서만 동작합니다. 클라우드 세션, Plan 모드, Custom agent에서는 쓸 수 없습니다.

## 팀 규칙 반영하기

저장소 루트에 다음 파일을 둡니다.

| 파일 | 내용 |
|------|------|
| `REVIEW.md` | 평소 문장으로 쓴 리뷰 지침 |
| `REVIEW_RULES.yaml` | 구체적인 검사 규칙 |

Kiro는 두 파일을 **브랜치가 갈라져 나온 시점**의 버전으로 읽습니다. 파일을 고친 PR이 머지된 뒤에 만든 브랜치부터 새 규칙이 적용됩니다.

## 한도 (프리뷰)

- 리뷰 한 번에 파일 50개, 변경 8,000줄, diff 200 KB, 컨텍스트 1 MB까지. 넘으면 브랜치를 나누세요.
- 사용자당 하루(UTC) 새 리뷰 10회. 재리뷰는 포함되지 않으며 리뷰당 20회까지 반복할 수 있습니다.
- lock 파일, 생성·압축된 코드, 스냅샷, 테스트 픽스처, 외부에서 가져온(vendored) 코드는 건너뜁니다.

## GitHub Actions

공식 액션 [kirodotdev/kiro-reviewer-action](https://github.com/kirodotdev/kiro-reviewer-action)이 있습니다. 포크에서 온 PR은 건너뛰고, draft PR도 기본으로 건너뜁니다. 설정 방법은 저장소의 README를 확인하세요.

파일을 저장할 때마다 가볍게 점검하고 싶다면 [코드 리뷰용 Hook](/recipes/review-hook)이 더 알맞습니다.
