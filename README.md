# 3D-Model

직접 설계하거나 수정해서 출력한 3D 모델 모음.
**Fusion 360**으로 모델링하고 **FDM 3D 프린터**로 출력한다.

## 폴더 구성
| 폴더 | 내용 |
|---|---|
| [`esp32-chess-computer/`](esp32-chess-computer) | ESP32 체스 컴퓨터의 인코더 고정 부품 |
| [`management/`](management) | 프린터·필라멘트 관리와 작업 공간 정리용 모델 |
| [`misc/`](misc) | 그 밖의 개인 작업 |

## 프로젝트
| 프로젝트 | 출력물 | 코드 저장소 |
|---|---|---|
| [ESP32 Chess Computer](esp32-chess-computer) | 노브, 스페이서, 인코더 어댑터, 그리드 보드 | [esp32-chess-computer](https://github.com/Dchat26/esp32-chess-computer) |
| ESP32 Smart Room Monitor | 케이스 (예정) | [esp32-smart-room-monitor](https://github.com/Dchat26/esp32-smart-room-monitor) |

## esp32-chess-computer
![인코더 고정](esp32-chess-computer/images/encoder-mount.jpg)

로터리 인코더를 브레드보드에 꽂으면 누를 때마다 들썩여서, 부품을 고정하는 출력물을 설계했다.
위에서부터 이 순서로 쌓인다.
```
노브          ← 인코더 축에 끼움
인코더 (KY-040)
스페이서      ← 모듈 뒷면 납땜부가 닿지 않게 띄움
인코더 어댑터 ← 모듈 구멍(M2.5, 간격 13.9mm) ↔ 그리드 격자
그리드 보드   ← 격자 구멍 + M3 인서트, 모듈마다 어댑터만 바꿔 재사용
```

| 부품 | 3MF | STL | STEP |
|---|---|---|---|
| 노브 | [3mf](esp32-chess-computer/3mf-format/encoder_nobe.3mf) | [stl](esp32-chess-computer/stl-format/encoder_nobe.stl) | [step](esp32-chess-computer/step-format/encoder_nobe.step) |
| 스페이서 | [3mf](esp32-chess-computer/3mf-format/adapter_spacer.3mf) | - | - |
| 인코더 어댑터 | [3mf](esp32-chess-computer/3mf-format/encoder_adapter.3mf) | [stl](esp32-chess-computer/stl-format/encoder_adapter.stl) | [step](esp32-chess-computer/step-format/encoder_adapter.step) |
| 그리드 보드 | [3mf](esp32-chess-computer/3mf-format/grid_board.3mf) | - | - |

자세한 설계 기록: [esp32-chess-computer/README.md](esp32-chess-computer)

## management
| 모델 | 설명 |
|---|---|
| [70 to 100 adapter](management/70%20to%20100%20adapter.3mf) | ___ |
| [CerealBox_NEW_Lid](management/CerealBox_NEW_Lid.3mf) | ___ |
| [fillatag](management/fillatag.3mf) | ___ |
| [fnatar_riser_logo_remove](management/fnatar_riser_logo_remove.3mf) | ___ |
| [tablet](management/tablet.3mf) | ___ |
| [tablet_case](management/tablet_case.3mf) | ___ |
| [tablet_info](management/tablet_info.3mf) | ___ |

## misc
| 모델 | 설명 |
|---|---|
| [chess_magent](misc/chess_magent) | ___ (킹, 퀸, 룩, 비숍, 나이트, 폰 6종) |

## 파일 형식
| 형식 | 용도 |
|---|---|
| `.3mf` | 출력 설정(레이어 높이, 서포트 등)까지 포함. 슬라이서에서 바로 출력 |
| `.stl` | 대부분의 슬라이서에서 열림. GitHub에서 3D 미리보기 가능 |
| `.step` | 다른 CAD 프로그램에서 치수를 수정할 수 있는 설계 파일 |

현재는 `.3mf` 위주이고, 앞으로 만드는 모델은 `.stl`과 `.step`도 함께 올린다.

## 규칙
- 폴더와 파일 이름은 영어로 쓴다 (링크 주소가 깨지지 않도록)
- 프로젝트 출력물은 모델마다 폴더를 하나 만들고 `README.md`에 치수, 공차, 출력 설정, 사진을 기록한다
