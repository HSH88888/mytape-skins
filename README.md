# 📼 MyTape Player 스킨 모음

[MyTape Player](https://github.com/HSH88888/mytape-player) 앱이 스킨 고르는 창의 **[받기]** 로 내려받는 스킨들입니다.
앱은 `skins.json` 을 읽어 목록을 보여 주고, 고른 스킨의 폴더를 받아 폰 안에 저장합니다.

## 구조

```
skins.json            ← 스킨 목록 (이름 · 그림 파일 · 색)
skins/<id>/
  thumb.jpg           고르는 창의 미리보기
  deck.jpg            데크 사진 (941 × 1672)
  top.jpg             맨 위 건반 줄 (높인 그림)
  metal.jpg           금속 판 무늬
  metal_even.jpg      금속 띠
  hub_l.png hub_r.png 릴 바퀴 (왼쪽 · 오른쪽)
  lit_rew.png lit_play.png lit_pause.png lit_stop.png lit_ff.png   눌린 버튼 불빛
```

`skins.json` 의 `colors` 는 앱이 그리는 불빛·글자 색, `rack` 은 아래 테이프 랙의 색입니다
(색은 `#AARRGGBB`, 빠진 값은 기본 스킨 값). `bytes` 는 그림 12개를 합친 크기 — 받는 중 % 계산에 씁니다.

## 스킨 넣는 법

1. `skins/<새 id>/` 폴더를 만들고 위 파일 12개를 같은 이름으로 넣습니다.
2. `skins.json` 의 `skins` 목록에 항목 하나를 더합니다 (다른 스킨을 복사해 고치면 쉽습니다).
3. 올리면 끝 — 앱을 다시 빌드할 필요가 없습니다.

## 들어 있는 스킨 (12)

CLASSIC · STEEL WHITE · SILVER STAINLESS · YELLOW CORE · SUNSET DRIVE · MANGA DECK · NEON PINK · DUO LIGHT ·
VIOLET HAZE · LIME RUSH · MOON ORBIT · NEON SKYLINE

> 캐릭터 그림이 들어간 스킨(엣지러너 3종)은 저작권 때문에 이 공개 저장소에 두지 않습니다.
