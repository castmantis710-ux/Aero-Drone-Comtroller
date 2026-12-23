# AERO Drone Controller

Standalone React + TypeScript controller. It connects to an ESP32 using WebSocket. There is no demo or simulation mode.

## Run
Requires Node.js 18+.
```bash
npm install
npm run dev
```
Build with `npm run build`.

## Connect
Enter the WebSocket address configured in your ESP32 firmware, for example `ws://192.168.4.1/ws`, then press Connect. Phone and ESP32 must have network connectivity.

## Protocol sent
```json
{"type":"control","throttle":0.0,"yaw":0.0,"pitch":0.0,"roll":0.0}
{"type":"arm"}
{"type":"disarm"}
```
Throttle is 0..1; yaw, pitch and roll are -1..1. Control packets are sent at 10 Hz while a joystick is touched; neutral input is sent on release. The app sends neutral and disarm when disconnecting.

Telemetry JSON may be sent by firmware, for example:
```json
{"type":"telemetry","battery":3.85,"roll":1.2,"pitch":-0.8,"yaw":0,"armed":false}
```

## Hardware safety
This is a real command interface, not a flight controller. ESP32 firmware must independently implement stabilization, motor mixing, arming checks, signal-loss timeout, throttle cut and battery protection. Firmware must confirm armed state in telemetry; the app's button state is not proof of physical arming. Bench-test without propellers installed until the system is verified.
