# Desk-Clock-Plus
A Wi-Fi desk clock on a custom ESP32 PCB that shows the time, date and local weather. It dims itself at night using a light sensor, and has a Pomodoro study mode, all in a 3D-printed stand.

![PCB layout](Images/3D%20view%20of%20routed%20PCB.png)


## What does it do

 -Shows the **time and date88 on a 0.96" OLED (NTP time over Wifi,Sydney time zone)
 
 -Shows the **current weather** from the Open-Meteo service
- **Auto-dims** the screen in a dark room using a light sensor (LDR)
- Has a **Pomodoro timer** (25 min focus / 5 min break) with a buzzer alert
- Two buttons switch screens and control the timer
- Powered over **USB-C**

- ## How I built it
- 1. **Simulation (Wokwi):** I wrote and tested the code in Wokwi first. The free Wokwi plan does not support Wi-Fi, so the simulation uses a fake clock and demo weather. A `USE_WIFI` switch in the code turns on real Wi-Fi time and weather for the real hardware
  2. **Schematic (KiCad):** I drew the circuit and fixed everything KiCad's electrical rules check (ERC) found.
  3. **PCB (KiCad):** I placed the parts, routed the board and ran the design rules check (DRC). It is a 2-layer board, about 96 x 66 mm.
  4. **Case (3D CAD):** A 3D-printed case designed around the board's STEP model. *(in progress)*

## Hardware

| Part | What it does |
|---|---|
| ESP32-S3-WROOM-1 | Main chip with Wi-Fi and Bluetooth |
| AP2112K-3.3 | Turns USB 5V into 3.3V |
| USB-C connector + (2 x 5.1k resistors) | Power input |
| 0.96" SSD1306 OLED (I2C) | Display |
| LDR + 10k resistor + 100nF capacitor | Light sensor |
| Passive buzzer + MMBT3904 transistor + 1N4148 diode | Timer alert |
| 4 push buttons | Mode, Action, Reset, Boot |
| 10k pull-ups, 1uF and 100nF capacitors | Reset and power stability |
| 4 x M3 mounting holes | Outer Case of the Board |


## Folders

- `code/` Arduino code (`desk_clock.ino`)
- `kicad/` schematic and PCB files
- `gerbers/` files for ordering the board
- `images/` pictures of the schematic, PCB and case
- `materials/' BOM file with info on components and links (Aus)

## Status

- [x]  Basic Code tested in simulation
- [x] Schematic finished, ERC clean
- [x] PCB routed, DRC checked
- [ ] Case designed 
