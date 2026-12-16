# 블록 너머의 용

블록을 캐고 장비를 만들어 마지막 용에게 도전하는 게임입니다. AI 코딩 도구로 만들고 고친 블록 생존 예시입니다.

- 바로 하기: https://vibe-game-gallery.yoon2566.workers.dev/game-14
- 조작: WASD 이동 / 마우스 시선 / 좌클릭 채굴 / E 제작
- 살펴볼 점: 채굴·제작·보스로 이어지는 성장

## 내 컴퓨터에서 실행하기

```powershell
git clone https://github.com/yoon2566/vibe-game-14-block-dragon.git
cd vibe-game-14-block-dragon
```

`index.html`을 크롬이나 엣지로 열면 바로 실행됩니다. 별도 서버는 필요 없습니다.

## 고치기

폴더에서 Codex나 Claude Code를 열고 한 번에 한 가지씩 요청합니다. 고칠 파일은 `source.template.html`(화면과 게임 코드)입니다.

```text
README.md를 읽고 이 게임의 구조와 조작 방법을 쉽게 설명해 줘.
그다음 내가 말하는 기능 하나만 고치고, build.ps1로 index.html을 다시 만들어 줘.
vendor 폴더는 건드리지 말고, 내가 직접 확인할 방법을 알려 줘.
```

실행 파일을 직접 다시 만들 때:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Three.js 라이선스는 `vendor/THREE_LICENSE.txt`에 있습니다.
