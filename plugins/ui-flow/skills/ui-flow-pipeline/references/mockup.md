# 2단계. Stitch 목업

## 프롬프트 쓰기

화면마다 하나씩 쓴다. `enhance-prompt` 스킬이 있으면 다듬는 데 쓴다.

~~~text
[화면 이름] UI screen for [제품과 사용자].
Main action: [가장 중요한 행동]
Sections: [위에서 아래 순서]
Style: [MASTER.md의 스타일]
Colors: [역할과 색 코드]
Typography: [제목과 본문 글꼴]
Language: [화면 문구의 언어]
~~~

모든 프롬프트를 `stitch-output/prompts.md`에 저장한다. 비밀 값이나 실제 고객 정보는 넣지 않는다.

## Stitch MCP가 있을 때

1. 연결된 MCP의 도구 목록과 입력 형식을 확인한다. 도구 이름을 추측하지 않는다.
2. 프로젝트를 만들거나 사용자가 정한 프로젝트를 쓴다.
3. 화면을 하나씩 요청한다. 앞 화면이 끝난 뒤 다음 화면을 보낸다.
4. 생성은 시간이 걸린다. 목록이 비어 있어도 바로 실패로 보지 않고 15초 간격으로 최대 10번 확인한다. 같은 화면을 다시 요청하기 전에 이미 만들어졌는지 본다.
5. MCP가 주는 방법으로 HTML을 받아 `stitch-output/[화면].html`에 저장한다.
6. 파일을 열어 내용이 비어 있거나 로그인 페이지가 아닌지 확인한다.

받지 못한 화면이 있으면 어떤 화면인지 알리고, 직접 받아서 넣을지 목업 없이 할지 묻는다.

## Stitch MCP가 없을 때

`stitch-output/`에 쓸 수 있는 HTML이 있으면 3단계로 간다. 없으면 아래 안내를 하고 멈춘다.

~~~text
Stitch가 연결돼 있지 않아 프롬프트를 stitch-output/prompts.md에 저장했습니다.

1. 프롬프트를 https://stitch.withgoogle.com 에 넣어 화면을 만듭니다.
2. 받은 HTML을 stitch-output/에 넣습니다.
3. /ui-flow:resume 을 실행합니다.

목업 없이 바로 만들려면 /ui-flow:skip-stitch 를 실행하세요.
~~~
