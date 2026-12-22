# freelance-project-reporter

외주 작업을 하면서 쌓인 git 커밋을 읽어 고객이 이해할 수 있는 Notion 보고서로 정리합니다.

## 설치

```text
/plugin marketplace add Taek-D/castletaek-skills
/plugin install freelance-project-reporter@castletaek-skills
```

## 할 수 있는 일

| 이렇게 말하면 | 하는 일 |
|---|---|
| 새 프로젝트 시작해줘 | 작업 범위를 받고 보고서 페이지와 로컬 기록을 만듭니다. |
| 오늘 작업 정리해줘 | 지난 기록 뒤의 커밋을 읽어 Day 페이지를 씁니다. |
| Before/After 만들어줘 | 처음 코드와 지금 코드를 비교한 페이지를 만듭니다. |
| 고객한테 보낼 메시지 써줘 | 공개 링크와 함께 보낼 메시지 초안을 만듭니다. |

## 필요한 것

- git 저장소
- Claude Code에 연결된 Notion MCP. 없으면 Markdown 파일로 저장합니다.
- 웹 화면을 자동으로 캡처하려면 Playwright MCP (선택)

## 주의

- 프로젝트 폴더에 `.project-reporter/`를 만들고 `.gitignore`에 추가합니다. 고객의 원본 코드가 들어갈 수 있는 폴더입니다.
- Notion 페이지를 공개하거나 고객에게 메시지를 보내는 일은 직접 해야 합니다.
- 보고서에 코드가 들어가므로 공개하기 전에 비밀 값과 비공개 정보가 없는지 확인하세요.
