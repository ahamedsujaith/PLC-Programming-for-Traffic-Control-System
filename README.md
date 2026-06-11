# 🚗 PLC-Based Smart Car Parking Control System

> A PLC-based Smart Car Parking Control System integrated with a Road Traffic Light System — developed as a group assignment for the **Industrial Control Systems** module at the **University of Kelaniya**.

---

## 📌 Project Overview

This system automates vehicle entry and exit operations while monitoring parking occupancy and enforcing a maximum parking capacity. It was programmed using a **Xinje XC1-24R-E PLC** and **XCP Pro** software with Ladder Logic.

---

## 🎯 Project Objectives

- Automate vehicle entry and exit operations
- Monitor parking occupancy in real time
- Prevent vehicle entry when the parking area reaches maximum capacity
- Integrate parking access control with a traffic light system
- Apply industrial automation concepts including PLC programming, wiring, testing, and troubleshooting

---

## ⚙️ System Features

### 🔵 Vehicle Entry Control
- Detects vehicle arrival at the entrance
- Opens the entry gate automatically
- Closes the gate after vehicle passage
- Updates the parking count

### 🔵 Vehicle Exit Control
- Detects vehicles approaching the exit
- Opens the exit gate automatically
- Closes the gate after the vehicle exits
- Updates the parking count

### 🔵 Parking Capacity Management
- Maximum parking capacity set to **10 vehicles**
- Prevents additional entries when parking is full
- Supports parking availability indication

### 🔵 Traffic Light Integration
- Vehicle entry is allowed only when the traffic light is **green**
- Entry gate remains closed during **red-light** conditions, even when spaces are available

---

## 🛠️ Hardware & Software

| Category | Details |
|----------|---------|
| **PLC** | Xinje XC1-24R-E |
| **Programming Software** | XCP Pro |
| **Input Simulation** | Push Buttons (simulating vehicle detection sensors) |
| **Outputs** | Entry Gate, Exit Gate, Traffic Light Indicators, Parking Status Indicators |
| **Additional Components** | LEDs, Power Supply, Wiring Components, Prototype Structure |

> 💡 Push buttons were used to simulate vehicle detection sensors to reduce prototype cost while maintaining full functionality.

---

## 🗂️ Input / Output Mapping

| PLC Address | Function |
|-------------|----------|
| `I0` | Entry Vehicle Detection |
| `I1` | Entry Vehicle Confirmation |
| `I2` | Exit Vehicle Detection |
| `I3` | Exit Vehicle Confirmation |
| `Q0` | Entry Gate Control |
| `Q1` | Exit Gate Control |

---

## 🔄 System Operation

### Vehicle Entry Sequence
1. Vehicle arrival simulated via Push Button **I0**
2. PLC checks:
   - Parking capacity is available
   - Traffic light is **green**
3. Entry gate (**Q0**) opens
4. Vehicle passage simulated via Push Button **I1**
5. Entry gate closes
6. Vehicle counter **increments by one**

### Vehicle Exit Sequence
1. Vehicle arrival at exit simulated via Push Button **I2**
2. Exit gate (**Q1**) opens
3. Vehicle passage simulated via Push Button **I3**
4. Exit gate closes
5. Vehicle counter **decrements by one**

### Full Parking Condition
- Maximum capacity limited to **10 vehicles**
- When counter reaches 10, entry gate remains **locked**
- Additional vehicles cannot enter until a vehicle exits

### Traffic Light Control

| Signal | Status |
|--------|--------|
| 🟢 Green | Entry **Allowed** |
| 🔴 Red | Entry **Not Allowed** |

---

## 💻 PLC Programming

The control system was developed using **Ladder Logic** in XCP Pro.

**Implemented Concepts:**
- Sequential Control Logic
- Up/Down Counters
- Interlocking Conditions
- Traffic Light Integration
- Gate Automation
- Occupancy Monitoring
- Input Debouncing
- Safety Logic

---

## 🏗️ Prototype Development

A physical prototype was designed and constructed to demonstrate the complete parking automation process.

**Prototype Components:**
- Entry Gate Mechanism
- Exit Gate Mechanism
- Traffic Light Simulation
- Push Button Sensor Simulation
- PLC Control Panel
- Parking Management Logic

---

## ✅ Testing & Validation

The system was tested under the following conditions:

- [x] Vehicle Entry Operation
- [x] Vehicle Exit Operation
- [x] Full Parking Condition
- [x] Traffic Light Restrictions
- [x] Counter Accuracy
- [x] Gate Opening and Closing Sequences
- [x] Input and Output Verification

**All functional requirements were successfully achieved.**

---

## 👤 My Contribution

- Designed and developed the complete PLC ladder logic
- Implemented vehicle counting and parking capacity control logic
- Created gate automation and traffic light interlocking logic
- Configured PLC input/output mapping
- Participated in prototype fabrication and wiring
- Implemented push-button-based sensor simulation for cost-efficient testing
- Conducted system testing, debugging, and validation
- Assisted in final project demonstration and presentation

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- PLC Programming & Ladder Logic Development
- Industrial Automation & Control System Design
- Industrial Wiring & Troubleshooting
- Team-Based Engineering Projects
- Cost-Effective Prototype Development

---

## 📷 Project Gallery

> Project photographs are available on my [LinkedIn profile](https://www.linkedin.com/in/ahamed-sujaith/).  
> PLC ladder logic screenshots and documentation are included in this repository.

---

## 👨‍💻 Author

**Mansoor Ahamed Sujaith**  
Undergraduate — Industrial Automation & Robotics  
University of Kelaniya, Sri Lanka  
[LinkedIn](https://www.linkedin.com/in/ahamed-sujaith/) • ahamedsujaithofficial@gmail.com
