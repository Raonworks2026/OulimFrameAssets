# Oulim Frame 받기 파일

Oulim Frame 앱이 **사용자가 고를 때만** 받는 글꼴 · 장식 테두리 · 바깥 틀이에요. 앱에는 기본 몇 종만 넣고, 늘어나는 것은 여기서 받아요.

- 목록: [`catalog.json`](catalog.json) — 항목마다 id · 종류(`font` · `border` · `frame`) · 이름 · 묶음 · Release · 파일 · 크기 · SHA-256 · `pro`
- 파일은 이 저장소의 **Release** 에 올려요 (git 에는 넣지 않아요) — 글꼴 `v1` · 테두리 · 틀 `decor-v1` · AI 모델 `models-v1` · `models-v2` · `models-v3`(iOS) · `models-v4`(거리 재기) · `models-v5`(거리 재기 iOS)
  - 받는 주소: `https://github.com/Raonworks2026/OulimFrameAssets/releases/download/<release>/<file>`
  - 글꼴 — Release `v1` (목록 원본 [`manifest.json`](manifest.json)) · 테두리 · 틀 — Release `decor-v1` (값 JSON + 썸네일 PNG)
- 앱은 고르기 화면을 열 때 목록과 썸네일을, 항목을 누를 때 그 파일만 받아요. 받은 파일의 SHA-256 을 목록과 견주고 기기 안에 두어 다시 받지 않아요. 받을 때 기기 · 사용자 정보는 보내지 않아요
- `pro: true` 항목은 앱의 Oulim Frame Pro 에서 열려요 (앱 안 잠금)

## 라이선스

- 글꼴은 모두 **SIL Open Font License 1.1** 이에요 (원본: [google/fonts](https://github.com/google/fonts) `ofl/`). 글꼴마다 라이선스 글은 [`licenses/`](licenses/). 한글 글꼴은 필요한 글자만 남겨 줄인 바꾼 판이라 OFL 에 따라 같은 라이선스로 배포해요. 글꼴 자체를 따로 팔지 않아요
- **일본어 글꼴 11종** (Release `fonts-v5`) — 가나 · JIS 1수준 한자에 인명용 · 상용 한자를 모두 더해 다시 줄인 판 (원본에 있는 글자만). 라이선스는 `fonts-v3` 와 같아요 (OFL 1.1, Kosugi Maru 는 Apache 2.0)
- **조선궁서체** (Release `fonts-v4`) — 조선일보 전용서체. 개인 · 기업 무료, 배포된 형태 그대로만 써요 — 그래서 **원본 파일을 줄이거나 고치지 않고 그대로** 올렸어요 (zip 안의 `ChosunGs.TTF` 를 이름만 바꿔서). 대가를 받지 않아요(무료, Pro 아님). 원문은 [`licenses/Chosun-Fonts.txt`](licenses/Chosun-Fonts.txt)
- 장식 테두리 · 바깥 틀은 Oulim 이 새로 그린 것이에요 (전통 문양을 바탕으로)
- **AI 모델** (Release `models-v1`) — 모두 **Apache License 2.0** ([`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt)). 앱은 기기 안에서만 돌려요 (사진은 밖으로 나가지 않아요)
  - `subject-u2netp-*` — U²-Net 작은 판(u2netp, xuebinqin/U-2-Net). 바꾼 것: 입력을 320×320 으로 고정해 단순화(onnxsim) · LiteRT 로 변환(onnx2tf, float16)
  - `skin-selfie-multiclass-*` — Google MediaPipe Selfie Multiclass Segmenter. 바꾼 것: ONNX 로 변환(tf2onnx, 개발 창용) · float16 LiteRT 로 다시 저장(onnx2tf)
  - 변환 뒤 원본과 출력 차이를 확인했어요 (float32 ≤ 0.0001 · float16 ≤ 0.01)
  - `*.mlmodel` (Release `models-v3`) — iOS 판. 위 ONNX 를 Core ML 로 바꿨어요 (onnx2torch → coremltools, 입력 · 출력을 NHWC 로 감쌈 · 무게 float16). 실제 사진에서 ONNX 와 견줘 확인했어요 (피부 클래스 · 피사체 마스크 일치 99.5% 이상)
  - `depth-anything-v2-small-int8.tflite` · `.onnx` (Release `models-v4`) — 거리 재기. [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) **Small** (Apache-2.0) 을 int8 로 줄였어요
  - `depth-anything-v2-small-252-int8.tflite` (Release `models-v7`) — 입력을 252 로 줄인 Android 판. 라이선스는 위와 같아요
  - `depth-anything-v2-small-int8.mlmodel` (Release `models-v5`) — 거리 재기의 iOS 판. ONNX 를 Core ML 로 바꾸고 큰 무게만 int8 로 줄였어요. 견본 사진 12장에서 원본과 상관 0.9997 이상

## 판 규칙

이미 낸 Release 의 파일은 바꾸지 않아요. 바꾸거나 더할 때는 새 Release(`v2` · `decor-v2` …)를 만들고 `catalog.json` 의 그 항목만 새 Release 로 가리켜요.
앱이 모르는 새 그리기 종류가 생기면 그 항목에 `minApp` 을 올려 옛 앱에서는 숨겨요.
