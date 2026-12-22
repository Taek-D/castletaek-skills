# ui-flow

화면 만들기를 한 번에 끝내지 않고 디자인 기준, 목업, 구현, 다듬기, 점검 순서로 진행하는 Claude Code 플러그인입니다.

## 설치

```text
/plugin marketplace add Taek-D/castletaek-skills
/plugin install ui-flow@castletaek-skills
```

## 명령

| 명령 | 하는 일 |
|---|---|
| `/ui-flow:create <설명>` | 새 화면을 처음부터 만듭니다. |
| `/ui-flow:improve [요청]` | 기존 화면을 점검하고, 고른 항목만 고칩니다. |
| `/ui-flow:resume` | Stitch 목업을 직접 넣은 뒤 구현부터 이어 갑니다. |
| `/ui-flow:skip-stitch` | 목업 없이 `MASTER.md`만으로 구현합니다. |

```text
/ui-flow:create 구독 관리 SaaS 대시보드, 미니멀, 메인/목록/설정 화면
/ui-flow:create 프로젝트와 PRD를 보고 진행해줘
/ui-flow:improve 접근성 위주로 봐줘
```

## 진행 순서

1. 프로젝트와 PRD 읽기
2. `MASTER.md`에 디자인 기준 정리
3. Stitch 목업 만들기 (새 화면이고 Stitch를 쓸 때)
4. 화면 구현 또는 기존 화면 점검
5. 상호작용과 움직임 다듬기
6. 완성도 점검
7. 접근성 점검
8. Figma로 옮기는 방법 정리 (요청할 때)

## 함께 쓰면 좋은 외부 도구

없어도 됩니다. 설치돼 있으면 해당 단계에서 사용하고, 없으면 이 플러그인의 기본 점검표로 진행합니다. 아래 도구는 이 저장소에 포함되지 않으며, 설치 방법과 라이선스는 각 저장소를 따릅니다.

| 단계 | 도구 |
|---|---|
| 디자인 기준 | [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| 목업 | Stitch MCP, [stitch-skills](https://github.com/google-labs-code/stitch-skills)의 enhance-prompt |
| 부품 | [shadcn/ui](https://ui.shadcn.com/) MCP |
| 상호작용 | [taste-skill](https://github.com/Leonxlnx/taste-skill)의 design-taste-frontend |
| 완성도 | [impeccable](https://github.com/pbakaus/impeccable) |
| 접근성 | [agent-skills](https://github.com/vercel-labs/agent-skills)의 web-design-guidelines |

## 파일이 바뀌는 범위

- `create`는 새 파일을 만듭니다. 이미 있는 화면 파일을 바꿔야 하면 먼저 물어봅니다.
- `improve`는 점검 결과를 보여 주고 멈춥니다. 고른 항목만 고칩니다.
- `improve`는 점검만 할 때 `MASTER.md`를 새로 만들지 않습니다.
- `MASTER.md`가 이미 있으면 덮어쓰지 않고 이어서 씁니다.
