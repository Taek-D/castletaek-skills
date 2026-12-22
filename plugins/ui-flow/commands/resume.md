---
description: stitch-output 폴더에 목업을 넣은 뒤 구현 단계부터 이어 갑니다.
---

`ui-flow-pipeline` 스킬의 CREATE 모드를 3단계부터 이어서 실행한다.

1. `MASTER.md`를 읽는다. 없으면 `/ui-flow:create`를 먼저 실행하라고 알리고 멈춘다.
2. `stitch-output/`의 HTML을 확인한다. 하나도 없으면 파일을 넣거나 `/ui-flow:skip-stitch`를 쓰라고 알리고 멈춘다.
3. `MASTER.md`의 화면 목록과 비교해 빠진 화면을 알린다.
4. 스택을 다시 확인하고 3~6단계를 진행한다.
