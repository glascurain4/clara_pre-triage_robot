# C.L.A.R.A. Pre-Triage Robot

**C.L.A.R.A.** (*Clasificación Lógica y Automatizada de Riesgo y Atención*) is a small mobile robot that does a first, non-invasive pre-triage in a hospital waiting room. The patient types their basic data on a tablet, the robot measures heart rate, SpO₂, body temperature and weight, asks a short symptom survey, and gives each patient a priority level that the medical staff can see on a live dashboard.

Built for the Advanced Embedded Systems Design course (*Diseño de sistemas embebidos avanzados*) in the Robotics and Digital Systems Engineering program at Tecnológico de Monterrey, Campus Querétaro (Aug–Dec 2025), and presented at Expo Ingenierías. The project follows UN Sustainable Development Goal 3, Good Health and Well-being.

<p align="center">
  <img src="docs/img/demo.gif" alt="CLARA on the table next to the tablet kiosk showing a result QR code" height="420">
  <img src="docs/img/robot.jpg" alt="The finished CLARA robot" height="420">
</p>

## What the robot does

- **Patient intake.** The kiosk web app asks for name, age and height.
- **Vital signs.** An ESP32 reads heart rate and SpO₂ (MAX30102), contactless body temperature (MLX90614) and weight from a Xiaomi Mi Body Scale over Bluetooth Low Energy.
- **Symptom survey.** Yes/no questions about red-flag symptoms, such as shortness of breath at rest or strong chest pain.
- **Priority level.** Vitals and answers are combined into a score and a severity level from *not critical* to *high*.
- **QR result.** Each patient gets an ID and a QR code that opens their result on any device.
- **Staff dashboard.** A live table of every patient, updated over WebSockets.
- **Mobile base.** Two-wheel drive controlled over MQTT, with an ultrasonic sensor that stops the robot, backs it up and turns it away from walls and obstacles.

| Symptom survey | Result with QR code | Node-RED sensor dashboard |
|---|---|---|
| ![Survey question with yes and no buttons](docs/img/ui_survey.jpg) | ![Result page with severity and QR code](docs/img/ui_result.jpg) | ![Node-RED dashboard with gauges for the vital signs](docs/img/nodered_dashboard.jpg) |

## System architecture

```
 Sensors                    ESP32                     Node-RED                     Web app
 MAX30102  ─┐                                                                      kiosk_ws.html
 MLX90614  ─┼─ I²C ──>  read, filter,   ──MQTT──>  bridge, store results  <─WS──>  dashboard_ws.html
 HC-SR04   ─┤           publish JSON              by ID, serve /pretriage/:id      share.html (QR)
 Mi Scale  ── BLE ──>   motor control   <──MQTT──  car control dashboard
 L298N + 2 DC motors <─ PWM
```

- **ESP32** (`firmware/clara_esp32`): reads every sensor, filters the signals and publishes one JSON message every 2 s. It also drives the motors from MQTT commands and runs the obstacle avoidance.
- **Node-RED** (`node-red/`): bridges MQTT and the web app over a WebSocket at `/ws/pretriage`, keeps each result in flow context under its share ID and serves it at `GET /pretriage/:id`. It also hosts a sensor dashboard and a manual car control panel.
- **Web app** (`webapp/`): plain HTML and JavaScript. The kiosk runs the survey and the scoring, the dashboard lists patients for the staff, and the share page shows one result from its QR link.

In our setup Node-RED ran on a Raspberry Pi, which also ran a local voice assistant (wake word "Clara", Gemma on Ollama, Kokoro TTS). The voice assistant code is not part of this repository.

### MQTT topics

| Topic | Direction | Content |
|---|---|---|
| `esp32/health` | ESP32 → Node-RED | Combined JSON: HR, SpO₂, ambient and object temperature, weight |
| `esp32/health/hr`, `/spo2`, `/ta`, `/to` | ESP32 → Node-RED | Individual readings |
| `esp32/scale/weight_kg` | ESP32 → Node-RED | Weight from the BLE scale |
| `car/cmd` | Node-RED → ESP32 | `F`, `B`, `L`, `R`, `S`, `SPD:0-255` |
| `car/speed` | Node-RED → ESP32 | `SPD:0-255` from the speed slider (see limitations) |
| `car/state` | ESP32 → Node-RED | Car state, including obstacle avoidance |
| `pretriage/submit` | Node-RED ↔ Node-RED | Finished pre-triage result |
| `pretriage/alerts` | Node-RED → staff | Results flagged as critical |

## How it works

### Signal processing on the ESP32

- **Heart rate and SpO₂.** The firmware first checks that a finger is on the sensor from the mean and spread of the IR signal. It then takes 100 samples at 25 Hz and runs Maxim's algorithm. The result goes through an exponential moving average (α = 0.20) that rejects jumps larger than 30 BPM or 4 %. The final heart rate is 70 % peak-detected BPM and 30 % filtered algorithm BPM, and both values get a calibration offset found against an Apple Watch.
- **Temperature.** The MLX90614 object temperature gets a +2.5 °C offset, found against a clinical thermometer.
- **Weight.** The firmware scans BLE advertisements from the Mi Body Scale, decodes the weight and only publishes it if it is between 30 and 90 kg and less than 8 s old.

### Obstacle avoidance

A small state machine runs on every loop and has priority over remote commands. If the ultrasonic sensor reads less than 6 cm, the robot blocks MQTT commands, backs up for 600 ms, turns right for 700 ms and then returns control.

### Triage score

The kiosk adds points for each vital sign and each "yes" answer. Some answers and readings, such as very low SpO₂ or a temperature of 40 °C or more, set an emergency flag that sends the patient straight to *high*.

| Severity | Condition |
|---|---|
| High | Emergency flag, or score ≥ 13 |
| Medium | Score ≥ 9 |
| Low | Score ≥ 5 |
| Not critical | Score < 5 |

The thresholds and points are in `computeSeverity()` and `scoreVitals()` in `webapp/kiosk_ws.html`. They were set by the team for the prototype and are not clinically validated.

## Hardware

| Part | Use |
|---|---|
| ESP32 DevKit | Sensors, BLE, MQTT, motor control |
| MAX30102 (MH-ET LIVE) | Heart rate and SpO₂ |
| MLX90614 (GY-906) | Contactless temperature |
| HC-SR04 | Obstacle detection |
| Xiaomi Mi Body Scale | Weight over BLE |
| L298N + 2 DC gear motors | Two-wheel drive base |
| Raspberry Pi | Node-RED server and voice assistant |
| Tablet | Kiosk for the patient |

The body is 3D printed. We modeled it in 3D Builder and sliced it in Ultimaker Cura. The STL files are in `hardware/3d-models/`.

<p align="center">
  <img src="docs/img/wiring.jpg" alt="Wiring diagram of the ESP32, HC-SR04, temperature and pulse sensors, L298N and the two DC motors" width="75%">
</p>
<p align="center">
  <img src="docs/img/cad_body.jpg" alt="3D model of the robot body" height="300">
</p>

ESP32 pins: L298N `ENA 18, IN1 27, IN2 26, ENB 19, IN3 17, IN4 16`, HC-SR04 `TRIG 4, ECHO 5`, I²C `SDA 21, SCL 22`.

## Running it

### Requirements

- An MQTT broker. The code uses the public `broker.hivemq.com` on port 1883; for anything beyond a demo use your own (Mosquitto on the Raspberry Pi works).
- Node-RED on a PC or Raspberry Pi, with `node-red-dashboard`.
- Arduino IDE or PlatformIO with the ESP32 core and these libraries: PubSubClient, Adafruit MLX90614, SparkFun MAX3010x, ESP32 BLE Arduino.

### 1. ESP32 firmware

Open `firmware/clara_esp32/clara_esp32.ino` and set your network and broker:

```cpp
const char* WIFI_SSID   = "YOUR_WIFI_SSID";
const char* WIFI_PASS   = "YOUR_WIFI_PASSWORD";
const char* MQTT_SERVER = "broker.hivemq.com";
const int   MQTT_PORT   = 1883;
```

Upload it and check the serial monitor (115200 baud) for the Wi-Fi and MQTT connection.

### 2. Node-RED

Import the three flows from `node-red/`, point their MQTT broker node to the same broker as the ESP32, and deploy.

| Flow | What it does |
|---|---|
| `pretriage_bridge.json` | WebSocket ⇄ MQTT bridge, stores results and serves `/pretriage/:id` |
| `sensor_dashboard.json` | Gauges and charts of the live vital signs |
| `car_control.json` | Buttons and a speed slider to drive the robot |

**Pre-triage bridge.** The kiosk sends each finished result over the WebSocket. Node-RED validates it, stores it by ID, publishes it on `pretriage/submit` and, if the severity is medium or high, on `pretriage/alerts`. Results coming back on `pretriage/submit` are broadcast to the staff dashboard, and `GET /pretriage/:id` returns one stored result for the QR page.

<p align="center">
  <img src="docs/img/nodered_bridge.jpg" alt="Node-RED pre-triage bridge flow: WebSocket in, validate, store by ID, MQTT submit and alerts, WebSocket broadcast and the HTTP endpoint" width="85%">
</p>

**Sensor dashboard.** Takes the combined JSON and the individual topics from the ESP32 and feeds the gauges, a chart with the four series, a WebSocket output and the car state.

<p align="center">
  <img src="docs/img/nodered_flow.jpg" alt="Node-RED sensor dashboard flow: MQTT inputs from the ESP32 parsed into gauges, a chart, a WebSocket output and the car state" width="85%">
</p>

**Car control.** Four direction buttons publish on `car/cmd`, a slider converts 0–100 % into `SPD:0-255`, and the car state is shown as text.

<p align="center">
  <img src="docs/img/nodered_car.jpg" alt="Node-RED car control flow: forward, backwards, right and left buttons, a speed slider and the car state" width="65%">
</p>

### 3. Web app

In `webapp/kiosk_ws.html` and `webapp/dashboard_ws.html`, replace `NODE_RED_IP` with the IP of the machine running Node-RED:

```js
const WS_URL = "ws://NODE_RED_IP:1880/ws/pretriage";
```

Serve the `webapp/` folder from Node-RED (for example with `httpStatic` in `settings.js`) and open:

```
http://NODE_RED_IP:1880/kiosk_ws.html        # patient kiosk
http://NODE_RED_IP:1880/dashboard_ws.html    # staff dashboard
http://NODE_RED_IP:1880/share.html?id=<ID>   # single result, opened from the QR code
```

## Results

We validated each module against a reference device. All numbers are from our test report.

| Module | Reference | Result |
|---|---|---|
| MLX90614 temperature | Clinical digital thermometer | Within ±0.2 °C in 6 of 7 readings. One reading near an external heat source was off by 4.9 °C. |
| MAX30102 heart rate and SpO₂ | Apple Watch | After calibration, within 1 BPM and 1–2 % SpO₂ in the valid readings. No finger gives −1 as expected. |
| BLE scale | Calibrated scale | Valid weights published correctly. Out-of-range (< 30 or > 90 kg) and stale (> 8 s) readings published as −1. |
| Obstacle avoidance | — | Triggers below 6 cm, backs up 600 ms and turns 700 ms, ignoring remote commands until it finishes. |

The robot ran the full flow at Expo Ingenierías: intake, measurements, survey, score, QR code and the live staff dashboard.

## Limitations and future work

- **Public broker.** The demo sends patient data through a public MQTT broker without TLS. A real deployment needs a private broker with authentication and encryption, and the data should stay on the local network.
- **Storage.** Results live in Node-RED flow context, so they are lost when Node-RED restarts. A small database would keep the history.
- **Calibration.** The temperature and pulse-oximeter offsets were found with a few readings in one room. They need more data and testing on more people before anyone relies on them.
- **Scoring.** The triage thresholds are a prototype, not a clinical protocol.
- **Weight range.** The 30–90 kg filter rejects valid weights outside that range.
- **Navigation.** The base only drives on manual commands and avoids obstacles. It does not navigate to patients on its own.
- **Speed slider.** The car control flow publishes speed on `car/speed`, but the firmware only subscribes to `car/cmd`, where it also accepts `SPD:0-255`. Pointing the slider's MQTT node to `car/cmd` would connect them.
- **IP addresses** are hardcoded in the web app and must match the Node-RED machine.

## Repository structure

```
clara_pre-triage_robot/
├── firmware/
│   └── clara_esp32/clara_esp32.ino   # sensors, filtering, BLE scale, MQTT, motors, obstacle avoidance
├── node-red/
│   ├── pretriage_bridge.json         # WebSocket ⇄ MQTT bridge and result API
│   ├── sensor_dashboard.json         # live vital sign dashboard
│   └── car_control.json              # manual car control
├── webapp/
│   ├── kiosk_ws.html                 # patient kiosk: intake, measurements, survey, scoring, QR
│   ├── dashboard_ws.html             # staff dashboard
│   ├── share.html                    # single result page opened from the QR code
│   └── qrcode.min.js
├── hardware/3d-models/               # STL files of the printed body
├── archive/                          # older car firmware, Wi-Fi tests and local web app versions
└── docs/img/                         # pictures used in this README
```

## Team

<p align="center">
  <img src="docs/img/expo_team.jpg" alt="The team with CLARA and the project poster at Expo Ingenierías" width="80%">
</p>

- Gabriel Lascurain
- Arturo Urías Jiménez
- Socorro Alejandra Montelongo Loredo
- Fernando García Padilla

Robotics and Digital Systems Engineering, Tecnológico de Monterrey, Campus Querétaro. Thanks to our professor Josué González García for his guidance.

The code was first published in Fernando's repository, [FerGP85/RobotPretriaje](https://github.com/FerGP85/RobotPretriaje).
