# 3D-Model

직접 설계하거나 수정해서 출력한 3D 모델 모음.
**Fusion 360**으로 모델링하고 **FDM 3D 프린터**로 출력한다.

## 폴더 구성
| 폴더 | 내용 |
|---|---|
| [`esp32-chess-computer/`](esp32-chess-computer) | ESP32 체스 컴퓨터에 쓰인 출력물 |
| [`management/`](management) | 프린터·필라멘트 관리와 작업 공간 정리용 모델 |
| [`misc/`](misc) | 그 밖의 개인 작업 |

## 프로젝트
| 프로젝트 | 출력물 | 코드 저장소 |
|---|---|---|
| [ESP32 Chess Computer](esp32-chess-computer) | 그리드 보드, 인코더 어댑터, 스페이서, 노브 (계속 추가) | [esp32-chess-computer](https://github.com/Dchat26/esp32-chess-computer) |

## 파일 형식
| 형식 | 용도 |
|---|---|
| `.3mf` | 출력 설정(레이어 높이, 서포트 등)까지 포함. 슬라이서에서 바로 출력 |
| `.stl` | 대부분의 슬라이서에서 열림. GitHub에서 3D 미리보기 가능 |
| `.step` | 다른 CAD 프로그램에서 치수를 수정할 수 있는 설계 파일 |
