# WIDS User Guide

## 📌 Getting Started
1. **Installation**:
   ```bash
   pip install -r requirements.txt
   ```

2. **First Run**:
   ```bash
   python main.py
   ```

## 🖥️ Interface Overview
![Main Interface](https://raw.githubusercontent.com/your-username/WIDS/main/screenshots/interface.png)

| Component       | Function                          |
|-----------------|-----------------------------------|
| Scan Button     | Starts network device discovery   |
| Device List     | Shows all connected devices       |
| Block Button    | Blocks selected MAC address       |

![Interface 1](https://raw.githubusercontent.com/luckyhunt/WIDS/screenshots/interface 1.png)

## 🔍 Scanning Modes
- **Quick Scan**: Fast device discovery (5 sec)
- **Deep Scan**: Full port analysis (2-5 min)

## ⚙️ Configuration
Edit `config.json`:
```json
{
  "scan_interval": 30,
  "alerts": true
}
```