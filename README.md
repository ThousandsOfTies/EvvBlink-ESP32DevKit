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

## Embedded Workbench · Linux GPIO simulation

Run on Linux or WSL with Embedded Workbench, Python 3.11+, g++ and Linux GPIO v2 headers.
The simulation links the Product's `src/main.cpp` and pinned Blink application with
a Linux host implementation of `board_io.h`. It uses the Product wiring and does
not require the target SDK. The host executable is separate from the target firmware.
It is a functional test of the application, not CPU or peripheral timing emulation.

```sh
git submodule update --init --recursive
evv product validate
evv product build --for simulation
```

On a dedicated Linux guest with gpio-sim, configfs and aiohttp, run the following
with permission to create virtual GPIO devices. Use one simulation at a time.
Open [WebPanel](http://127.0.0.1:8810/) while running.

```sh
evv product sim start
evv product sim test
evv product sim stop
```

The test checks LED transitions at 500 and 125 ms, including a held button.
The simulation binary and wiring are under `.evv/simulation/`. For the physical
target use `evv product build` with the prerequisites above.
