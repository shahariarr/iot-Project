# Smart Water Tank Monitor 🌊

A sophisticated IoT water tank monitoring and control system built with ESP32, featuring real-time web interface, automated pump control, and intelligent safety mechanisms.

## � Demo Video

Watch the Smart Water Tank Monitor in action! This video demonstrates the complete system functionality including real-time monitoring, web interface, and automated pump control.

https://github.com/user-attachments/assets/20250816-1723-14.5328032.mp4

*Video shows: Live water level monitoring, responsive web interface, pump control features, and safety mechanisms in operation.*

## �🌟 Features

### 📊 **Monitoring & Visualization**
- **Real-time water level monitoring** using ultrasonic sensor (HC-SR04)
- **Beautiful web interface** with animated tank visualization
- **Live data charts** showing water level trends over time
- **Responsive design** that works on mobile, tablet, and desktop

### 🔄 **Smart Pump Control**
- **Automated pump management** with safety thresholds
- **Manual override** capabilities through web interface
- **Safety lockouts** to prevent pump damage
- **Intelligent filtering** to avoid false triggers

### 📈 **Analytics & History**
- **Usage statistics** tracking total runtime and daily cycles
- **Historical data** storage for trend analysis
- **Performance metrics** and efficiency monitoring
- **Data persistence** using ESP32 preferences

### 🛡️ **Safety Features**
- **Auto-off protection** at 90% tank capacity
- **Manual-on restriction** only when tank is ≤20% full
- **Sensor error detection** and handling
- **Stable reading requirements** before pump control actions

## 🔧 Hardware Requirements

| Component | Specification | Purpose |
|-----------|---------------|---------|
| **ESP32** | Any ESP32 development board | Main controller |
| **HC-SR04** | Ultrasonic distance sensor | Water level measurement |
| **Relay Module** | 5V relay (active-low) | Pump control |
| **Water Pump** | Compatible with relay voltage | Water pumping |
| **Power Supply** | 5V/12V depending on pump | System power |

## 📐 Wiring Diagram

```
ESP32          HC-SR04
Pin 5    ----> TRIG
Pin 18   ----> ECHO
5V       ----> VCC
GND      ----> GND

ESP32          Relay Module
Pin 23   ----> IN (Signal)
5V       ----> VCC
GND      ----> GND

Relay Output   Water Pump
COM      ----> Pump Power +
NO       ----> Power Supply +
```

## ⚙️ Configuration

### 📡 **WiFi Setup**
Update the following constants in the code:
```cpp
const char* WIFI_SSID = "Your_WiFi_Name";
const char* WIFI_PASS = "Your_WiFi_Password";
```

### 📏 **Tank Dimensions**
Adjust tank height based on your setup:
```cpp
#define TANK_HEIGHT_CM 22.86f   // Your tank height in cm
```

### 🎛️ **Control Thresholds**
Customize pump control behavior:
```cpp
#define ON_PERCENT   20.0f      // Manual pump start threshold
#define OFF_PERCENT  90.0f      // Auto pump stop threshold
```

### 🔌 **Pin Configuration**
Modify pins if needed:
```cpp
#define TRIG_PIN   5    // Ultrasonic trigger pin
#define ECHO_PIN   18   // Ultrasonic echo pin
#define RELAY_PIN  23   // Pump relay control pin
```

## 🚀 Installation & Setup

### 1. **Environment Setup**
```bash
# Install Arduino IDE with ESP32 support
# Add ESP32 board package URL to preferences:
# https://dl.espressif.com/dl/package_esp32_index.json
```

### 2. **Library Dependencies**
Install these libraries through Arduino IDE Library Manager:
- `WiFi` (ESP32 core library)
- `WebServer` (ESP32 core library)
- `Preferences` (ESP32 core library)

### 3. **Upload Code**
1. Connect ESP32 to computer via USB
2. Select correct board and port in Arduino IDE
3. Upload the `enhanced_tank_monitor.ino` sketch

### 4. **Hardware Assembly**
1. Connect components according to wiring diagram
2. Mount ultrasonic sensor at top of tank
3. Install pump and relay in appropriate locations
4. Ensure proper power supply connections

## 📱 Web Interface

### 🏠 **Main Dashboard**
Access the system through your web browser:
- **Connected to WiFi**: `http://[ESP32_IP_ADDRESS]`
- **Access Point mode**: `http://192.168.4.1`

### 🎮 **Interface Features**
- **Animated tank visualization** with real water level
- **Live percentage display** with color coding
- **Pump control buttons** with safety restrictions
- **Status messages** for system feedback
- **Real-time charts** showing level trends
- **Statistics panel** with usage analytics

## 🔗 API Endpoints

| Endpoint | Method | Description | Response |
|----------|--------|-------------|----------|
| `/` | GET | Main web interface | HTML page |
| `/data` | GET | Current sensor data | JSON with level, pump status |
| `/pump?cmd=on` | GET | Turn pump on (if safe) | JSON success/error |
| `/pump?cmd=off` | GET | Turn pump off | JSON success/error |
| `/raw` | GET | Raw sensor readings | JSON array of distances |
| `/history` | GET | Historical data points | JSON with timestamps |

### 📊 **Example API Response**
```json
{
  "ok": true,
  "distance_cm": 15.2,
  "water_cm": 7.7,
  "percent": 33.5,
  "pump_on": false,
  "on_threshold": 20.0,
  "off_threshold": 90.0,
  "total_runtime": 45,
  "daily_cycles": 3,
  "message": "Level normal - Monitoring active"
}
```

## 🛠️ Troubleshooting

### 🔧 **Common Issues**

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| **Sensor shows -1** | Wiring, power, or sensor fault | Check connections, replace sensor |
| **Can't connect to WiFi** | Wrong credentials/weak signal | Update SSID/password, check signal |
| **Pump won't start** | Level above 20% threshold | Wait for level to drop or check threshold |
| **Web page won't load** | ESP32 not connected to network | Check serial monitor for IP address |
| **Erratic readings** | Sensor interference/mounting | Improve sensor mounting, add shielding |

### 📡 **Network Troubleshooting**
1. **Check serial monitor** for connection status and IP address
2. **Verify WiFi credentials** are correct in code
3. **Test AP mode** if WiFi connection fails (SSID: "TankMonitor", Password: "12345678")
4. **Check firewall settings** on your computer/router

### 🔍 **Debugging Features**
- **Serial monitor output** shows real-time sensor readings
- **Raw data endpoint** (`/raw`) for sensor diagnostics
- **LED indicators** on ESP32 show system status
- **Error messages** displayed in web interface

## 🔮 Future Enhancements

### 🎯 **Planned Features**
- [ ] **Mobile app** for iOS/Android
- [ ] **SMS/Email notifications** for critical levels
- [ ] **Multiple tank support** with single ESP32
- [ ] **Weather integration** for rain detection
- [ ] **Machine learning** for predictive maintenance
- [ ] **Cloud data logging** and remote access
- [ ] **Energy monitoring** for pump efficiency
- [ ] **Valve control** for multiple water sources

### 🔧 **Technical Improvements**
- [ ] **OTA updates** for remote firmware upgrades
- [ ] **Configuration web portal** for easy setup
- [ ] **Data export** functionality (CSV/JSON)
- [ ] **User authentication** and access control
- [ ] **Backup and restore** for system settings

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests, report bugs, or suggest new features.

### 🎯 **How to Contribute**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

If you encounter any issues or have questions:
1. Check the troubleshooting section above
2. Review the serial monitor output
3. Open an issue on GitHub with detailed information

## 🙏 Acknowledgments

- ESP32 community for excellent documentation
- Arduino ecosystem for making IoT development accessible
- Contributors who help improve this project

---

**Made with ❤️ for smart water management**

*Keep your tanks full and your worries empty!* 🌊✨
