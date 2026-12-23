---
sources:
  - https://kiro.dev/pricing/
  - https://kiro.dev/docs/billing/
  - https://kiro.dev/docs/cli/billing/
  - https://kiro.dev/docs/models/
  - https://kiro.dev/changelog/general/
  - https://kiro.dev/faq/
  - https://kiro.dev/changelog/models/
  - https://kiro.dev/changelog/general/enterprise-management-credit-pooling-controls/
  - https://kiro.dev/changelog/general/share-kiro-with-referral-codes/
---

# 요금과 크레딧

<span class="level">L1</span> Kiro는 **월 구독 플랜 + 크레딧** 구조입니다. IDE, CLI, Web이 같은 크레딧을 함께 씁니다.

::: danger 가격 수치는 반드시 공식 페이지에서 재확인
아래 수치는 **2026-12-23에 확인한 [공식 요금 페이지](https://kiro.dev/pricing/) 기준**입니다. Kiro 요금제는 2025~2026년에 여러 번 바뀌었습니다(예: 2026년 6월 Pro Max 추가). 예산을 잡거나 사내 보고서에 쓰기 전에 공식 페이지를 다시 확인하세요.
:::

## 플랜 구조 (2026-12-23 확인)

| 플랜 | 월 요금 (USD) | 월 포함 크레딧 | 추가 크레딧 |
|------|--------------|----------------|-------------|
| Free | $0 | 50 | 구매 불가 |
| Pro | $20 | 1,000 | 크레딧당 $0.04 |
| Pro+ | $40 | 2,000 | 크레딧당 $0.04 |
| Pro Max | $100 | 5,000 | 크레딧당 $0.04 |
| Power | $200 | 10,000 | 크레딧당 $0.04 |

- 포함 크레딧은 **매월 초기화**되며 다음 달로 이월되지 않습니다. 추가로 산 크레딧은 구매 후 12개월 동안 쓸 수 있습니다(최소 $5, 125 크레딧).
- **첫 Pro 업그레이드 혜택**: Free에서 처음 올리면 그달 남은 기간이 무료이고, 12개월 안에 쓸 수 있는 체험 크레딧 500이 제공됩니다. 신용카드가 필요합니다. Pro+ 이상으로 시작하면 Pro 요금만큼 빼고 차액만 냅니다.
- Free 플랜은 일부 모델만 사용할 수 있고 사용량 제한이 있습니다. 사용 가능한 모델은 [Models 문서](https://kiro.dev/docs/models/)에서 확인하세요.
- Kiro Web은 Pro 이상 유료 플랜에서 사용할 수 있습니다.
- 팀·Enterprise의 크레딧 공유(pooling)는 **좌석당 월 $20, 좌석당 500 크레딧**이며 2좌석부터입니다. 크레딧은 모든 좌석이 함께 쓰고, 관리자가 사용자·그룹·프로필별 한도를 정할 수 있습니다(2026-11-25+). 사용자 한도, 그룹 한도 중 가장 높은 값, 프로필 한도 순으로 적용됩니다.
- Enterprise(조직) 플랜과 AWS GovCloud(US) 리전에는 Free 플랜이 없습니다. GovCloud 요금은 상용 리전보다 약 20% 높다고 안내되어 있습니다.

::: warning TODO(확인 필요)
- **학생 혜택**: 외부 리뷰에 학생 무료 크레딧 프로그램 언급이 있으나 공식 페이지에서 확인하지 못했습니다.
- **요금 일할 계산**: 외부 리뷰는 2026-11-01부터 요금·크레딧이 일할 계산된다고 설명하지만 공식 페이지에서 확인하지 못했습니다.
:::

- Kiro Mobile(Android 포함, 2026-11-12)은 Pro, Pro+, Pro Max, Power 플랜에서 쓸 수 있습니다. Kiro for VS Code 확장(2026-11-19)은 모든 플랜에 포함됩니다.
- 클라우드 세션의 VPC 연결(Preview)은 Enterprise 플랜 전용입니다.
- [Kiro reviewer](/features/reviewer)(Preview)는 유료 플랜 전용이며 일반 크레딧을 씁니다.
- **지인 추천 코드**(2026-11-24): 관리자가 허용한 Enterprise 사용자는 Kiro Web에서 추천 코드를 만들 수 있습니다. 코드를 받은 사람은 개인 유료 플랜을 12회 결제 동안 20% 할인받습니다.

## 크레딧은 어떻게 소모되나

- 크레딧은 **에이전트에 요청을 보내 작업할 때** 소모됩니다. 같은 요청이라도 작업의 크기와 선택한 모델에 따라 소모량이 달라집니다.
- 모델 선택을 **Auto**로 두면 Kiro가 작업마다 적절한 모델로 라우팅합니다. 공식 문서도 대부분의 작업은 Auto로 시작하기를 권장합니다.
- 남은 크레딧은 CLI에서 `/usage`로, IDE에서는 계정·사용량 화면에서 확인합니다. CLI 3.1.0부터는 **현재 세션에서 쓴 크레딧**이 `/usage`와 상태 표시줄, Workflow 단계 행에 표시됩니다.
- [Workflows](/features/workflows)도 같은 크레딧을 쓰며, 단계가 많을수록 더 씁니다.

### 모델별 크레딧 배율 (2026-12-23 확인) {#model-multiplier}

Auto를 1.0x로 놓고 본 상대적인 소모량입니다. 자주 쓰는 모델만 추렸으며, 전체 목록은 [Models 문서](https://kiro.dev/docs/models/)에 있습니다.

| 모델 | 배율 | 사용 가능 플랜 |
|------|------|----------------|
| Auto | 1.0x | 모든 플랜 |
| Claude Haiku 5.5 | 0.06x (100K 토큰 초과 시 0.3x) | Pro 이상 |
| Claude Haiku 4.5 | 0.4x | 모든 플랜 |
| Claude Sonnet 4.5 | 1.3x | 모든 플랜 |
| Claude Sonnet 5.5 | 1.3x | Pro 이상 |
| Claude Opus 5.5 | 2.0x | Pro 이상 |
| Amazon Ergo (실험) | 1.2x | Pro 이상 |
| Grok 4.7 | 2.7x (200K 토큰 초과 시 5.4x) | Pro 이상 |
| GPT 6 Luna | 0.2x (272K 토큰 초과 시 0.4x) | Enterprise |
| Claude Fable 5.2 | 6x | Enterprise |
| GPT 6.2 Astra | 7.2x (272K 토큰 초과 시 14.4x) | Enterprise |

::: tip 긴 대화는 배율도 오를 수 있습니다
일부 모델은 요청이 일정 토큰을 넘으면 배율이 2~5배로 뜁니다. 이런 모델을 쓸 때는 자동 압축 기준을 낮추거나 `/compact`로 대화를 정리하세요.
:::

::: warning TODO(확인 필요)
요청 1회당 최소 소모 단위 등 정확한 계산 방식은 [Billing 문서](https://kiro.dev/docs/billing/)에서 확인 후 추가할 예정입니다.
:::

## 비용을 아끼는 습관

1. **작게 나눠 요청하기**: "이 모듈 전체 리팩터링"보다 "이 서비스 클래스의 중복 쿼리만 정리" 같은 요청이 재작업이 적습니다.
2. **스펙으로 범위를 고정하기**: 범위가 큰 작업은 스펙의 작업 목록 단위로 실행하면 방향이 틀어져 다시 하는 비용이 줄어듭니다.
3. **필요한 컨텍스트만 붙이기**: `#codebase`보다 `#file`, `#folder`로 범위를 좁히면 응답 품질도 좋아집니다.
4. **긴 대화는 정리하기**: CLI에서는 `/compact`로 대화를 요약하거나 `/clear`로 새로 시작합니다.
5. **사용량 확인 습관**: 주 1회 `/usage` 또는 계정 화면으로 소모 추세를 봅니다.

## 팀 도입 시 체크리스트

- [ ] 개인 결제인지, 회사(IAM Identity Center 기반 조직) 결제인지 결정
- [ ] 1인당 예상 사용량을 2~4주 파일럿으로 측정한 뒤 플랜 선택
- [ ] 관리자가 허용 모델(model access management)과 MCP 사용 정책을 설정했는지 확인
- [ ] 초과 사용(추가 크레딧) 허용 여부와 상한 정책 합의
