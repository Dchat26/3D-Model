# 3D-Model

직접 설계하거나 수정해서 출력한 3D 모델 모음.
**Fusion 360**으로 모델링하고 **FDM 3D 프린터**로 출력한다.

## 폴더 구성
| 폴더 | 내용 |
|---|---|
| `<프로젝트 이름>/` | 개인 프로젝트에 쓰인 출력물 (예정: ESP32 체스 컴퓨터, 스마트룸 모니터) |
| [`management/`](management) | 프린터·필라멘트 관리와 작업 공간 정리용 모델 |
| [`misc/`](misc) | 그 밖의 개인 작업 |

## 프로젝트
| 프로젝트 | 출력물 | 코드 저장소 |
|---|---|---|
| ESP32 Chess Computer | 인코더 노브, 부품 고정판 (진행 중) | [esp32-chess-computer](https://github.com/Dchat26/esp32-chess-computer) |
| ESP32 Smart Room Monitor | 케이스 (예정) | [esp32-smart-room-monitor](https://github.com/Dchat26/esp32-smart-room-monitor) |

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
