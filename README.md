# EvvBlink-ESP32DevKit

An Embedded Workbench Product for an ESP32 DevKit. The LED changes state
every 500 ms. Pressing the button switches between 500 ms and 125 ms.

| Component | Source |
| --- | --- |
| Application | [evv-app-blink](https://github.com/ThousandsOfTies/evv-app-blink), pinned in `sources/app/` |
| Board | `evv-board-esp32-devkit`, pinned in `sources/board/` |
| Product | `main`, with component paths in `product.json` and wiring in `hardware/connections.csv` |

The application is pinned to the same commit as the RP2350-PLUS Product.
The App headers define Blink behavior and interval log messages. This Product's
`src/main.cpp` implements Arduino's `setup()` and `loop()`, uses the pins generated
in `.evv/pins.h`, and passes the active-low button's pressed state to the App.

## Build and try it

Clone with submodules. Use Python 3.11+ and install the Embedded Workbench
Python package in the environment used for the build.

```sh
git clone --recurse-submodules https://github.com/ThousandsOfTies/EvvBlink-ESP32DevKit.git
cd EvvBlink-ESP32DevKit
python -m pip install platformio esptool==4.11.0
python build.py
```

The build generates the GPIO settings and Wokwi circuit from
`hardware/connections.csv`. Open this Product folder in VS Code and
choose `Wokwi: Start Simulator`.

For the board, connect the button between GPIO 27 and GND. Connect GPIO 26
to the LED anode through a 330 Ω resistor, and the cathode to GND.
Upload with `python build.py --upload-port COM5` using your board's port.
The serial monitor uses 115200 baud.
