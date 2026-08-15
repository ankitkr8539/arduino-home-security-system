# arduino-home-security-system
Automatic home security system using Arduino, PIR motion sensor, and optional ultrasonic intruder detection.
# Automatic Home Security System using Arduino

A simple, automatic home security system built with Arduino, a PIR motion sensor, and (optionally) an ultrasonic distance sensor. When motion or a close object is detected, the system triggers a buzzer alarm and an LED indicator.

This project is designed for beginners and hobbyists who want to learn sensor interfacing, basic embedded logic, and DIY home automation with Arduino.

## Features

- Automatic arming after a short delay on power-up  
- Motion detection using HC-SR501 PIR sensor  
- Optional intruder detection using HC-SR04 ultrasonic sensor  
- Audible alarm (buzzer) and visual indicator (LED)  
- Easy to extend with relay modules, Wi‑Fi, keypad, or RFID  

## Hardware Required

### Minimum setup
- Arduino Uno / Nano / Mega  
- HC-SR501 PIR motion sensor  
- Active or passive buzzer  
- Red LED  
- 220 Ω resistor  
- Jumper wires, breadboard (optional)

### Optional
- HC-SR04 ultrasonic sensor  
- Relay module (to control a real siren or light)  
- ESP8266/ESP32 for Wi‑Fi notifications  
- Keypad or RFID module for arming/disarming  

## Wiring Overview

### PIR sensor (HC-SR501)
- VCC → 5V  
- GND → GND  
- OUT → D2  

### Buzzer
- (+) → D3 (through 220 Ω if passive)  
- (−) → GND  

### LED
- Long leg → 220 Ω → D4  
- Short leg → GND  

### Ultrasonic sensor (HC-SR04) – optional
- VCC → 5V  
- GND → GND  
- TRIG → D8  
- ECHO → D7  

> Note: If your buzzer module has its own driver, you can connect it directly to D3 and GND without an extra resistor.

## Code

Two example sketches are provided in the `src/` folder:

- `src/home_security_pir_only.ino` – PIR + buzzer + LED  
- `src/home_security_pir_ultrasonic.ino` – PIR + ultrasonic + buzzer + LED  

Upload the sketch you need using the Arduino IDE:

1. Open the `.ino` file in Arduino IDE.  
2. Select your board (e.g., **Arduino Uno**) and port.  
3. Click **Upload**.  

## How It Works

1. On power-up, the system counts down for 5 seconds, then arms automatically.  
2. While armed:
   - If the PIR detects motion, the alarm triggers.  
   - If an ultrasonic sensor is connected and an object comes within the configured distance, the alarm also triggers.  
3. The alarm runs for a fixed duration (e.g., 5 seconds), then resets automatically.  

You can monitor events via the Serial Monitor at 9600 baud.

## Customization

In the code, adjust:

- `alarmDuration` – how long the alarm stays ON (in milliseconds)  
- `maxDistCm` – detection distance for the ultrasonic sensor (in cm)  
- Pin numbers if you wire components differently  

Example:
```cpp
const unsigned long alarmDuration = 8000; // 8 seconds
const int maxDistCm = 60;                 // trigger if closer than 60 cm
```

## Future Enhancements

Ideas to extend this project:

- Add a keypad or RFID module to arm/disarm securely  
- Use a relay module to control a real siren, light, or lock  
- Add Wi‑Fi (ESP8266/ESP32) to send phone or Telegram notifications  
- Log intrusion events to an SD card or cloud service  
- Add multiple PIR sensors for different rooms/zones  

## Folder Structure

```text
arduino-home-security-system/
├── README.md
└── src/
    ├── home_security_pir_only.ino
    └── home_security_pir_ultrasonic.ino
```

## License

MIT License – feel free to use, modify, and share.
