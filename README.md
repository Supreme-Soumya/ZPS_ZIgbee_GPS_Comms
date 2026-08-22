# ZPS_ZIgbee_GPS_Node
![ESP32-C6](https://img.shields.io/badge/ESP32--C6-Tested-success)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.3.2-blue)

A Zigbee based WSN node built using ESP32-C6, a NEO-7M GPS module and an HMC5883L digital compass

### Motivation
If you tried to make a project with zigbee outside the built-in examples from arduino ide or esp ide, you know it is frustratingly cumbersome. I went through it and hence sharing some of my experience, so you don't have to go through same hassle.

---

**This project makes use of ESP32-C6-Devkitc-1-N8 modules as the coordinator and the end device (router) nodes. To flash these boards, I used ESP IDE with ESP IDF version 5.3.2 (For some reason they removed some of the zigbee stack featureset in later versions). I faced many compilation issue while doing this on Windows, so eventually installed Ubuntu 24.04.4 and there downloaded ESP IDF 5.3.2, then this worked. So if you are facing errors while compiling, the IDF version could be the issue.**

---

### Project Description
1. The sensor node (`gps_end_device`) reads live NMEA sentences (`$GPGGA` / `$GPRMC`, `$GNGGA` / `$GNRMC`) from a NEO-7M GPS module over UART, and heading data from an HMC5883L digital compass over I2C.
2. Every 5 seconds, it packages the latest GPS fix — latitude, longitude, altitude, speed, course, compass heading, satellite count, HDOP, fix status and UTC timestamp — into a JSON string and writes it to a custom Zigbee cluster attribute on the coordinator.
3. The coordinator receives this ZCL write-attribute command, parses the JSON payload, and prints a formatted GPS update block to the serial monitor.

---

### Block Diagram
<p align="center">
  <img src="documentations/Block_Diagram.png" width="400">
</p>

> placeholder

---

### Repository Structure
```text
ZPS_ZIgbee_GPS_Node/
├── photos/                  # Hardware photos / diagrams
├── src/
│   ├── gps_coordinator/     # Coordinator firmware — receives + logs GPS data
│   │   ├── coordinator.c
│   │   ├── coordinator.h
│   │   ├── gps_reader.c
│   │   └── gps_reader.h
│   └── gps_end_device/      # Sensor node firmware — reads GPS + compass, sends over Zigbee
│       ├── end_device.c
│       ├── end_device.h
│       ├── gps_reader.c
│       └── gps_reader.h
├── LICENSE
└── README.md
```

---

### Software Requirements
- ESP-IDF v5.3.2
- ESP IDE
- ESP Zigbee SDK

---

### Hardware Requirements
- 2x ESP32-C6-DevKitC-1-N8 (one coordinator, one sensor node)
- 1x u-blox NEO-7M GPS module with built-in HMC5883L compass

---

### Wiring
#### Sensor Node Side (`gps_end_device`)

> **Note**
> The GPS module used here has the HMC5883L compass built in, so it's a single 6-wire connection — GPS over **UART1**, compass over **I2C0**.

**NEO-7M GPS Module (with built-in compass)**

| Module Pin | ESP32-C6 Pin |
|------------|--------------|
| VCC        | 3.3V |
| GND        | GND |
| TX         | GPIO6 (UART1 RX) |
| RX         | GPIO7 (UART1 TX) |
| SDA        | GPIO10 (I2C0) |
| SCL        | GPIO11 (I2C0) |

UART baud rate: `9600` · I2C address: `0x1E` · I2C clock speed: `100kHz`

---

### Pre-flashing Instructions
1. Before clicking build, make sure you have chosen the correct board. It is best practice to make sure your com port detects the chip automatically through the inbuilt detect option while you select the board.
2. After you have used this code, update the `Cmakelists.txt` within the main folder with the name of the .c files you are saving as.
   It should be like this — for the coordinator:
  ```cmake
	idf_component_register(
	  SRCS
		  "coordinator.c"
		  "gps_reader.c"
      INCLUDE_DIRS
      	"."
	)
  ```
   and for the sensor node:
  ```cmake
	idf_component_register(
	  SRCS
		  "end_device.c"
		  "gps_reader.c"
      INCLUDE_DIRS
      	"."
	)
  ```
3. While flashing, before you connect the usb cable to the ESP board, press and hold the boot button, connect the cable then release, makes the board enter boot mode.
4. If you have already tried flashing other zigbee firmwares before and want to start over again, you should erase the chip's old firmware before uploading new, cause even if you change firmware, the zigbee defined pan id and address remains unchanged. I like to do it by going in `eim > Open Dashboard > Open IDF Terminal (1st Option)` then type `esptool.py --chip YOUR_CHIP --port YOUR_PORT erase_flash`.
   For Windows, the com port would be like `COM5`, for Linux it would be of the format `/dev/ttyUSB0`

---

### Pairing Procedure
1. Flash the coordinator first
2. Flash the sensor node (Don't flash the codes from separate PCs, doing so assigns them separate addresses, hence pairing fails)
3. Turn on the coordinator first, wait a few seconds to let it form the network.
4. Turn on the sensor node next.
5. Check serial monitor to see if the sensor node joined the network.

---

### Expected Serial Output

After flashing the coordinator and powering on the Zigbee network, the serial monitor should show messages similar to the following:

```text
I (512) COORDINATOR: Initialising Zigbee stack
I (1132) COORDINATOR: Network formed  PAN:0x6e19  CH:13  Addr:0x0000
I (1142) COORDINATOR: Network steering started — waiting for devices
```

Once the sensor node joins the network, the coordinator should begin receiving GPS updates every 5 seconds:

```text
I (5312) COORDINATOR: Device joined: short=0xA1B2
I (10322) COORDINATOR: ┌─── GPS Update ──────────────────────────
I (10322) COORDINATOR: │  Fix valid : YES
I (10322) COORDINATOR: │  UTC       : 2024-07-15T08:30:00
I (10322) COORDINATOR: │  Lat / Lon : 22.572646, 88.363895
I (10322) COORDINATOR: │  Altitude  : 5.1 m
I (10322) COORDINATOR: │  Speed     : 0.0 km/h
I (10322) COORDINATOR: │  Course    : 0.0 °  (GPS track)
I (10322) COORDINATOR: │  Heading   : 276.3 °  (compass)
I (10322) COORDINATOR: │  Satellites: 8
I (10322) COORDINATOR: │  HDOP      : 1.20
I (10322) COORDINATOR: └─────────────────────────────────────────
```

> **Note:** Until the GPS module acquires a fix, `fix` will read `NO (waiting)` and the position fields will hold stale/zero values. Give the NEO-7M a clear view of the sky.

---

### GPS Payload Format

The sensor node packs its GPS + compass snapshot into a JSON string and writes it to a **custom Zigbee cluster** (`0xFF00`, attribute `0x0001`, max 200 bytes) on the coordinator. The coordinator parses this payload with `sscanf` in `coordinator.c`.

```json
{"lat":22.572646,"lon":88.363895,"alt":5.1,"spd":0.0,"crs":0.0,"hdg":276.3,"sat":8,"hdop":1.20,"fix":1,"utc":"2024-07-15T08:30:00"}
```

| Field  | Meaning                         | Source            |
|--------|----------------------------------|--------------------|
| `lat`  | Latitude (degrees, +N/-S)        | `$GPRMC` / `$GPGGA` |
| `lon`  | Longitude (degrees, +E/-W)       | `$GPRMC` / `$GPGGA` |
| `alt`  | Altitude (metres)                | `$GPGGA` |
| `spd`  | Speed over ground (km/h)         | `$GPRMC` |
| `crs`  | True course (degrees)            | `$GPRMC` |
| `hdg`  | Magnetic heading (degrees)       | HMC5883L compass |
| `sat`  | Satellites in use                | `$GPGGA` |
| `hdop` | Horizontal dilution of precision | `$GPGGA` |
| `fix`  | 1 = valid fix, 0 = no fix         | `$GPRMC` |
| `utc`  | Timestamp (`YYYY-MM-DDTHH:MM:SS`) | `$GPRMC` / `$GPGGA` |

> **Important:** `CUSTOM_CLUSTER_ID`, `CUSTOM_ATTR_JSON_ID` and `CUSTOM_JSON_MAX_LEN` must match exactly between `coordinator.h` and `end_device.h`, or the coordinator won't be able to parse incoming packets.

---

### Troubleshooting
| Problem                        | Solution                                                        |
| ------------------------------- | ----------------------------------------------------------------|
| Doesn't compile                 | Use ESP-IDF 5.3.2                                                |
| Sensor node won't join          | Erase flash on both boards, verify same channel mask             |
| GPS fields stay at 0 / no fix   | Check antenna placement, get a clear sky view, wait for cold-start fix |
| Heading always 0° or missing    | Check I2C wiring/address of the HMC5883L, verify pull-ups        |
| No serial output on coordinator | Confirm sensor node joined (look for "Device joined"), verify custom cluster IDs match |

---

### Future Improvements
The current implementation serves as a basic Zigbee-based wireless GPS tracking node. Some planned improvements include:

- [ ] Support for multiple sensor nodes reporting to a single coordinator.
- [ ] NMEA checksum validation before parsing.
- [ ] Compass calibration routine (currently uses default gain, no hard/soft-iron calibration).
- [ ] On-board logging of received fixes (SD card / flash).
- [ ] Integration with MQTT and cloud/dashboard platforms through a Zigbee gateway.
- [ ] Real-time position visualization on a map.
- [ ] Battery-powered sensor node with low-power sleep modes.
- [ ] Automatic network rejoin after power loss or communication failure.
- [ ] Over-the-Air (OTA) firmware update support.
- [ ] Encrypted Zigbee communication and enhanced network security.
- [ ] PCB design for a compact and deployable hardware module.

---

### References
- ESP-IDF Documentation
- ESP Zigbee SDK Documentation
- Espressif ESP32-C6 Technical Reference Manual
- u-blox NEO-7M GPS Module Datasheet
- NMEA 0183 Sentence Reference (GPGGA / GPRMC)
- HMC5883L 3-Axis Digital Compass Datasheet

---

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
