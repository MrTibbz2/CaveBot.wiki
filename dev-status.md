# CaveBot Project Roadmap & Progress Tracker

This document outlines the current status and planned work across all major components of the CaveBot project. Each section contains subcomponents, status, and brief notes on completed or pending tasks.

---

## Microcontrollers: RP2040 (Pico)

### Purpose
Collect data from ultrasonic sensors and transmit to the Raspberry Pi.

### Current Status
- [x] Core firmware completed  
- [x] Sensor polling system implemented  
- [x] Serial protocol finalized  
- [ ] DMA/interrupt-driven optimizations (future improvement)

### Subcomponents
| Subcomponent             | Status       | Notes                                 |
|--------------------------|--------------|---------------------------------------|
| Sensor Interface         | Done         | Supports 4-way polling                |
| Serial Communication     | Done         | Clean packet structure implemented    |
| Sensor Timing/Sync       | Done         | Stable timing confirmed               |
| Firmware Build System    | Done         | CMake-based, modular                  |
| Future Optimizations     | To Do        | Consider DMA, power modes             |

---

## Core Controller: Raspberry Pi 4

### Purpose
Acts as central controller: manages communication, processes data, and runs backend services.

### Current Status
- [x] Serial interface to Pico complete  
- [x] Test infrastructure improved  
- [x] FastAPI backend started  
- [ ] Data persistence/logging layer needed  
- [ ] Cave mapping and pathfinding logic planned

### Subcomponents
| Subcomponent             | Status       | Notes                                  |
|--------------------------|--------------|----------------------------------------|
| Serial Interface (Pico)  | Done         | Receives and parses data cleanly       |
| Backend API (FastAPI)    | In Progress  | Connects to UI and simulation backend  |
| Test Scripts (Hardware)  | Done         | CLI tests for Pico and Spike included  |
| Data Logging             | Not Started  | Save sensor logs for review            |
| Pathfinding Engine       | Not Started  | Plan to integrate A* or BFS            |

---

## User Interface: Web Simulation & Mapping UI

### Purpose
Visualizes robot movement and cave structure in a web browser.

### Current Status
- [x] Initial design built in vanilla JavaScript  
- [x] Frontend-backend communication via FastAPI  
- [ ] Live map update and history log view  
- [ ] Sensor value overlays

### Subcomponents
| Subcomponent             | Status       | Notes                                      |
|--------------------------|--------------|--------------------------------------------|
| Web Layout               | Done         | Sidebar and map grid working               |
| Backend Link (API)       | Done         | Uses fetch and JSON                        |
| Simulation Input Overlay | In Progress  | Visual link to bot commands                |
| Mapping Grid + Sensors   | Not Started  | 2D map grid and value heatmap planned      |
| Command Panel            | Not Started  | UI for sending movement instructions       |

---

## Movement Module: Spike Prime (PyBricks)

### Purpose
Controls physical movement of the robot inside the cave environment.

### Current Status
- [x] Major accuracy improvements via IMU  
- [x] Reworked turning and angle correction  
- [ ] PID/gyro tuning automation  
- [ ] Integration with central test framework

### Subcomponents
| Subcomponent             | Status       | Notes                                        |
|--------------------------|--------------|----------------------------------------------|
| IMU Stabilization        | Done         | Turning now highly accurate                  |
| Movement Primitives      | Done         | Forward, turn, strafe, etc.                  |
| Test Runner Integration  | In Progress  | Spike tests triggered from Raspberry Pi      |
| Auto-Correction Tuning   | Not Started  | Adjust PID values automatically              |
| Movement Logging         | Not Started  | Log gyro and drift data for later review     |

---

## Overall Project Summary

| Component         | Completion | Priority | Owner (optional) |
|------------------|-------------|----------|------------------|
| Pico Firmware     | 90%        | High     |                  |
| RPi Backend       | 60%        | High     |                  |
| UI Webapp         | 40%        | High     |                  |
| Spike Movement    | 80%        | High     |                  |

---

## Upcoming Milestones

- [ ] Finalize FastAPI and UI integration  
- [ ] Add live mapping view  
- [ ] Implement log playback system  
- [ ] Automate PID tuning for Spike  
- [ ] Build tools to compare simulation vs real runs

---

## Contribution Guidelines

If you're working on a subcomponent, update its status in this file and include links to:
- Test scripts  
- API or backend specs  
- Hardware schematics (if relevant)

---
