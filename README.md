# Tivoli CAN Toolkit & P-CAN Database

This repository contains tools and a database for **SsangYong Tivoli (2016 model) P-CAN (Powertrain)** reversing.

Created as a research project to reverse engineer vehicle networks and build custom monitoring dashboards.

## 🛠 Features

### 1. 📊 P-CAN Dashboard (`dashboard/`)
A real-time CLI dashboard that displays critical vehicle data.
*   **Engine:** RPM, Accelerator Position
*   **Chassis:** Vehicle Speed, Steering Angle, Brake Pressure
*   **Status:** Gear Position, Parking Brake, Door Open, Seatbelt
*   **Advanced:** Cruise Control State, Coolant Temperature

### 2. 🔍 Analysis Tools (`analysis/`)
A unified tool (`universal_finder.py`) for discovering hidden signals.
*   **Raw Monitor:** Dump CAN traffic in real-time.
*   **State Finder:** Detect changes when you open a door or turn on a light. (Diff comparison)
*   **Warm-up Finder:** Track slowly increasing values (e.g. Engine Temp).

### 3. 💾 CAN Database (`tivoli_pcan_db.json`)
A structured JSON file documenting all discovered signals.
*   Ideal for importing into other software or building GUI apps.

---

## 🚀 Getting Started

### Prerequisites
*   **Hardware:** Waveshare USB-CAN-FD Adapter (or compatible ControlCAN.dll device)
*   **OS:** Windows 10/11
*   **Python:** 3.8+

### Installation
1.  Clone the repository:
    ```bash
    git clone https://github.com/t3nderex/Tivoli-CAN-Toolkit.git
    cd Tivoli-CAN-Toolkit
    ```

2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3.  (Optional) Check drivers in `drivers/` folder if connection fails.

### Usage

**Run Dashboard:**
```bash
python dashboard/dashboard_main.py
```

**Run Analysis Tool:**
```bash
python analysis/universal_finder.py
```

---

## 🛡 Disclaimer
*   **Use responsibly.** Only use on vehicles you own or have permission to test.
*   The author is not responsible for any damage caused by misuse of these tools.
*   This project is for educational and research purposes only.

## 📄 License
This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

### Author
**Hyeonseok (t3nderex)**
*   GitHub: [t3nderex](https://github.com/t3nderex)


- **Hardware**: USB-CAN Analyzer (VCI_USBCAN2 compatible).
- **Driver**: `ControlCANFD.dll` (included in root).
- **Python**: Python 3.x with `ctypes`, `matplotlib`, `tkinter`.
