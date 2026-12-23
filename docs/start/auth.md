---
sources:
  - https://kiro.dev/docs/getting-started/authentication/
  - https://kiro.dev/docs/reference/cli-commands/
  - https://kiro.dev/docs/cli/authentication
  - https://kiro.dev/docs/cli/headless/
  - https://kiro.dev/changelog/cli/3-5/
  - https://kiro.dev/docs/enterprise/governance/sign-in/
  - https://kiro.dev/changelog/cli/3-11/
---

# 로그인(인증)

<span class="level">L0</span> Kiro IDE와 CLI는 같은 Kiro 계정을 씁니다. 개인 사용자와 조직 사용자의 로그인 방법이 다르므로 먼저 어느 쪽인지 확인하세요.

## 로그인 방법 고르기

| 방법 | 대상 | 비고 |
|------|------|------|
| **GitHub / Google (소셜 로그인)** | 개인 | 가장 간단. CLI에서는 PKCE 방식이라 원격 머신에서는 포트 포워딩이 필요 |
| **AWS Builder ID** | 개인 | AWS 개인 계정. 디바이스 코드 방식이라 원격 머신에서도 편리 |
| **AWS IAM Identity Center** | 조직(회사) | 회사가 Kiro를 조직 단위로 도입한 경우. 디바이스 코드 방식 |
| **외부 ID 공급자 (Okta, Microsoft Entra ID)** | 조직(회사) | 회사 이메일 또는 Kiro 시작 URL로 로그인 |
| **API 키 (`KIRO_API_KEY`)** | CI·스크립트 | Headless 모드 전용. → [Headless 모드](/cli/headless) |

::: tip 회사에서 쓴다면
회사가 IAM Identity Center로 Kiro를 도입했다면 개인 계정이 아니라 **조직이 안내한 시작 URL과 리전**으로 로그인해야 회사 플랜과 정책(허용 모델, MCP 제한 등)이 적용됩니다. 시작 URL은 관리자에게 받으세요. 이 가이드에서는 `<YOUR_ORG_START_URL>`, `<REGION>`으로 표기합니다.
:::

## IDE에서 로그인

첫 실행 화면에서 로그인 방법을 고르고 브라우저 안내에 따라 승인합니다. 로그인 후 IDE로 자동으로 돌아옵니다.

## CLI에서 로그인

```bash
# 대화형으로 로그인 방법 선택
kiro-cli login

# 소셜 로그인 예: Google
kiro-cli login --social google
```

IAM Identity Center는 **Use with Your Organization**을 고른 뒤 시작 URL과 리전을 차례로 입력합니다. 외부 ID 공급자는 회사 이메일이나 Kiro 시작 URL을 입력합니다.

### 회사 전용 로그인 포털

CLI 3.5.0부터 설정 `auth.portalUrl`을 지정하면 `kiro-cli login`이 그 포털을 엽니다. 관리자는 `AuthPortalUrl` 정책이나 `managed-settings.json`의 `auth_portal_url`로 일괄 지정할 수 있습니다. 값을 쓸 수 없으면 기본 포털로 돌아갑니다.

### 원격 서버(SSH)에서 로그인할 때

- **Builder ID / IAM Identity Center**는 디바이스 코드 방식입니다. 터미널에 표시된 URL과 코드를 내 PC 브라우저에서 입력하면 됩니다.
- **브라우저가 없는 서버·컨테이너**에서는 `--use-device-flow`를 씁니다. CLI 3.11.0부터 **Okta·Entra ID 같은 조직 ID 공급자**도 지원합니다. 단, ID 공급자 관리자가 Kiro 앱의 디바이스 로그인을 먼저 허용해야 합니다.

  ```bash
  kiro-cli login --use-device-flow
  # 질문 없이 바로 진행: 회사 이메일 또는 Kiro 시작 URL 지정
  kiro-cli login --use-device-flow --identity-provider <회사 이메일 또는 시작 URL>
  ```

- **소셜 로그인(GitHub/Google)** 은 기본적으로 PKCE 방식이라 로컬 콜백 포트가 필요합니다. SSH 포트 포워딩을 설정하거나, `--use-device-flow`로 로그인하세요.
- CLI 3.2.1에서 그래픽 세션이 없는 Linux 호스트의 로그인 문제가 고쳐졌습니다. 로그인이 안 되면 먼저 CLI를 최신으로 올리세요.
- IDE의 Remote SSH 창은 로컬 창과 **로그인이 따로**입니다. → [원격 개발](/ide/remote-development)

## 로그인 상태 확인과 로그아웃

```bash
# 현재 어떤 방식으로 인증되어 있는지 확인
kiro-cli whoami

# 로그아웃
kiro-cli logout
```

::: info 인증 우선순위
브라우저 로그인 세션(`kiro-cli login`)과 `KIRO_API_KEY` 환경 변수가 둘 다 있으면 **브라우저 로그인 세션이 우선**합니다. CI에서 의도한 키가 쓰이는지 `kiro-cli whoami`로 확인하세요.
:::
