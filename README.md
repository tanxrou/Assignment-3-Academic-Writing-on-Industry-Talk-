<p align="center"><img src="./iot-header.svg" alt="IoT in Action: Connecting Technology to Real-World Solutions" width="100%"></p>

<p align="center">
  <a href="./TIS%20Group%203%20.pdf"><b>📋 Read our report</b></a> •
  <a href="./Reflection%20Assignment%203.pdf"><b>📝 Reflection</b></a>
</p>

<h2>🌱 Can a farm fit indoors?</h2>

<p>This is <b>Group 3's</b> academic report for <b>Assignment 3</b> of Technology and Information System (SECP1513). It is based on <b>Industry Talk 3.0</b> by <b>Mr. Eric Low</b> of AeroGreen Asia Sdn. Bhd., held on 16 December 2026 via Cisco Webex.</p>

<img src="./iot-section-talk.svg" alt="Understanding the Talk" width="100%">

<p>The talk showed how IoT and AI work together, using <b>AeroPod</b>, a smart farming project that addresses food security and limited farming space. It also covered the engineering behind it: calibration, connectivity, security, reliability and cost.</p>

<img src="./iot-section-concepts.svg" alt="Key IoT Concepts" width="100%">

<p align="center"><img src="./iot-pipeline.svg" alt="Sensors to ESP32 to Wi-Fi to server to app" width="100%"></p>

<table width="100%">
  <tr><th align="left">Component</th><th align="left">Job</th></tr>
  <tr><td>🌡️ Sensors</td><td>Collect temperature, humidity, water level and pH readings</td></tr>
  <tr><td>🧠 Microcontrollers</td><td>Read sensors and control hardware, for example the ESP32</td></tr>
  <tr><td>📡 Connectivity</td><td>Moves data between devices, for example over Wi-Fi</td></tr>
  <tr><td>🗄️ Servers</td><td>Receive, process and store data</td></tr>
  <tr><td>📱 Applications</td><td>Let people monitor and interact with the system</td></tr>
</table>

<img src="./iot-section-aeropod.svg" alt="Real-World Application: AeroPod" width="100%">

<p>AeroPod is a compact vertical unit for growing food indoors. AI suggests adjustments, and safety checks come before any device acts.</p>

```mermaid
flowchart LR
    A[Sensors] --> B[ESP32] -->|Wi-Fi| C[Backend server] --> D[(PostgreSQL)]
    D --> E[AI recommendation] --> F{Safety check}
    F -->|passed| G[Pumps, fans, LEDs]
```

<img src="./iot-section-learning.svg" alt="What We Learned" width="100%">

<details>
  <summary><b>🧹 Real data is messy</b></summary>
  <p>Readings are saved to the project's own database every 2 minutes. Impossible values, such as pH 15 or future timestamps, are filtered out.</p>
</details>
<details>
  <summary><b>👥 Design for the viewer</b></summary>
  <p>Lab staff and restaurant visitors get separate screens.</p>
</details>
<details>
  <summary><b>🔐 Class security habits matter</b></summary>
  <p>Keep secrets in a local file, use HTTPS, encrypt tokens, rate-limit the read-only API and block unsafe HTML.</p>
</details>

<h2><br>🧑‍🌾 The Grow Team</h2>

<p>Cheryl Goh Sek Qing • Tee Zhe Ming • Ulil Munjiat Binti Harun • Tan Xin Rou • Drmosh.Husam Qasem Ahmed</p>

<p align="center"><img src="./iot-footer.svg" alt="Sense. Connect. Grow." width="100%"></p>

<footer>
    <p align="center">&copy; 2026 Tan Xin Rou. All rights reserved.</p>
</footer>
