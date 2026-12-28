# castletaek-skills

1인 개발자와 프리랜서로 일하면서 직접 쓰려고 만든 Claude Code 스킬 모음입니다. 필요한 것만 골라 설치할 수 있습니다.

## 스킬 목록

**기획과 화면 만들기**

| 플러그인 | 하는 일 |
|---|---|
| [ux-scenario-board](plugins/ux-scenario-board/README.md) | 기능을 정하기 전에 사용자 시나리오와 컷별 콘티를 쓰고, 근거와 가정을 나눠 보여 줍니다. |
| [ui-flow](plugins/ui-flow/README.md) | 디자인 기준, 목업, 구현, 점검을 명령 하나로 이어서 진행합니다. |
| [ui-design-brief](plugins/ui-design-brief/README.md) | 새 화면을 만들기 전에 자료를 읽고 배치, 스타일, 부품을 정해 한 단계씩 만들게 합니다. |
| [ui-design-polish](plugins/ui-design-polish/README.md) | 이미 만든 화면의 버튼 위계, 간격, 색, 입력창, 상태, 문구를 다듬고 넘기기 전에 점검합니다. |

**개발과 자동화**

| 플러그인 | 하는 일 |
|---|---|
| [ai-dev-workflow](plugins/ai-dev-workflow/README.md) | 코딩 에이전트가 명세, 계획, 구현, 검증, 정리 순서로 일하게 합니다. |
| [ai-dev-delegate](plugins/ai-dev-delegate/README.md) | Claude Code에 큰 일을 맡길 요청문을 쓰고, 어디서 돌리고 어떻게 확인할지 정합니다. |
| [ai-work-setup](plugins/ai-work-setup/README.md) | 반복해서 시키는 일을 찾아 자동화하고 지침, 스킬, 프롬프트를 점검합니다. |
| [apps-in-toss-release](plugins/apps-in-toss-release/README.md) | 앱인토스 미니앱 코드를 읽고 콘솔 출시 등록에 넣을 문구와 설정 초안을 만듭니다. (비공식) |

**프리랜서와 1인 사업**

| 플러그인 | 하는 일 |
|---|---|
| [freelance-project-reporter](plugins/freelance-project-reporter/README.md) | git 커밋을 읽어 외주 고객에게 보여 줄 Notion 작업 보고서를 만듭니다. |
| [business-check](plugins/business-check/README.md) | 서비스 아이디어를 만들기 전에 검증하고 가격, 수익 구조, 출시 준비를 점검합니다. |
| [local-outreach](plugins/local-outreach/README.md) | 도움이 필요한 지역 가게를 찾아 한 곳씩 맞춘 제안 메시지 초안을 만듭니다. |

## 설치

Claude Code에서 마켓플레이스를 추가하고 원하는 플러그인을 설치합니다.

```text
/plugin marketplace add Taek-D/castletaek-skills
/plugin install ui-design-polish@castletaek-skills
```

전부 설치하려면 터미널에 아래를 붙여넣습니다.

```text
claude plugin marketplace add Taek-D/castletaek-skills
claude plugin install apps-in-toss-release@castletaek-skills
claude plugin install freelance-project-reporter@castletaek-skills
claude plugin install ux-scenario-board@castletaek-skills
claude plugin install ui-flow@castletaek-skills
claude plugin install ui-design-brief@castletaek-skills
claude plugin install ui-design-polish@castletaek-skills
claude plugin install ai-dev-workflow@castletaek-skills
claude plugin install ai-dev-delegate@castletaek-skills
claude plugin install ai-work-setup@castletaek-skills
claude plugin install business-check@castletaek-skills
claude plugin install local-outreach@castletaek-skills
```

설치한 뒤 새 세션을 열거나 `/reload-plugins`를 실행하면 됩니다.

## 업데이트

자동 업데이트는 기본으로 꺼져 있습니다. 켜려면 Claude Code에서 `/plugin`을 입력하고 **Marketplaces** 탭에서 `castletaek-skills`를 고른 뒤 자동 업데이트를 켭니다. 한 번만 켜 두면 새 버전이 나왔을 때 알아서 받습니다.

바로 받으려면 같은 메뉴에서 **Update marketplace**를 고르거나 터미널에서 플러그인마다 실행합니다.

```text
claude plugin marketplace update castletaek-skills
claude plugin update ui-design-polish@castletaek-skills
```

받은 내용은 새 세션부터 적용됩니다. 열려 있는 세션에는 `/reload-plugins`를 실행하세요.

## 사용 예

평소 말하듯 요청하면 맞는 스킬이 실행됩니다.

```text
이 고객 메모로 사용자 시나리오 써줘
이 화면 어딘가 어색한데 다듬어줘
배포 전에 보안 점검해줘
이거 Claude Code에 통째로 맡기게 요청문 써줘
오늘 작업 정리해서 고객 보고 페이지 만들어줘
이 아이디어 될까
```

`ui-flow`는 명령으로도 부를 수 있습니다.

```text
/ui-flow:create 구독 관리 SaaS 대시보드, 미니멀, 메인/목록/설정 화면
/ui-flow:improve 접근성 위주로 봐줘
```

## 알아 둘 점

- 결과물은 초안입니다. 등록하거나 보내기 전에 직접 확인하세요.
- `apps-in-toss-release`는 토스가 만들거나 보증한 도구가 아닙니다. 콘솔 규칙은 [앱인토스 개발자센터](https://developers-apps-in-toss.toss.im/)에서 함께 확인하세요.
- 외부 스킬, 사이트, 도구는 링크로만 소개합니다. 이용 조건과 라이선스는 각각 확인하세요.
- UI, 개발, 자동화, 사업 관련 스킬은 공개된 여러 글을 참고해 제 방식으로 다시 정리한 것입니다. 잘못된 내용이나 출처 문제가 있으면 [이슈](https://github.com/Taek-D/castletaek-skills/issues)로 알려 주세요.

## 라이선스

[MIT](LICENSE)
