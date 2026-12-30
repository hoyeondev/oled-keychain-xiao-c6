
# OLED 키링 (XIAO ESP32-C6 + SH1106 SPI)

<p align="center">
<img width="45%"  alt="KakaoTalk_20261217_153514666_01" src="https://github.com/user-attachments/assets/de28d89b-ede4-406c-bf81-ac984d4310da" />
<img width="45%" alt="IMG_6130" src="https://github.com/user-attachments/assets/b1525646-39e0-4f24-afef-11004c57a139" />
</p>

<img width="180" height="320" alt="NQXS2180" src="https://github.com/user-attachments/assets/ffed106a-5b76-4cf8-98ca-c60f963bf532" />

1.3인치 OLED에 눈과 입 표정 애니메이션을 띄우는 작은 키링

> **원작 출처**
> - 영상: [Building a Tiny OLED Keychain | ESP32 project with free code](https://www.youtube.com/watch?v=c_qwv6NKEDg)
> - 원본 코드·3D 파일: [TechTalkies/Youtube-2 — 123_Keychain](https://github.com/TechTalkies/Youtube-2/tree/main/123_Keychain)
>

## 원본과 달라진 점

| 항목 | 원본 | 이 버전 |
|---|---|---|
| 보드 | XIAO ESP32-S3 / C3 | **XIAO ESP32-C6** |
| 디스플레이 연결 | SH1106 1.3" **I2C** (4핀) | SH1106 1.3" **SPI** (6핀, CS 없음) |
| 배터리 | 402020 3.7V 120mAh | **401525** 3.7V LiPo (100~120mAh) |
| 전원 스위치 | 슬라이드 스위치 (SS-12D07) | 같음 |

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
