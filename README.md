# 💡 Smart Light Blinking IoT

This is a simple IoT project where you can control a smart light (ON/OFF/BLINK) from a web interface using Flask.

## 🚀 Features
- Control Light ON / OFF
- Blink the Light
- Web Dashboard (HTML + Flask)
- Can be connected with ESP8266 / ESP32 / Raspberry Pi

## 📂 Project Structure
```
Smart-Light-Blinking-IoT/
│── README.md
│── requirements.txt
│── main.py
│── templates/
│    └── index.html
```

## ▶️ Run Locally
1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/Smart-Light-Blinking-IoT.git
   cd Smart-Light-Blinking-IoT
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the app:
   ```bash
   python main.py
   ```

4. Open in browser:
   ```
   http://localhost:5000
   ```

## 🔌 Hardware Integration
- Connect ESP8266 / ESP32 / Raspberry Pi GPIO pin with LED
- Replace the `print()` statements with actual GPIO code
