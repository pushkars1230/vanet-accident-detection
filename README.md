# VANET-Based Accident Detection System with Severity Classification

A simulation-based vehicular network project that detects vehicle accidents in real time and broadcasts emergency alerts to nearby vehicles and infrastructure using IEEE 802.11p.

Built with **OMNeT++ 6.3.0**, **Veins 5.3.1**, and **SUMO** on WSL2 Ubuntu 22.04.

---

## 📌 Overview

Road accidents often go unreported for critical minutes, leading to secondary collisions and delayed emergency response. This project simulates a VANET (Vehicular Ad-hoc Network) where:

- A stopped vehicle is automatically detected as an accident
- The accident is classified as **MINOR** or **MAJOR** based on severity
- A Warning Safety Message (WSM) is broadcast via IEEE 802.11p to all nearby vehicles and RSUs
- Zero packet loss and sub-millisecond propagation delay is achieved in simulation

---

## 🛠️ Tools & Technologies

| Tool | Version | Purpose |
|------|---------|---------|
| OMNeT++ | 6.3.0 | Network event simulation |
| Veins | 5.3.1 | VANET framework (bridges OMNeT++ + SUMO) |
| SUMO | 1.x | Vehicle traffic simulation |
| IEEE 802.11p | — | Wireless V2V/V2I communication |
| TraCI | — | Interface between SUMO and OMNeT++ |
| WSL2 + Ubuntu | 22.04 | Linux environment on Windows 11 |
| C++ | — | Application layer logic |

---

## 🏗️ System Architecture

```
SUMO (vehicle movement)
        │
        │  TraCI (speed/position updates)
        ▼
   Veins Framework
        │
        ▼
OMNeT++ (network simulation)
        │
        ├── TraCIDemo11p (app layer)
        │       ├── handlePositionUpdate()  ← accident detection
        │       └── onWSM()                 ← alert reception
        │
        └── IEEE 802.11p (MAC + PHY layer)
                └── WSM broadcast → nearby vehicles + RSU
```

---

## ⚙️ How It Works

### Accident Detection
- `handlePositionUpdate()` fires every simulation timestep
- If vehicle speed drops **below 1 m/s for more than 10 seconds** → accident detected

### Severity Classification
- **MINOR** — short duration stoppage
- **MAJOR** — prolonged stoppage beyond threshold duration

### Alert Broadcasting
- A WSM (Wave Short Message) is generated with severity field
- Broadcast over **CCH (Control Channel)** using IEEE 802.11p
- All vehicles and RSUs within range receive the alert via `onWSM()`

---

## 📁 Modified Files

```
veins/src/veins/modules/application/traci/
├── TraCIDemo11p.cc         ← accident detection + severity logic
├── TraCIDemo11p.h
└── TraCIDemo11pMessage.msg ← added severity field to WSM

examples/veins/
└── omnetpp.ini             ← simulation config (nodes, timing, recording)
```

---

## 📊 Simulation Results

| Parameter | Value |
|-----------|-------|
| Scenario | RSUExampleScenario |
| Vehicle nodes | 11 |
| RSUs | 1 |
| Accident detected at | 41 seconds |
| Severity level | MINOR |
| Alert propagation delay | ~0.000243 seconds |
| Packet loss | 0 |
| Nodes receiving alert | 10 vehicles + 1 RSU |

---

## 🚀 Setup & Run

### Prerequisites
- Windows 11 with WSL2 enabled
- Ubuntu 22.04 in WSL2
- OMNeT++ 6.3.0 installed
- Veins 5.3.1 source
- SUMO installed in WSL2

### Steps

```bash
# 1. Start SUMO TraCI server
cd veins/examples/veins
python3 sumo-launchd.py -vv

# 2. In another terminal, open OMNeT++ IDE
omnetpp

# 3. Import Veins project into workspace
# File → Import → Existing Projects

# 4. Build the project
# Project → Build All

# 5. Run simulation
# Select RSUExampleScenario in omnetpp.ini → Run
```

> **Note:** Set `LIBGL_ALWAYS_SOFTWARE=1` if you face display issues in WSL2:
> ```bash
> export LIBGL_ALWAYS_SOFTWARE=1
> ```

---

## ⚠️ Limitations

- Single-hop alert — vehicles beyond radio range (~300m) don't receive warnings
- Speed-only detection — can give false positives at traffic signals
- Ideal simulation environment — real-world interference not modeled

---

## 🔭 Future Scope

- Multi-hop alert propagation for extended range
- GPS coordinates embedded in alert messages
- ML-based accident prediction
- Integration with emergency services (V2I)
- C-V2X (5G-based) as alternative to 802.11p
- IoT and smart city integration



## 📚 References

- Sommer, C., German, R., Dressler, F. — Bidirectionally Coupled Network and Road Traffic Simulation for Improved IVC Analysis
- [Veins Framework](http://veins.car2x.org/)
- [OMNeT++ Documentation](https://omnetpp.org/)
- [SUMO Traffic Simulator](https://eclipse.dev/sumo/)
- IEEE 802.11p Standard for Wireless Access in Vehicular Environments
