# Web Game

브라우저에서 바로 플레이할 수 있는 웹 게임 모음입니다.

**▶ 플레이하기: https://jiyeon8381.github.io/web_game/**

## 게임 목록

| 게임 | 설명 | 플레이 |
| --- | --- | --- |
| Flappy Bird(ai) | AI 카메라로 몸을 움직여 새를 날리고 파이프 사이를 통과하는 게임 | [바로가기](https://jiyeon8381.github.io/web_game/FlappyBird-ai/index.html) |
| 랜덤 미로 | 매번 새로 만들어지는 5×5~10×10 미로에서 출구를 찾아 탈출하는 게임 (티처블 머신 손동작 조작 지원) | [바로가기](https://jiyeon8381.github.io/web_game/Maze/index.html) |

> AI 카메라를 쓰는 게임은 브라우저에서 카메라 권한을 허용해야 합니다.

## 폴더 구조

```
web_game/
├── index.html          # 게임 목록 화면
├── FlappyBird-ai/      # 게임별 폴더
│   └── index.html
└── Maze/
    └── index.html
```

## 새 게임 추가하기

1. `web_game` 안에 게임 폴더를 만들고 그 안에 `index.html`을 넣습니다.
2. 루트 `index.html`의 `GAMES` 배열에 항목을 추가합니다.

   ```js
   { title: "게임 이름", folder: "폴더명", description: "설명", icon: "🎯", color: "linear-gradient(...)" }
   ```

3. 이 README의 게임 목록 표에도 한 줄 추가합니다.
4. `main` 브랜치에 push하면 1~2분 뒤 GitHub Pages에 반영됩니다.
