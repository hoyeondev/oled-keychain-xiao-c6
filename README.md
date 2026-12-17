# OLED 키링 (XIAO ESP32-C6 + SH1106 SPI 버전)

1.3인치 OLED에 눈과 입 표정 애니메이션을 띄우는 작은 키링입니다.
Tech Talkies의 **Tiny OLED Keychain**을 그대로 따라 만들면서, 구하기 쉬운 부품에 맞게 몇 가지를 바꿨습니다.

> **원작 출처**
> - 영상: [Building a Tiny OLED Keychain | ESP32 project with free code](https://www.youtube.com/watch?v=c_qwv6NKEDg)
> - 원본 코드·3D 파일: [TechTalkies/Youtube-2 — 123_Keychain](https://github.com/TechTalkies/Youtube-2/tree/main/123_Keychain)
>
> 이 레포의 펌웨어는 원본 코드를 수정한 것이며, 원작자의 저작권 표기를 그대로 남겨 두었습니다.
> 3D 프린팅용 STL 파일은 이 레포에 포함하지 않았으니 원본 레포에서 받아 주세요.

## 원본과 달라진 점

| 항목 | 원본 | 이 버전 |
|---|---|---|
| 보드 | XIAO ESP32-S3 / C3 | **XIAO ESP32-C6** |
| 디스플레이 연결 | SH1106 1.3" **I2C** (4핀) | SH1106 1.3" **SPI** (6핀, CS 없음) |
| 배터리 | 402020 3.7V 120mAh | **401525** 3.7V LiPo (100~120mAh) |
| 전원 스위치 | 슬라이드 스위치 (SS-12D07) | 같음 |

**왜 이렇게 바꿨나**
- **ESP32-C6:** 충전 전류가 100mA라서 120mAh급 소형 배터리에 알맞습니다. ESP32-C3는 충전 전류가 약 380mA라서 120mAh 배터리에는 권하지 않습니다.
- **401525 배터리:** 두께가 4.0mm로 402020과 같아서 원본 케이스에 그대로 들어갑니다. 케이스 STL을 재보니 배터리 자리의 위아래 여유가 약 4.1mm라, **4mm보다 두꺼운 배터리는 들어가지 않습니다.**

## 부품 목록

| 부품 | 사양 | 수량 |
|---|---|---|
| Seeed Studio XIAO ESP32-C6 | | 1 |
| 1.3인치 OLED | SH1106, 128×64, SPI 6핀 (GND, VCC, SCL, SDA, RST, D/C) | 1 |
| LiPo 배터리 | 401525, 3.7V, 보호회로 포함 | 1 |
| 슬라이드 스위치 | SS-12D07 (SPDT, 3핀) | 1 |
| 전선 | 30AWG 정도의 얇은 선 | 약간 |
| 3D 프린팅 케이스 | 원본 레포의 STL | 1세트 |

## 배선

![배선도](docs/wiring.svg)

### OLED ↔ XIAO ESP32-C6

| OLED 핀 | XIAO ESP32-C6 | 설명 |
|---|---|---|
| GND | GND | |
| VCC | 3V3 | |
| SCL | **D8** | SPI 클럭 (SCK) |
| SDA | **D10** | SPI 데이터 (MOSI) |
| RST | D1 | 리셋 |
| D/C | D2 | 명령/데이터 구분 |

- 핀 이름이 SCL/SDA라서 I2C처럼 보이지만 이 모듈은 **SPI**입니다. D4/D5(I2C 핀)에 연결하면 안 됩니다.
- CS 핀이 없는 모듈은 모듈 안에서 CS가 GND에 연결돼 있어서 따로 연결할 필요가 없습니다.
- RST는 반드시 연결하세요. 연결하지 않고 두면 화면이 안 켜지거나 불안정해질 수 있습니다.

### 배터리 · 스위치

| 연결 | |
|---|---|
| 배터리 + (빨간선) | 슬라이드 스위치 **가운데 핀** (COM) |
| 슬라이드 스위치 **바깥쪽 핀 하나** | XIAO 뒷면 **BAT+** 패드 |
| 슬라이드 스위치 나머지 핀 | 연결하지 않음 |
| 배터리 − (검은선) | XIAO 뒷면 **BAT−** 패드 |

- 배터리 패드는 **보드 뒷면**에 있습니다. 납땜하기 전에 패드 옆의 +/− 표시를 꼭 확인하세요. 극성을 반대로 연결하면 보드가 망가질 수 있습니다.
- 배터리 끝의 커넥터를 자를 때는 합선되지 않게 **선을 한 가닥씩** 자르세요.
- 스위치가 배터리 쪽에 있어서 **스위치가 꺼져 있으면 충전도 되지 않습니다.** 충전할 때는 스위치를 켠 상태로 USB-C를 꽂으세요.

## 펌웨어

코드: [`firmware/OLED_Keychain_SPI/OLED_Keychain_SPI.ino`](firmware/OLED_Keychain_SPI/OLED_Keychain_SPI.ino)

### 원본 코드에서 바꾼 부분
- 디스플레이 생성자를 I2C용에서 SPI용으로 변경
  ```cpp
  U8G2_SH1106_128X64_NONAME_F_4W_HW_SPI u8g2(U8G2_R0, U8X8_PIN_NONE, D2, D1);  // cs, dc, reset
  ```
- `Wire.h`와 `Wire.setClock()`을 빼고 `SPI.h`를 추가
- `randomSeed(esp_random())`를 추가해서 켤 때마다 표정 순서가 달라지도록 함
- 다른 개발 환경에서도 컴파일되도록 함수 선언을 위쪽에 추가

### 업로드 방법
1. **Arduino IDE**를 설치합니다.
2. **Boards Manager**에서 `esp32 by Espressif Systems`를 설치합니다. **3.3.x 버전을 권장**합니다. ESP32-C6는 2.x 버전에서 지원되지 않습니다.
3. **Library Manager**에서 `U8g2 by oliver`를 설치합니다.
4. **Tools → Board → esp32 → XIAO_ESP32C6**를 고르고, **Tools → Port**에서 포트를 고릅니다.
5. `OLED_Keychain_SPI` 폴더 안의 `.ino` 파일을 열고 업로드합니다. 스케치 폴더 이름과 파일 이름이 같아야 합니다.

화면이 옆으로 2픽셀쯤 밀려 보이면 칩이 SSD1306인 경우입니다. 코드에 주석으로 넣어둔 SSD1306용 생성자로 바꿔 주세요.

## 만드는 순서

1. 원본 레포에서 STL을 받아 출력합니다 → [3D 프린팅 가이드](docs/3d-printing.md)
2. 펌웨어를 먼저 업로드하고, USB 전원으로 화면이 잘 나오는지 확인합니다.
3. 배선도대로 OLED, 스위치, 배터리를 납땜합니다.
4. XIAO, 배터리, OLED를 케이스에 넣어보고 맞는지 확인한 다음 조립합니다.
5. 스위치를 켜서 배터리로 동작하는지 확인합니다.

문제가 생기면 [문제 해결](docs/troubleshooting.md)을 참고하세요.
