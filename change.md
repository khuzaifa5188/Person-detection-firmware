# Change Log (Model Update + Stability + UI)

This file summarizes the changes made to integrate the new Edge Impulse model, stabilize runtime behavior, and update the web UI wording from fire detection to person detection.

## 1) Model Integration

Replaced model export folders with the new model package contents:

- `model-parameters/`
- `tflite-model/`
- `edge-impulse-sdk/`

## 2) README-Required Reapplied Patches

Reapplied the project-specific integration patches after model replacement:

- `edge-impulse-sdk/classifier/ei_print_results.h`
- `edge-impulse/inference/ei_run_camera_impulse.cpp`
- `edge-impulse/ingestion-sdk-platform/sensors/ei_camera.cpp`
- `firmware-sdk/ei_device_lib.cpp`

These patches preserve custom detection data flow, inference loop behavior, and camera handling expected by this firmware.

## 3) Runtime Stability Fixes (ESP32-S3)

Adjusted ESP-NN backend handling to avoid unstable S3-specific assembly path usage observed during runtime reset/free sequences.

Files updated:

- `edge-impulse-sdk/porting/espressif/ESP-NN/include/esp_nn.h`
- `main/CMakeLists.txt`

## 4) Web UI Renaming: Fire -> Person

Updated user-facing website wording so the interface denotes person detection instead of fire detection.

Main updates in `main/main.cpp`:

- Page title: `Drone Fire Detection` -> `Drone Person Detection`
- Header: `DRONE FIRE DETECTION` -> `DRONE PERSON DETECTION`
- Alert banner: `FIRE DETECTED!` -> `PERSON DETECTED!`
- Status line: `FIRE:` -> `PERSON:`
- Swarm card label: `Fire:` -> `Person:`
- Log label on detection: `[FIRE] Detected...` -> `[PERSON] Detected...`
- Startup text/log banner updated to person detection wording

## 5) JPEG Robustness Improvement

To reduce browser-side `jpeg decompression failed` issues from malformed/truncated frames, frame validity checking was tightened in `main/main.cpp`:

- Kept JPEG SOI check (`0xFF 0xD8`)
- Added JPEG EOI check (`... 0xFF 0xD9`)

Only frames with both valid start and end markers are cached/served.

## 6) Build and Compile Validation

Build was re-run successfully after these changes using ESP-IDF build flow.

Command path used:

- VS Code ESP-IDF build command (equivalent to `idf.py build`)

Successful result summary:

- ELF linked successfully
- Firmware binary generated: `build/ei_firmware_esp32.bin`
- Final app binary size: `0x11c720`
- Smallest app partition: `0x300000`
- Free partition space: `0x1e38e0` (63%)

Notes:

- Build completed with warnings only (no compile/link errors).
