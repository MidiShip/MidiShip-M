# Relinking MidiShip-M firmware (LGPL)

The firmware uses libraries under the GNU LGPL (for example **arduinoWebSockets**). To let you
replace or modify them, the application itself is supplied as a compiled object file `main.cpp.o`.
You can link it with your own versions of the LGPL libraries and get a working firmware image.

## Build environment used for v1.7

| Component | Version |
|---|---|
| PlatformIO platform | espressif32 (pioarduino) 55.3.31 |
| Arduino core for ESP32 | 3.3.1 (ESP-IDF 5.5) |
| Toolchain | xtensa-esp-elf 14.2.0+20241119 |
| Board | esp32-s3-devkitc-1 (ESP32-S3, 8 MB flash) |

Libraries (in `lib/`): ADS1115, ArduinoJson 7.4.3, EncButton 3.7.4, GyverIO 1.3.14, GyverOLED 1.6.4,
MIDIUSB_ESP32 0.0.1, WebSockets 2.7.2, arduino_midi_library 5.0.2.

MIDIUSB_ESP32 is patched so that the USB MIDI ports are named "MidiShip-M" (Windows shows them as MidiShip-M In/Out)
and a second port "MidiShip-M Host" relays the Cubase script of MidiShip Link Host:
replace `lib/MIDIUSB_ESP32/src/MIDIUSB_ESP32.cpp` and `MIDIUSB_ESP32.h` with the files from `lib_patches/` in this release.

## Steps

1. Install PlatformIO with the platform and Arduino core versions above.
2. Create a project folder with this layout:

   ```
   platformio.ini
   lib/        ← the libraries listed above (original or your modified versions)
   obj/main.cpp.o
   src/libs.cpp
   ```

3. `platformio.ini`:

   ```ini
   [env:esp32-s3-devkitc-1]
   platform = espressif32
   board = esp32-s3-devkitc-1
   framework = arduino
   build_flags = -Wl,${PROJECT_DIR}/obj/main.cpp.o
   ```

4. `src/libs.cpp` only pulls the libraries into the build (the application code is in `main.cpp.o`):

   ```cpp
   #include <Arduino.h>
   #include <Wire.h>
   #include <WiFi.h>
   #include <WebServer.h>
   #include <Update.h>
   #include <Preferences.h>
   #include <ArduinoJson.h>
   #include <WebSocketsServer.h>
   #include <ADS1115.h>
   #include <EncButton.h>
   #include <GyverOLED.h>
   #include <MIDIUSB_ESP32.h>
   ```

5. Run `pio run`. The result is `.pio/build/esp32-s3-devkitc-1/firmware.bin`; upload it through
   the web interface (**Firmware Update**) or with `pio run -t upload`.

Modified libraries must keep their public API (headers) compatible with the versions above.
If the link reports missing symbols from a library, add that library's header to `src/libs.cpp`.
