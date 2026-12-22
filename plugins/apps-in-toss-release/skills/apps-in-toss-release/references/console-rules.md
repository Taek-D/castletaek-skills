# 콘솔 규칙 요약

2026-12-23에 앱인토스 개발자센터에서 확인한 내용을 짧게 정리했다. 규칙이 바뀌면 공식 문서가 우선이다.

## 공식 문서

- 미니앱 등록: https://developers-apps-in-toss.toss.im/guide/operation/console-workspace.md
- 주요 기능: https://developers-apps-in-toss.toss.im/guide/operation/function.md
- 인앱 결제: https://developers-apps-in-toss.toss.im/guide/monetization/in-app-payment.md
- 토스 로그인: https://developers-apps-in-toss.toss.im/guide/authentication/intro.md
- SDK 3.x: https://developers-apps-in-toss.toss.im/documentation/integration/sdk-3.x.md
- 비게임 출시 점검: https://developers-apps-in-toss.toss.im/checklist/app-nongame.md
- 게임 출시 점검: https://developers-apps-in-toss.toss.im/checklist/app-game.md

## 이미지 규격

| 대상 | 크기 | 조건 |
|---|---|---|
| 앱 로고 | 600 x 600px PNG | 각진 정사각형, 투명 배경 불가, 사람 얼굴 불가, 토스 제공 이미지 사용 불가 |
| 게임 썸네일 | 1932 x 828px PNG | 핵심 플레이 화면이나 기능이 보이게 |
| 세로 스크린샷 | 636 x 1048px PNG | 넣는다면 3장 이상 |
| 가로 스크린샷 | 1504 x 741px PNG | 넣는다면 1장 이상 |
| 인앱 상품 | 1024 x 1024px | 저작권 문제가 없는 이미지 |

스크린샷은 선택 항목이다.

## 글자와 개수

| 항목 | 제한 |
|---|---|
| 앱 이름 | 공백 포함 10자 이내, 한글·영문·숫자만 |
| 영문 앱 이름 | 15자 이내 |
| 주요 기능 | 최대 3개 |
| 주요 기능 한국어 이름 | 10자 이내 |
| 주요 기능 영어 이름 | 15자 이내, 첫 글자만 대문자 |
| 인앱 상품 수 | 비게임 30개, 게임 80개 이내 |

## SDK 2.x와 3.x 설정 차이

| 항목 | 2.x | 3.x |
|---|---|---|
| 설정 파일 | `granite.config.ts` | `apps-in-toss.config.ts` |
| 브랜드 설정 | `brand` | 없음 |
| 웹뷰 설정 | `webViewProps` | `webView` |
| 빌드 폴더 | `outdir` | `webBundleDir` |

이 스킬은 설정 파일을 읽기만 한다. 버전 올리기는 공식 문서의 마이그레이션 절차를 따른다.

## 출시 전 확인

- 번들은 콘솔에 올린 뒤 토스 앱에서 1번 이상 테스트해야 검토를 요청할 수 있다.
- 번들은 압축을 푼 상태로 100MB 이하여야 한다.
- 게임은 등급 분류 자료가 필요하다. 이 스킬은 그 자료를 만들지 않는다.
