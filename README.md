# hoverboard-modify
![платка](/img/board.jpg)

## Гайд: две hoverboard-платы + ESP32 bridge

Этот раздел описывает, как повторить текущую конфигурацию проекта с нуля на обычном Linux или Windows через VSCode.

Итоговая схема:

- две hoverboard-платы с STM32F103 прошиваются `hoverboard-firmware-hack-FOC`;
- каждая hoverboard-плата управляет двумя моторами одной стороны робота;
- первая плата управляет двумя левыми колесами;
- вторая плата управляет двумя правыми колесами;
- ESP32 подключена к двум hoverboard-платам по UART;
- компьютер подключается к ESP32 по USB;
- компьютер отправляет `linear_m_s angular_rad_s`;
- ESP32 считает tank-drive RPM для левой и правой стороны;
- ESP32 ограничивает команду до `±30 RPM` и отправляет speed-команды на hoverboard-платы;
- ESP32 читает feedback и печатает RPM всех четырех колес.

### Что получилось в текущей версии

STM32 hoverboard firmware:

```c
#define CTRL_TYP_SEL    FOC_CTRL
#define CTRL_MOD_REQ    SPD_MODE
#define MOTOR_LEFT_ENA
#define MOTOR_RIGHT_ENA
#define N_MOT_MAX       1000
```

ESP32 firmware:

```text
Arduino/esp32_dual_hover_uart/esp32_dual_hover_uart.ino
```

Команда с компьютера:

```text
<linear_m_s> <angular_rad_s>
```

Лимит `30 RPM` находится на ESP32, а не в hoverboard firmware.

### 1. Клонирование репозитория

Linux:

```sh
git clone https://github.com/EFeru/hoverboard-firmware-hack-FOC.git
cd hoverboard-firmware-hack-FOC
```

windows:
Скачать через кнопочку

### 2. Установка инструментов на Linux

Для Ubuntu/Debian:

```sh
sudo apt update
sudo apt install git make gcc-arm-none-eabi stlink-tools
```

Arduino CLI можно поставить так:

```sh
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
```

После установки добавить ESP32 board package:

```sh
arduino-cli config init
arduino-cli config add board_manager.additional_urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32
```

### 3. Установка инструментов на Windows через VSCode

Рекомендуемый вариант на Windows:

- установить Git for Windows;
- установить VSCode;
- установить расширение PlatformIO IDE в VSCode;
- установить Arduino CLI или Arduino IDE;
- установить драйвер ST-Link;
- установить драйвер USB-UART для ESP32, например CH340 или CP210x.

Для ESP32 через Arduino CLI на Windows:

```powershell
arduino-cli config init
arduino-cli config add board_manager.additional_urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32
```

Для STM32 hoverboard firmware проще всего использовать PlatformIO в VSCode. Открыть папку репозитория в VSCode, дождаться установки зависимостей и собрать environment `VARIANT_USART`.

### 4. Настройка STM32 hoverboard firmware
делается в репозитории который мы склонили

Основной файл:

```text
Inc/config.h
```

Нужные настройки:

```c
#define MOTOR_LEFT_ENA
#define MOTOR_RIGHT_ENA
#define CTRL_TYP_SEL    FOC_CTRL
#define CTRL_MOD_REQ    SPD_MODE
#define N_MOT_MAX       1000
```

Для UART-варианта используется блок `VARIANT_USART`:

```c
#define CONTROL_SERIAL_USART2  0
#define FEEDBACK_SERIAL_USART2
```

Это значит, что управление и feedback идут через `USART2`, то есть левый sensor cable hoverboard-платы.

В `platformio.ini` выбран UART environment:

```ini
default_envs = VARIANT_USART
```

### 5. Сборка STM32 прошивки на Linux без Nix

Если установлен `gcc-arm-none-eabi`, собрать можно так:

```sh
make VARIANT=VARIANT_USART
```

После сборки появятся:

```text
build/hover.elf
build/hover.hex
build/hover.bin
```

Для прошивки нужен:

```text
build/hover.bin
```

### 6. Сборка STM32 прошивки на Windows через VSCode/PlatformIO

Открыть папку репозитория в VSCode.

Проверить `platformio.ini`:

```ini
default_envs = VARIANT_USART
```

В PlatformIO нажать `Build` или выполнить в PlatformIO terminal:

```powershell
pio run -e VARIANT_USART
```

Файл прошивки будет лежать примерно здесь:

```text
.pio/build/VARIANT_USART/firmware.bin
```

Если используется Makefile на Windows, нужен установленный ARM GCC toolchain и корректный `PATH`. Для большинства пользователей Windows проще PlatformIO.

### 7. Прошивка STM32 через ST-Link
#### Хардварь

нужно припаять провод к swd конектору
![pinout](https://raw.githubusercontent.com/EFeru/hoverboard-firmware-hack-FOC/main/docs/pictures/mainboard_pinout.png)
![board](/img/wires.jpg)
*в примере уже припаяны, куда надо припаивать обведенно*

Подключаем припаяный провод к стлинку
![stlink](/img/stlink.jpg)
Подключаем только землю и swdio+swclk, 3.3в подключать нельзя

#### Софтварь

Linux:

```sh
st-flash --reset write build/hover.bin 0x08000000
```

Windows через PlatformIO:

```powershell
pio run -e VARIANT_USART -t upload
```

Windows через `st-flash`, если он установлен и добавлен в `PATH`:

```powershell
st-flash --reset write .pio\build\VARIANT_USART\firmware.bin 0x08000000
```

Если есть две hoverboard-платы, прошить нужно обе платы одинаковой STM32 прошивкой.

### 8. Подключение ESP32 к hoverboard-платам

ESP32 UART pins в текущем sketch:

```cpp
static constexpr int BOARD_LEFT_RX_PIN = 16;
static constexpr int BOARD_LEFT_TX_PIN = 17;
static constexpr int BOARD_RIGHT_RX_PIN = 26;
static constexpr int BOARD_RIGHT_TX_PIN = 27;
```

Подключение:

```text
ESP32 GND        -> GND обеих hoverboard-плат
ESP32 GPIO17 TX2 -> RX UART левой hoverboard-платы
ESP32 GPIO16 RX2 -> TX UART левой hoverboard-платы
ESP32 GPIO27 TX1 -> RX UART правой hoverboard-платы
ESP32 GPIO26 RX1 -> TX UART правой hoverboard-платы
```

Важные предупреждения:

- Использовать только 3.3V UART.
- Не подключать красный провод sensor cable к ESP32: там может быть 12/15V.
- `USART2` на левом sensor cable не 5V tolerant.
- GND ESP32 и GND hoverboard-плат должны быть соединены.

### 9. Код ESP32 bridge

Файл:

```text
Arduino/esp32_dual_hover_uart/esp32_dual_hover_uart.ino
```

ESP32 принимает по USB Serial:

```text
<linear_m_s> <angular_rad_s>
```

Примеры:

```text
0.10 0.00
0.00 0.50
0.00 0.00
```

Параметры робота задаются переменными:

```cpp
static constexpr float WHEEL_BASE_WIDTH_M = 0.42f; // Расстояние между колёсами
static constexpr float WHEEL_RADIUS_M = 0.128f // Радиус колеса;
static constexpr int8_t RIGHT_MOTOR_DIRECTION = -1 // Инвертируем правое колесо;
```

Лимиты по оборотам:

```cpp
static constexpr float TARGET_RPM_MIN = -30.0f;
static constexpr float TARGET_RPM_MAX = 30.0f;
```

### 10. Протокол общения с hoverboard

ESP32 отправляет бинарный пакет:

```cpp
struct SerialCommand {
  uint16_t start;
  int16_t steer;
  int16_t speed;
  uint16_t checksum;
};
```

Start frame:

```cpp
0xABCD
```

Checksum:

```cpp
checksum = start ^ steer ^ speed;
```

Для одной стороны робота ESP32 отправляет одинаковые `steer` и `speed`:

```cpp
command.steer = speed;
command.speed = speed;
```

Так на одной hoverboard-плате оба мотора получают одинаковую команду.

### 11. Feedback от hoverboard-плат

Пакет feedback:

```cpp
struct SerialFeedback {
  uint16_t start;
  int16_t cmd1;
  int16_t cmd2;
  int16_t speedR_meas;
  int16_t speedL_meas;
  int16_t batVoltage;
  int16_t boardTemp;
  uint16_t cmdLed;
  uint16_t checksum;
};
```

ESP32 печатает:

```text
L1:<rpm> L2:<rpm> R1:<rpm> R2:<rpm> cmdL:<rpm> cmdR:<rpm>
```

Пример:

```text
L1:0 L2:0 R1:0 R2:0 cmdL:1.00 cmdR:-1.00
```

### 12. Сборка и прошивка ESP32 на Linux

Сборка:

```sh
arduino-cli compile --fqbn esp32:esp32:esp32 Arduino/esp32_dual_hover_uart
```

Прошивка, если ESP32 на `/dev/ttyUSB0`:

```sh
arduino-cli upload -p /dev/ttyUSB0 --fqbn esp32:esp32:esp32:UploadSpeed=115200 Arduino/esp32_dual_hover_uart
```

Если порт другой, посмотреть можно так:

```sh
arduino-cli board list
```

### 13. Сборка и прошивка ESP32 на Windows

Узнать COM-порт ESP32 в Device Manager, например `COM5`.

#### Команды

Сборка:

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32 Arduino\esp32_dual_hover_uart
```

Прошивка:

```powershell
arduino-cli upload -p COM5 --fqbn esp32:esp32:esp32:UploadSpeed=115200 Arduino\esp32_dual_hover_uart
```

#### Графика

В Arduino IDE можно открыть `esp32_dual_hover_uart/esp32_dual_hover_uart.ino`, выбрать board `ESP32 Dev Module`, выбрать COM-порт и нажать Upload.

### 14. Проверка работы

После reset ESP32 должен писать:

```text
ESP32 dual hoverboard UART bridge ready
Send: <linear_m_s> <angular_rad_s>
```

Команда:

```text
0.0268 0.0
```

Должна превратиться примерно в:

```text
cmdL:1.00 cmdR:-1.00
```

Знак правой стороны отрицательный из-за:

```cpp
RIGHT_MOTOR_DIRECTION = -1
```

### 15. Краткий порядок повторения

1. Склонировать репозиторий.
2. Настроить `Inc/config.h` под `VARIANT_USART`, `SPD_MODE`, оба мотора.
3. Собрать STM32 firmware.
4. Прошить обе hoverboard-платы через ST-Link.
5. Подключить ESP32 к UART обеих hoverboard-плат.
6. Собрать и прошить ESP32 sketch.
7. Отправить в Serial Monitor команду `linear_m_s angular_rad_s`.
8. Проверить feedback `L1 L2 R1 R2`.
