








---------------------- Resume work from here next time(29 dec 2026) -- start -----------------------------------------------------------
# ESP32-S3 CAM – Project Setup & Debugging Notes

**Last updated:** 29 December 2026  
**Project:** Live camera feed from ESP32-S3 to laptop browser using Wi-Fi.

---

## 1. Hardware details

| Component | Details |
|---|---|
| Board | Keyestudio MB0184 ESP32-S3 CAM |
| Microcontroller | ESP32-S3-WROOM-1-N16R8 |
| Camera sensor | OV3660 |
| Flash | 16 MB |
| PSRAM | 8 MB |
| Camera interface | DVP |
| Development environment | Arduino IDE |
| Laptop OS | Windows |

### USB ports

- Lower USB-C: USB-to-UART (CH340C), used for uploading code and Serial Monitor.
- Upper USB-C: USB-OTG.

## 2. Objective

Capture continuous images using the OV3660 camera attached to ESP32-S3 and display the live video feed in a laptop browser over Wi-Fi.

Expected architecture:

Camera → ESP32-S3 → Wi-Fi → Laptop browser.

## 3. Arduino IDE setup

Installed ESP32 board package:

- ESP32 by Espressif Systems
- Version: 3.3.12

Selected board:

- ESP32S3 Dev Module

Previously configured settings:

- Flash Size: 16 MB
- PSRAM: OPI PSRAM
- Partition Scheme: Huge APP
- Upload Speed: 115200
- USB CDC On Boot: Disabled

These settings were used during debugging. Verify them again if necessary.

## 4. Arduino example used

Instead of maintaining a custom camera sketch, we switched to the built-in Arduino example:

File → Examples → ESP32 → Camera → CameraWebServer

Relevant files:

- CameraWebServer.ino
- board_config.h
- camera_pins.h

### Important camera model selection

Initially, the wrong camera model was selected.

Incorrect:

```cpp
#define CAMERA_MODEL_ESP_EYE
```

Correct:

```cpp
//#define CAMERA_MODEL_ESP_EYE
#define CAMERA_MODEL_ESP32S3_EYE
```

This was corrected in `board_config.h`.

The Keyestudio documentation specifies `CAMERA_MODEL_ESP32S3_EYE` for this board.

## 5. Camera GPIO configuration

We inspected `camera_pins.h` and compared its values with the Keyestudio MB0184 pinout.

The GPIO configuration matched.

| Camera signal | GPIO |
|---|---:|
| SIOD | 4 |
| SIOC | 5 |
| VSYNC | 6 |
| HREF | 7 |
| XCLK | 15 |
| Y9 | 16 |
| Y8 | 17 |
| Y7 | 18 |
| Y6 | 12 |
| Y5 | 10 |
| Y4 | 8 |
| Y3 | 9 |
| Y2 | 11 |
| PCLK | 13 |

**Conclusion:** No GPIO modifications were necessary.

## 6. Camera configuration changes

Initially, the camera configuration was declared as:

```cpp
camera_config_t config;
```

We changed it to:

```cpp
camera_config_t config = {};
```

This initializes the configuration structure to zero before assigning individual fields.

The change was saved locally using Ctrl + S. It does not modify the official Arduino example or publish anything publicly.

### JPEG initialization problem

Initially, we received:

```text
E (424) camera: JPEG format is not supported on this sensor
Camera init failed with error 0x106
```

This occurred when using:

```cpp
config.pixel_format = PIXFORMAT_JPEG;
```

### Diagnostic change: RGB565

We temporarily changed the pixel format:

```cpp
config.pixel_format = PIXFORMAT_RGB565;
```

After this change, the camera successfully initialized.

Serial Monitor showed:

```text
WiFi connected
Camera Ready! Use 'http://192.168.1.7' to connect
```

**Important:** RGB565 is our currently working configuration. JPEG support is still unresolved.

## 7. Successful live video streaming

We successfully opened the CameraWebServer webpage in Chrome.

URL at the time:

```text
http://192.168.1.7
```

We clicked **Start Stream** and successfully viewed the live camera feed.

This confirms that:

- Camera initialization works with RGB565.
- Wi-Fi connection can work.
- CameraWebServer can serve the video.
- Laptop browser can display the live feed.

A backup of the working sketch has been created.

**Do not overwrite the backup.**

## 8. Wi-Fi debugging

We initially experienced continuous loading in the browser.

The ESP32 sometimes printed:

```text
E (92046) wifi:Set status to INIT
E (171766) wifi:Set status to INIT
```

At other times, it successfully printed:

```text
WiFi connected
Camera Ready! Use 'http://192.168.1.7' to connect
```

We tested connectivity using Windows CMD:

```cmd
ping 192.168.1.7
```

We received:

```text
Request timed out.
```

On an earlier attempt, we received:

```text
Reply from 192.168.1.4: Destination host unreachable.
```

We also experimented with a mobile hotspot, but returned to the original Wi-Fi because the original Wi-Fi worked successfully.

### Important discovery: Mobile joining Wi-Fi freezes video

We established this behaviour:

| Connected devices | Result |
|---|---|
| Laptop + ESP32 | Video works |
| Laptop + ESP32 + mobile | Video freezes immediately |

Additional observations:

- When the mobile joins, video freezes immediately.
- Serial Monitor does not display any new messages at that moment.
- Ping to `192.168.1.7` subsequently times out.
- The cause has NOT yet been identified.

Possible causes being investigated:

1. Router client isolation or other router behaviour.
2. IP address conflict.
3. ESP32 network connectivity problem.
4. Network-level interference or instability.

These are hypotheses, not confirmed causes.

## 9. Video orientation

The video appeared reversed/mirrored.

We discussed the following sensor settings:

```cpp
s->set_hmirror(s, 1);
s->set_vflip(s, 0);
```

These settings were suggested as a possible correction for horizontal mirroring.

Alternative for vertical inversion:

```cpp
s->set_hmirror(s, 0);
s->set_vflip(s, 1);
```

The final orientation correction has not been confirmed.

## 10. Current status

| Area | Status |
|---|---|
| Board identification | Confirmed |
| Arduino IDE installation | Working |
| Camera model selection | Corrected |
| Camera GPIO mapping | Verified |
| Camera configuration initialization | Changed to zero initialization |
| RGB565 camera initialization | Working |
| JPEG camera initialization | Failing |
| Wi-Fi connection | Works under some conditions |
| CameraWebServer webpage | Successfully opened |
| Live video streaming | Successfully tested |
| Backup of working code | Completed |
| Video orientation | Needs confirmation |
| Mobile joining Wi-Fi freezes video | Unresolved |

---

# 11. Next steps – Continue from here

### Priority 1: Investigate mobile-triggered video freezing

This is our most immediate unresolved issue.

When resuming:

1. Connect laptop and ESP32 to the original Wi-Fi.
2. Start the video stream.
3. Confirm that it works.
4. Connect the mobile to the same Wi-Fi.
5. Observe whether the video freezes.
6. Check whether the ESP32 still appears in the router's connected-device list.

Collect these details:

- Laptop IPv4 address.
- ESP32 IP address.
- Mobile IPv4 address.
- Router's connected-device list.
- Whether the ESP32 remains connected after the mobile joins.

We had not yet collected the mobile's IP address.

### Priority 2: Investigate JPEG support

The current working configuration is:

```cpp
config.pixel_format = PIXFORMAT_RGB565;
```

We want to eventually restore:

```cpp
config.pixel_format = PIXFORMAT_JPEG;
```

But first investigate why the OV3660 is being reported as not supporting JPEG.

A useful diagnostic we discussed adding after camera initialization:

```cpp
sensor_t *s = esp_camera_sensor_get();

if (s != NULL) {
    Serial.printf("Camera PID: 0x%04X\n", s->id.PID);
} else {
    Serial.println("Camera sensor not detected!");
}
```

This diagnostic was proposed but has not been confirmed as implemented or tested.

### Priority 3: Correct video orientation

Determine whether the issue is:
- Horizontal mirroring.
- Vertical flipping.
- Both.

Then configure `set_hmirror()` and `set_vflip()` appropriately.

---

## 12. Important instructions for future debugging

1. Always preserve the working sketch.
2. Make one change at a time.
3. Verify and upload after each change.
4. Check Serial Monitor at 115200 baud.
5. Do not change GPIO mappings without evidence.
6. Do not confuse successful RGB565 initialization with successful JPEG initialization.
7. Do not assume that a failed ping alone proves the ESP32 is disconnected.

## 13. Reference documentation

Keyestudio official board documentation:

https://docs.keyestudio.com/projects/MB0184/en/latest/docs/MB0184%20ESP32-S3%20CAM%20Development%20Board.html

Arduino example:

File → Examples → ESP32 → Camera → CameraWebServer

**END OF DEBUGGING NOTES**

Current working milestone: Live camera video successfully displayed in laptop browser using RGB565. The main unresolved issue is why adding the mobile to the Wi-Fi network freezes the stream.

---------------------- Resume work from here next time -- End -----------------------------------------------------------
