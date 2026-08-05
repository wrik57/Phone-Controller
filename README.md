# 📱 Phone Sensor Display

A simple web application that displays **live phone sensor data** directly in the browser using JavaScript's Device Motion and Device Orientation APIs.

This project demonstrates how modern smartphones can provide real-time motion and orientation data to web applications without requiring any external libraries.

---

## 🚀 Features

- 📍 Displays live phone orientation:
  - Alpha (Compass Heading)
  - Beta (Left/Right Tilt)
  - Gamma (Forward/Backward Tilt)

- ⚡ Displays real-time acceleration:
  - X-axis
  - Y-axis
  - Z-axis

- 🔒 Requests motion permissions on iOS devices.

- ✅ Detects unsupported browsers.

- 🌐 Works directly in modern mobile browsers using HTTPS.

- 🎨 Simple and responsive interface.

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- Device Orientation API
- Device Motion API

---

## 📸 Preview

*(Add a screenshot here after uploading one.)*

Example:

![App Screenshot](screenshot.png)

---

## 📱 How to Use

1. Open the website on your smartphone.
2. Make sure the website is served over **HTTPS**.
3. Tap **Start Sensors**.
4. Allow Motion & Orientation permissions if prompted.
5. Tilt or move your phone.
6. Watch the sensor values update in real time.

---

## 📊 Data Displayed

### Orientation

| Sensor | Description |
|---------|-------------|
| Alpha | Compass direction (0°–360°) |
| Beta | Left/Right tilt |
| Gamma | Forward/Backward tilt |

### Acceleration

| Axis | Description |
|------|-------------|
| X | Horizontal movement |
| Y | Vertical movement |
| Z | Movement towards or away from the screen |

---

## 💡 Possible Applications

This project can be used as the foundation for:

- Mobile games
- Motion-controlled web apps
- Fitness trackers
- Step detection
- Gesture recognition
- VR/AR experiments
- Robotics control interfaces
- Physics demonstrations
- Educational projects
- Sensor testing tools

---

## 🔒 Privacy

This application **does not collect, store, or transmit any personal data.**

The sensor information is read locally inside your browser and is only displayed on the screen.

No data is sent to any server.

---

## ⚠️ Requirements

- A smartphone with motion sensors.
- A modern browser (Chrome, Safari, Edge, Firefox).
- HTTPS connection (required by browsers).

---

## 📂 Project Structure

```
Phone-Sensor-Display/
│
├── index.html
├── README.md
└── screenshot.png (optional)
```

---

## 🧠 What I Learned

While building this project, I learned:

- How browser sensor APIs work
- Handling runtime permissions
- Reading real-time device sensor data
- Updating the UI dynamically using JavaScript
- Basic error handling for unsupported devices

---

## 🔮 Future Improvements

- Live graphs
- Data logging
- Export sensor data as CSV
- Dark/Light mode
- Calibration feature
- Gyroscope visualization
- Speed estimation
- Motion history

---

## 👨‍💻 Author

**Wrik**

First-year B.Tech CSE (Cyber Security)

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
