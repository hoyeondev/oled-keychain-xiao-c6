# 문제 해결

## 컴파일 에러

### `U8g2lib.h: No such file or directory`
U8g2 라이브러리가 설치되지 않았습니다.
1. **Sketch → Include Library → Manage Libraries...** (또는 왼쪽 책 모양 아이콘)
2. `U8g2` 검색 → **U8g2 by oliver** 설치

### `bits/error_constants.h: No such file or directory`
에러가 난 파일이 내 스케치가 아니라 esp32 보드 패키지 쪽(예: `Esp.cpp`)이라면, **컴파일러(툴체인)가 제대로 설치되지 않은 것**입니다. esp32 4.0.0 버전을 Windows에 설치했을 때 이 에러가 났습니다.

1. **Boards Manager**에서 `esp32 by Espressif Systems`를 **3.3.x 버전**으로 다시 설치합니다.
2. 그래도 안 되면 IDE를 닫고 `%LOCALAPPDATA%\Arduino15\packages\esp32` 폴더를 삭제한 다음 다시 설치합니다. 설치하는 동안에는 백신의 실시간 검사를 잠깐 꺼 두세요.
3. 그래도 안 되면 Windows의 긴 경로를 허용하고(관리자 PowerShell) 재부팅한 다음 2번을 다시 합니다.
   ```powershell
   New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
   ```

### 보드 목록에 XIAO_ESP32C6가 없음
**File → Preferences → Additional boards manager URLs**에 아래 주소를 추가하고, Boards Manager에서 esp32 **3.0.0 이상**을 설치합니다.
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

### `D1`, `D2`가 정의되지 않았다는 에러
보드가 XIAO_ESP32C6로 선택되지 않은 경우입니다. **Tools → Board**를 확인하세요.

## 업로드

### 포트가 보이지 않음
- 데이터 전송이 되는 USB-C 케이블인지 확인합니다. 충전 전용 케이블은 포트가 잡히지 않습니다.
- **BOOT 버튼을 누른 채로** USB를 꽂고 다시 업로드합니다.

## 화면

| 증상 | 확인할 것 |
|---|---|
| 화면이 아예 안 켜짐 | RST(D1)와 D/C(D2) 선이 서로 바뀌지 않았는지, VCC가 3V3에 연결됐는지 |
| 화면이 옆으로 2픽셀쯤 밀림 | 칩이 SSD1306인 경우 → 코드의 SSD1306용 생성자로 변경 |
| 화면이 깨지거나 노이즈가 보임 | `setBusClock`을 켰다면 그 줄을 지우기, 선이 너무 길지 않은지 |
| 켤 때마다 표정 순서가 똑같음 | `randomSeed(esp_random())`가 `setup()`에 있는지 |

## 배터리

| 증상 | 확인할 것 |
|---|---|
| USB를 꽂아도 충전이 안 됨 | 슬라이드 스위치가 켜져 있는지 (스위치가 배터리 + 선에 있음) |
| 배터리로 켜지지 않음 | BAT+/BAT− 극성, 스위치 가운데 핀이 배터리 +에 연결됐는지 |
| 케이스에 배터리가 안 들어감 | 배터리 두께가 4.0mm 이하인지 (401525, 402020) |
