# AirMouse Using ESP32

Control your computer cursor by moving your hand in the air — no surface needed!

## 🔧 Components Used
- ESP32
- MPU6050 (gyroscope + accelerometer)
- 2x Push Buttons (left click / right click)
- Jumper wires & breadboard

## ⚙️ How It Works
1. MPU6050 detects hand tilt/movement
2. ESP32 reads the sensor data and converts it to X/Y cursor movement
3. Data is sent to the computer via Bluetooth/USB (HID protocol)
4. Push buttons act as left and right mouse clicks

## 🛠️ Libraries Used
- `MPU6050` library
- `BleMouse` / `Mouse.h` library

## 📹 Demo
[▶ Watch Demo Video](https://drive.google.com/file/d/1STQyfgy15oy0whqk8Hel7w0fDptXVDnf/view?usp=drivesdk)

## 🚀 How to Use
1. Upload the code to ESP32 using Arduino IDE
2. Pair ESP32 with your computer via Bluetooth
3. Power the circuit and move your hand to control the cursor

