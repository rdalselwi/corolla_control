<div align="center">

# Ultimate Smart Car Telemetry & Control System

<p align="center">
  <b>A Professional IoT Mobile & Desktop Control System Built for ESP32, Node-RED & Flutter</b>
  <br>
  <b>An Advanced IoT System for Remote Vehicle Control via ESP32, MQTT, and Artificial Intelligence</b>
</p>

<!-- Shields Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/ESP32-Microcontroller-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32">
  <a href="https://github.com/rdalselwi/corolla_control/blob/main/nodered/flows.json" target="_blank">
    <img src="https://img.shields.io/badge/Node--RED-Flows-8F0000?style=for-the-badge&logo=node-red&logoColor=white" alt="Node-RED">
  </a>
  <img src="https://img.shields.io/badge/MQTT-Mosquitto-37474F?style=for-the-badge&logo=eclipse-mosquitto&logoColor=white" alt="Mosquitto">
  <a href="https://thingspeak.mathworks.com/channels/YOUR_CHANNEL_ID" target="_blank">
    <img src="https://img.shields.io/badge/ThingSpeak-Live_Channel-0072C6?style=for-the-badge&logo=thingspeak&logoColor=white" alt="ThingSpeak">
  </a>
  <img src="https://img.shields.io/badge/Postman-API_Testing-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman">
  <img src="https://img.shields.io/badge/Telegram-Bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/WhatsApp-Integration-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  <img src="https://img.shields.io/badge/License-MIT-F39C12?style=for-the-badge" alt="License">
</p>

<p align="center">
  <a href="https://github.com/rdalselwi"><img src="https://img.shields.io/badge/GitHub-rdalselwi-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/raad-al-selwi-23202a421"><img src="https://img.shields.io/badge/LinkedIn-Raad%20Al--Selwi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/r1h_x"><img src="https://img.shields.io/badge/Telegram-@r1h__x-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:r.dalselwi@gmail.com"><img src="https://img.shields.io/badge/Email-r.dalselwi@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

</div>

## System Dashboards & UI

<p align="center">
  <img src="CAR.jpg" alt="Telemetry & Speedometer" width="30%" height="500">
  &nbsp;&nbsp;
  <img src="CAR1.jpg" alt="Car Controls & Lights" width="30%" height="500">
  &nbsp;&nbsp;
  <img src="CAR2.jpg" alt="AI Assistant Chatbot" width="30%" height="500">
</p>
<p align="center">
  <img src="CAR3.jpg" alt="System Settings & Options" width="30%" height="500">
  &nbsp;&nbsp;
  <img src="CAR4.jpg" alt="Security Login & Gateway" width="30%" height="500">
</p>

<p align="center">
  <img src="POST1.jpg" alt="Postman API Testing" width="48%" height="400">
  &nbsp;&nbsp;
  <img src="POST.jpg" alt="Postman API Testing 2" width="48%" height="400">
</p>
<p align="center">
  <img src="THINK.jpg" alt="ThingSpeak Analytics" width="48%" height="400">
  &nbsp;&nbsp;
  <img src="NODE.jpg" alt="Node-RED Flows" width="48%" height="400">
  &nbsp;&nbsp;
  <img src="dashboard.jpg" alt="Node-RED Dashboard" width="48%" height="400">
</p>

---

## About The Project

**Ultimate Smart Car Telemetry & Control System** is an end-to-end IoT ecosystem engineered to bridge a cross-platform application directly with a vehicle (Toyota Corolla) via an **ESP32** microcontroller. The system provides real-time telemetry monitoring and full remote actuation—including remote engine ignition, door and trunk locking mechanisms, exterior/ambient lighting control, and live tracking of vehicle speed, engine RPM, and temperature. It integrates **ThingSpeak** for cloud data logging and analytics, **Postman** for API validation, **Telegram** and **WhatsApp** bots for instant alerts and command execution, and an embedded AI Assistant (**Raad Al-Selwi Smart Assistant**) for interactive voice and text diagnostics over **Mosquitto MQTT** and **Wi-Fi**.

---

## ✨ Key Features

1. **Advanced Security & Authentication Gateway:** Protects vehicle access using a PIN code or biometric fingerprint authentication, wrapped in a sleek, sports-car-inspired login interface.
2. **Live Telemetry Cluster:** Real-time visualization of vehicle speed, engine RPM, coolant temperature, and fuel level rendered in a modern Dark Glassmorphism circular gauge layout.
3. **Full Remote Vehicle Control:** Remote engine start/stop, central door and trunk lock/unlock, and granular control over headlights and dual-tone ambient lighting (red and blue).
4. **Embedded AI Vehicle Assistant:** Built-in conversational assistant capable of reporting live vehicle status, running fault diagnostics, and auditing security states via interactive voice and text.
5. **Cloud Connectivity & Real-Time Analytics (ThingSpeak):** Streams sensor telemetry and vehicle states to ThingSpeak for live graphical plotting and historical data logging.
6. **Messaging Platform Integration (Telegram & WhatsApp):** Dispatches real-time emergency and security alerts while accepting remote control commands through automated bots.
7. **High-Throughput Messaging & API Testing:** Utilizes a Mosquitto MQTT broker for low-latency packet exchange, paired with full endpoint documentation and testing via Postman.

---

## 🛠️ Tech Stack & Architecture

* **Microcontroller:** ESP32 NodeMCU / ESP32-WROOM with integrated Wi-Fi module.
* **Communication Protocol & Broker:** MQTT protocol powered by Mosquitto and HiveMQ brokers, alongside WebSockets for real-time bidirectional streaming.
* **Cloud Analytics Platform:** [ThingSpeak](https://thingspeak.mathworks.com/channels/YOUR_CHANNEL_ID) for graphical telemetry visualization and historical sensor monitoring.
* **API Testing & Validation:** Postman for testing endpoints, payloads, and data workflows.
* **Middleware & Orchestration:** Node-RED Dashboard 2.0 for managing message flows and sensor pipelines ([View flows.json](https://github.com/rdalselwi/corolla_control/blob/main/nodered/flows.json)).
* **Frontend Application (UI/UX):** Built with Flutter featuring a Dark Glassmorphism design language inspired by modern automotive cockpits.
* **Alerting & Bot Integrations:** Interactive Telegram and WhatsApp bots for instant notifications and remote engine status queries.

---

## 📂 Project Directory Structure

The repository contains the core directories and configuration files for the Flutter application, ESP32 firmware, and Node-RED flows:

* `lib/` : Core Dart source code, state management, and UI components for the Flutter application.
* `assets/` : Static resources, icons, fonts, and media assets used by the app.
* `android/`, `ios/`, `windows/`, `linux/`, `macos/`, `web/` : Platform-specific build configurations and native runners.
* `pubspec.yaml` : Flutter package dependencies and asset declarations.
* `esp32/` : Embedded C++/Arduino firmware sketches (`.ino`) for the ESP32 microcontroller.
* `nodered/` : Node-RED flow definitions and dashboard configurations (`flows.json`).

---

## 👨‍💻 Developer & Contact

Architected and developed by **Eng. Raad Fahd Abdo Qaed Al-Selwi (Raad Al-Selwi)**:

* 🐙 GitHub: [@rdalselwi](https://github.com/rdalselwi)
* 💼 LinkedIn: [Raad Al-Selwi](https://www.linkedin.com/in/raad-al-selwi-23202a421)
* ✈️ Telegram: [@r1h_x](https://t.me/r1h_x)
* 📧 Email: [r.dalselwi@gmail.com](mailto:r.dalselwi@gmail.com)

---

## 📄 License & Copyright

All rights reserved © 2026 Eng. Raad Fahd Abdo Qaed Al-Selwi (Raad Al-Selwi).
