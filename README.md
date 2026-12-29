<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="HemoSense PPH Monitor Banner" src="docs/assets/banner-light.svg">
</picture>

<p align="left">
  <img src="https://img.shields.io/badge/Award-1st%20Runner--Up%20SLIoT%202026-1E3A8A?style=flat-square" alt="SLIoT 1st Runner-Up"/>
  <img src="https://img.shields.io/badge/Sensing-2x2%20Copper%20IDCE-0EA5E9?style=flat-square" alt="Capacitive Sensing"/>
  <img src="https://img.shields.io/badge/Edge%20%2B%20ML-ESP32%20%7C%20MQTT%20%7C%20ML-334155?style=flat-square" alt="ESP32 & ML"/>
  <img src="https://img.shields.io/badge/Status-IP%20Protected%20Showcase-475569?style=flat-square" alt="IP Showcase"/>
</p>

> [!NOTE]
> **Intellectual Property & Regulatory Notice:** This repository is a **public system architecture & clinical showcase**. Proprietary ESP32 firmware, PCB schematics, trained machine learning models, and simulated blood-volume calibration datasets are intentionally kept private during ongoing validation and **FDA / CE** compliance preparation.

**HemoSense** is a low-cost, non-invasive real-time monitoring system engineered for early detection of **Postpartum Hemorrhage (PPH)**—translating fluid absorption in a disposable smart pad into quantitative blood-volume estimates and instant caregiver alerts.

---

## Clinical Problem & Value Proposition

- **High Maternal Mortality:** Globally, a mother dies from postpartum hemorrhage every 6 minutes, largely due to delayed recognition in resource-constrained maternity wards.
- **Limitations of Current Care:** Visual blood-loss estimation is notoriously inaccurate, while calibrated drapes and gravimetric weighing lack continuous automated monitoring, cause patient discomfort, or remain cost-prohibitive.
- **HemoSense Solution:** Separates a hygienic, ultra-low-cost **disposable absorbent pad** from a galvanically isolated, reusable **capacitive sensing & IoT processing unit**, delivering continuous quantitative blood-loss tracking and automated clinical escalation.

---

## System Architecture

```mermaid
flowchart LR
    subgraph PATIENT["Patient Bedside (Galvanically Isolated)"]
        PAD["Disposable Absorbent Pad<br/>40 × 40 cm Multi-Layer"]
        IDCE["2 × 2 Copper IDCE<br/>Capacitive Sensor Array<br/>(Waterproof & Sealed)"]
    end

    subgraph EDGE["Reusable Processing Unit"]
        OSC["Capacitance-to-Frequency<br/>Signal Conditioning"]
        MCU["ESP32 Microcontroller<br/>Auto-Calibration & Telemetry"]
        LOCAL["Local Bedside Feedback<br/>OLED + LED + Buzzer"]
    end

    subgraph CLINICAL["ML Analytics & Ward Alerting"]
        ML["ML Volume Estimator<br/>Frequency → Volume (mL)"]
        DASH["Real-Time Ward Dashboard<br/>Patient Thresholds & Trends"]
        SMS["Caregiver Alerts<br/>MQTT + SMS Escalation"]
    end

    PAD -. "Dielectric Shift" .-> IDCE
    IDCE --> OSC
    OSC --> MCU
    MCU --> LOCAL
    MCU -- "Wi-Fi / MQTT" --> ML
    ML --> DASH
    ML --> SMS
```

---

## Key Engineering Highlights

- **Galvanically Isolated Sensing:** A waterproof `2 × 2` Copper Interdigitated Capacitive Electrode (**IDCE**) array sits beneath the disposable pad, ensuring **zero direct electrical contact or leakage current** to the patient.
- **Capacitance-to-Frequency Pipeline:** Converts subtle dielectric changes from fluid absorption into high-resolution frequency shifts (`Hz`), auto-calibrated against each pad's dry baseline to handle unit-to-unit tolerances.
- **Machine Learning Calibration:** Building a proprietary multi-grid laboratory dataset (`0 – 500 mL` controlled pour experiments) correlating raw frequency shifts and normalized ratios (`Current / Baseline`) to reduce non-linear absorption error.
- **Multi-Channel Caregiver Alerts:** Combines bedside visual/audible alarms (OLED display, status LEDs, buzzer) with Wi-Fi **MQTT** telemetry, a central ward-level dashboard, and instant caregiver notifications when patient-specific bleeding thresholds are crossed.

---

## Cost-Optimized Hardware Engineering

Engineered specifically for high-impact deployment in low- and middle-income healthcare settings:

| Module | Prototype Cost (LKR) | Design Notes |
| :--- | :---: | :--- |
| **Disposable Smart Pad (`40 × 40 cm`)** | **Rs. 250** | Multi-layer non-woven fabric, tissue, and absorbent cotton |
| **Reusable Sensing & IoT Unit** | **Rs. 5,000** | `2 × 2` Copper IDCE, `ESP32`, conditioning PCB & sealed enclosure |

---

## Recognition & Roadmap

- **SLIoT Challenge 2026:** Awarded **1st Runner-Up (Open Category)**.
- **IEEE INSL Semi-Finalist:** Presented full technical, clinical, and sustainability roadmap.
- **Active Development:** Expanding proprietary simulated fluid dataset for robust ML generalization, refining custom PCB enclosure ergonomics, and aligning electrical safety documentation toward **IEC 60601 / FDA / CE** pathways.

---

## Contact

For research collaboration, clinical advisory, or technical inquiries: **weerapurawtn9@gmail.com**
