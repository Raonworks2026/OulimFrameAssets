# Oulim Frame 글꼴

Oulim Frame 앱이 **사용자가 그 글꼴을 고를 때만** 받는 액자용 글꼴이에요. 앱에 넣은 6종 밖의 27종이에요.

- 글꼴 파일은 이 저장소의 **Release** 에 올려요 (git 에는 넣지 않아요)
  - 받는 주소: `https://github.com/Raonworks2026/OulimFrameFonts/releases/download/<판>/<id>.ttf`
  - 목록 · 크기 · SHA-256: [`manifest.json`](manifest.json) (Release 에도 같은 파일)
- 앱은 받은 파일의 SHA-256 을 `manifest.json` 과 견주고, 기기 안에 두고 다시 받지 않아요. 받을 때 기기 정보를 보내지 않아요

## 라이선스

모든 글꼴은 **SIL Open Font License 1.1** 이에요 (원본: [google/fonts](https://github.com/google/fonts) `ofl/`). 글꼴마다 라이선스 글은 [`licenses/`](licenses/).
한글 글꼴은 앱에 필요한 글자(한글 음절 · 자모 · 라틴 · 문장부호 · 템플릿 한자 몇 자)만 남기고 줄였어요 — 바꾼 판이라 OFL 에 따라 같은 라이선스로 배포해요.
글꼴 자체를 따로 팔지 않아요.

## 만드는 법

원본을 google/fonts 에서 받아 굵기를 고정(가변 글꼴)하고 줄여요 — Oulim Frame 저장소의 글꼴 스크립트로 (fontTools).
판을 바꿀 때는 새 Release(`v2` …)를 만들고 `manifest.json` 의 `version` 을 올려요. 이미 낸 Release 의 파일은 바꾸지 않아요.
