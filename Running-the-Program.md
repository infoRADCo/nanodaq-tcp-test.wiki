# 프로그램 실행 방법

## 파일 구성

| 파일 | 역할 |
|---|---|
| `nanodaq_client.py` | 통신 라이브러리 (직접 실행 대상 아님, 다른 두 파일이 import해서 씀) |
| `monitor_gui.py` | ✅ 실시간 압력/온도 모니터링 GUI — **이 파일을 실행** |
| `test_connection.py` | GUI 없이 터미널에서 연결만 확인하는 CLI 스크립트 |
| `run_monitor.bat` | `monitor_gui.py`를 콘솔창 없이 더블클릭 실행하는 launcher |

## 방법 1 — 더블클릭 (가장 간단)

`run_monitor.bat` 더블클릭. 콘솔창 없이 바로 GUI 창만 뜹니다.

## 방법 2 — 터미널(PowerShell)에서 직접 실행

```powershell
cd "C:\Users\JECS\Desktop\CHELL NanoDAQ-LTS\nanodaq-tcp-test"
python monitor_gui.py
```

## 방법 3 — VS Code

`monitor_gui.py` 파일을 열고 에디터 우측 상단의 ▷(Run Python File) 버튼 클릭.
또는 VS Code 내장 터미널(`` Ctrl+` ``)에서 방법 2와 동일하게 입력.

## GUI 사용법

1. IP(`192.168.1.190`), Port(`101`) 확인 — 기본값 이미 입력되어 있음
2. **다른 프로그램(microDAQX, Serial Debug Assistant 등)이 연결을 잡고 있지 않은지 확인**
   (장비는 TCP 연결 1개만 허용)
3. **Connect** 클릭 → 자동으로 채널 수/Full Scale 인식 후 스트리밍 시작
4. 압력은 실시간, 온도는 주기적(기본 5초)으로 raw 값 갱신
5. **Stream On/Off**로 데이터 흐름 수동 제어, **Rezero**로 영점 조절 가능

## 속도 설정 바꾸기

- **압력 속도(Hz)**: `monitor_gui.py`에서 `client.set_rate(DataRate.HZ_100, ...)` 부분의
  `HZ_100`을 `HZ_200`/`HZ_50`/`HZ_1` 등으로 교체 (선택지는 `nanodaq_client.py`의 `DataRate` 참고)
- **온도 폴링 주기**: `monitor_gui.py` 상단의 `TEMP_POLL_INTERVAL = 5.0` 값을 원하는 초 단위로 변경
  - ⚠️ 압력 Rate를 낮게(1~5Hz) 쓸 경우, 온도 폴링 주기가 너무 짧으면 서로 간섭해서 압력 데이터가
    아예 안 들어오는 것처럼 보일 수 있습니다 — 자세한 내용은 [[Troubleshooting-and-Firmware-Quirks]] 참고
