# 세이프스텝 UML (PlantUML)

`.puml` 파일은 **PlantUML 코드**예요. 글자로 쓰면 그림으로 바뀌어요. 그림(`.png`)도 같이 넣어 두었어요.
VS Code에서 `.puml`을 열고 `Alt + D`를 누르면 옆에 미리보기가 떠요(PlantUML 확장 필요).

| 파일 | 종류 | 무엇을 그렸나 |
|---|---|---|
| [01-messages](01-messages.png) | 클래스 | MQTT 메시지 7종의 상속 관계 (`common/messages.py`) |
| [02-module-pi-classes](02-module-pi-classes.png) | 클래스 | 모듈 파이: 판단 클래스, 진짜 부품과 가짜 부품이 같은 약속(interface)을 지킴 |
| [03-ai-laptop-classes](03-ai-laptop-classes.png) | 클래스 | AI 노트북: 영상 받기 → 위험 계산 → 보내기 |
| [04-system-flow](04-system-flow.png) | 활동 | 센서에서 경고까지, 장치별 칸으로 |
| [05-state-machine](05-state-machine.png) | 상태 | 운행 중 → 하차 중 ⇄ 일시정지 / 고장 |
| [06-red-sequence](06-red-sequence.png) | 시퀀스 | 오토바이가 다가올 때 메시지가 오가는 순서 (UC2) |
| [07-work-process](07-work-process.png) | 활동 | 우리 팀이 일한 방식 (M0 → 개발 반복 → M3 → 발표) |

## 그림 다시 만들기

`.puml`을 고친 뒤 아래 명령을 이 폴더에서 실행하면 `.png`가 새로 만들어져요(인터넷 필요 없음).

```powershell
java -jar "$env:USERPROFILE\.vscode\extensions\jebbs.plantuml-2.18.1\plantuml.jar" -charset UTF-8 -tpng *.puml
```

- 클래스·상태 그림은 `!pragma layout smetana`를 써서 Graphviz 없이도 그려져요.
- 기준: 2026-12-09 코드. 클래스는 중요한 것만 골랐고, 메서드도 주요한 것만 적었어요.
