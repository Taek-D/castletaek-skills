# castletaek-skills

1인 개발자와 프리랜서로 일하면서 직접 쓰려고 만든 Claude Code 스킬 모음입니다. 필요한 것만 골라 설치할 수 있습니다.

| 플러그인 | 하는 일 | 필요한 것 |
|---|---|---|
| `apps-in-toss-release` | 앱인토스 미니앱 코드를 읽고 콘솔 출시 등록에 넣을 문구와 설정 초안을 만듭니다. | 없음 |
| `freelance-project-reporter` | git 커밋을 읽어 외주 고객에게 보여 줄 Notion 작업 보고서를 만듭니다. | git, Notion MCP |
| `ui-flow` | 디자인 기준, 목업, 구현, 점검을 한 흐름으로 묶어 화면을 만들거나 개선합니다. | 없음 (외부 스킬이 있으면 함께 사용) |

## 설치

Claude Code에서 마켓플레이스를 먼저 추가합니다.

```text
/plugin marketplace add Taek-D/castletaek-skills
```

그다음 필요한 플러그인만 설치합니다.

```text
/plugin install apps-in-toss-release@castletaek-skills
/plugin install freelance-project-reporter@castletaek-skills
/plugin install ui-flow@castletaek-skills
```

설치한 뒤 새 세션을 열거나 `/reload-plugins`를 실행하면 됩니다.

## 사용 예

평소 말하듯 요청하면 맞는 스킬이 실행됩니다.

```text
앱인토스 출시 등록 정보 정리해줘
오늘 작업 정리해서 고객 보고 페이지 만들어줘
```

`ui-flow`는 명령으로도 부를 수 있습니다.

```text
/ui-flow:create 구독 관리 SaaS 대시보드, 미니멀, 메인/목록/설정 화면
/ui-flow:improve 접근성 위주로 봐줘
```

자세한 내용은 플러그인 폴더의 README에 있습니다.

- [apps-in-toss-release](plugins/apps-in-toss-release/README.md)
- [freelance-project-reporter](plugins/freelance-project-reporter/README.md)
- [ui-flow](plugins/ui-flow/README.md)

## 알아 둘 점

- 결과물은 초안입니다. 콘솔에 등록하거나 고객에게 보내기 전에 직접 확인하세요.
- `apps-in-toss-release`는 토스가 만들거나 보증한 도구가 아닙니다. 콘솔 규칙은 바뀔 수 있으니 [앱인토스 개발자센터](https://developers-apps-in-toss.toss.im/)를 함께 확인하세요.
- `ui-flow`가 함께 쓰는 외부 스킬은 이 저장소에 들어 있지 않습니다. 각 원저자의 저장소에서 설치하고 그 라이선스를 따르세요.

## 라이선스

[MIT](LICENSE)
