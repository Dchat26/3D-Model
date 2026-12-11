# ESP32 Chess Computer — 출력물

[ESP32 체스 컴퓨터](https://github.com/Dchat26/esp32-chess-computer)를 만들면서 필요할 때마다 설계하고 출력한 부품 모음.
Fusion 360으로 설계하고 FDM 프린터로 출력한다. 프로젝트가 진행되면 부품이 계속 추가된다.

## 부품 목록
| 부품 | 용도 | 3MF | STL | STEP | 추가 시점 |
|---|---|---|---|---|---|
| 그리드 보드 | 부품을 나사로 고정하는 범용 베이스 | [3mf](3mf-format/grid_board.3mf) | - | - | 06단계 |
| 인코더 어댑터 | 인코더 모듈 ↔ 그리드 보드 | [3mf](3mf-format/encoder_adapter.3mf) | [stl](stl-format/encoder_adapter.stl) | [step](step-format/encoder_adapter.step) | 06단계 |
| 스페이서 | 모듈과 어댑터 사이 간격 | [3mf](3mf-format/adapter_spacer.3mf) | - | - | 06단계 |
| 노브 | 로터리 인코더 손잡이 | [3mf](3mf-format/encoder_nobe.3mf) | [stl](stl-format/encoder_nobe.stl) | [step](step-format/encoder_nobe.step) | 06단계 |
| ESP32 어댑터 | ESP32 DevKit(30핀) ↔ 그리드 보드 | [3mf](3mf-format/esp32_adapter.3mf) | [stl](stl-format/esp32_adapter.stl) | [step](step-format/esp32_adapter.step) | 06단계 |
| TFT 어댑터 | 1.8" TFT 모듈 ↔ 그리드 보드 | [3mf](3mf-format/tft_adapter.3mf) | [stl](stl-format/tft_adapter.stl) | [step](step-format/tft_adapter.step) | 06단계 |
| OLED 어댑터 | 0.96" OLED(SSD1306) ↔ 그리드 보드 | [3mf](3mf-format/oled_adapter.3mf) | [stl](stl-format/oled_adapter.stl) | [step](step-format/oled_adapter.step) | 07단계 |

- `.3mf`: 출력 설정 포함, 슬라이서에서 바로 출력
- `.stl`: GitHub에서 3D 미리보기 가능
- `.step`: 다른 CAD에서 치수 수정 가능

## 설계 원칙
- **범용 베이스 + 부품별 어댑터:** 모듈마다 고정 구멍 위치가 제각각이라, 그리드 보드는 그대로 두고 **모듈마다 작은 어댑터만** 새로 만든다. 새 부품이 필요할 때 어댑터 하나만 설계하면 되고, 나중에 케이스를 만들 때도 어댑터 치수를 그대로 쓴다.
- **실측 후 설계:** 모듈 치수는 캘리퍼스로 직접 재서 설계한다.
- **공차는 테스트로 결정:** 끼워 맞추는 부분은 작은 테스트 조각으로 공차를 먼저 확인한다.

---

## 조립: 전체 배치 (06~07단계)
![그리드 보드 배치 (OLED 추가)](images/grid-layout-oled.jpg)

ESP32, TFT, 로터리 인코더(06단계)와 OLED(07단계)를 각각의 어댑터로 그리드 보드 한 장에 고정했다. 브레드보드에서 옮기면서 **선이 흔들려 접촉이 끊기는 문제가 줄었고**, 기기 형태로 다룰 수 있게 됐다.
- TFT는 금색 연결 띠(FPC)가 **아래쪽**에 오도록 달았다. 점퍼선이 띠를 누르거나 당기지 않게 하기 위해서다. 화면 방향은 코드(`setRotation`)로 맞춘다.
- OLED는 07단계에서 같은 방식(어댑터 하나 추가)으로 붙였다. 범용 베이스 덕분에 **새 부품마다 어댑터 하나만** 설계하면 됐다.
- 아직 취소 버튼만 브레드보드에 남아 있다.

---

## 조립: 로터리 인코더 고정 (06단계)
![인코더 고정](images/encoder-mount.jpg)

인코더 모듈을 브레드보드에 꽂아 두면 누를 때마다 들썩여서 선택 입력이 불안정했다. 위에서부터 이 순서로 쌓아 고정했다.
```
노브
인코더 (KY-040)
스페이서
인코더 어댑터
그리드 보드
```

**인코더 모듈 구멍 실측**
두 구멍의 바깥끝 거리 16.7mm, 안쪽끝 거리 11.1mm
```
구멍 지름 = (16.7 − 11.1) ÷ 2 = 2.8mm   → M2.5 나사
중심 간격 = (16.7 + 11.1) ÷ 2 = 13.9mm  → 격자 간격과 맞지 않음 → 어댑터로 연결
```

**노브**
- 옆면 홈 24개: 미끄럼 방지. 홈 사이에 남는 면이 1mm 이상(노즐 0.4mm로 출력 가능)이 되도록 개수를 정함
- 윗면 테두리 필렛: 반경을 홈 사이 면 폭의 절반보다 작게 해서 필렛끼리 겹치지 않게 함
- 윗면이 바닥에 닿게 뒤집어 출력: 축 구멍이 세로 방향이 되어 치수가 정확함

**사용한 하드웨어:** M2.5 나사(모듈 ↔ 어댑터), M3 나사 + 인서트 너트(어댑터 ↔ 그리드 보드)

---

## 새 부품을 추가할 때
1. `3mf-format/`, `stl-format/`, `step-format/`에 파일을 넣는다
2. 위 **부품 목록** 표에 한 줄 추가한다
3. 여러 부품을 조립하는 경우 `## 조립: ...` 섹션을 하나 추가해 사진, 순서, 실측값을 기록한다
