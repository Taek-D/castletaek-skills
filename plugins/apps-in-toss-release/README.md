# apps-in-toss-release

앱인토스 미니앱 개발이 끝난 뒤, 프로젝트 코드를 읽고 콘솔 출시 등록에 넣을 내용을 `release-attachment.md` 한 파일로 정리합니다.

토스와 관계없는 비공식 도구입니다.

## 설치

```text
/plugin marketplace add Taek-D/castletaek-skills
/plugin install apps-in-toss-release@castletaek-skills
```

## 만들어 주는 것

- 출시 노트, 부제, 상세 설명
- 주요 기능 이름(한국어, 영어)과 이동 주소
- 인앱 상품 정보
- 앱 이름, appName, 카테고리 같은 기본 정보
- 로고, 스크린샷, 게임 썸네일용 이미지 프롬프트
- 토스 로그인 동의 항목과 연결 끊기 콜백 설정안
- 서비스 이용약관, 개인정보 관련 문서 초안

SDK 3.x(`apps-in-toss.config.ts`)와 2.x(`granite.config.ts`) 프로젝트를 모두 읽습니다.

## 사용

미니앱 프로젝트 폴더에서 Claude Code를 열고 요청합니다.

```text
앱인토스 출시 등록 정보 정리해줘
주요 기능 이름이랑 이동 주소만 뽑아줘
토스 로그인 동의 항목 추천해줘
```

## 토스 공식 도구와의 차이

검수 전 점검, 반려 대응, 미니앱 개발은 토스가 만든 [apps-in-toss-harness](https://github.com/toss/apps-in-toss-harness)를 쓰세요. 이 플러그인은 콘솔 등록 칸에 넣을 문구와 설정 초안만 맡습니다.

## 주의

- 콘솔 등록이나 검토 요청은 하지 않습니다. 초안만 만듭니다.
- 코드에서 확인하지 못한 값은 지어내지 않고 `[확인 필요]`로 남깁니다.
- 콘솔 규칙은 2026-12-23에 공식 문서로 확인했습니다. 등록 전에 지금 규칙을 다시 확인하세요.
- 약관과 개인정보 문서는 법률 자문을 대신하지 않습니다.
