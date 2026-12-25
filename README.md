# Ralphy Boy: University Mini Project

**1st Runner-Up, DEXTRON 2024 Fast Line Following Robotic Competition**

Firmware for a fast line-following robot, built as a mini project at the University of Peradeniya. Two sensor arrays let it recognise straight sections and speed up on them, then slow down for curves.

<img src="docs/robot.jpg" alt="The line follower with its two QTR sensor arrays" width="480">

## How it works

The robot compares the line position under its two QTR arrays:

- **Straight:** both arrays agree and the line is near the centre. The robot uses its high speed and a softer set of PID gains, and the LEDs turn green.
- **Curve:** the arrays disagree or the line is off centre. The robot drops to its lower speed and a firmer set of gains, and the LEDs turn red.

| Mode | Base speed (PWM) | Kp | Ki | Kd |
|---|---|---|---|---|
| Straight | 230 | 0.031 | 0.0003 | 0.33 |
| Curve | 138 | 0.038 | 0.0003 | 0.33 |

## Hardware

| Part | Use |
|---|---|
| Arduino Mega 2560 | Main controller |
| 2 × 8-channel QTR sensor arrays | Line position at two points |
| 2 DC motors with encoders | Drive |
| VL53L0X time-of-flight sensor | Hands-free start |
| 2 RGB LEDs and a buzzer | Status |

## Build and upload

Requires [PlatformIO](https://platformio.org). Library dependencies install automatically.

```bash
pio run -t upload
```

Place the robot on the line and switch it on. It turns from side to side to calibrate both arrays, then beeps twice. Hold a hand within 10 cm of the distance sensor to start.

## Repository layout

| Path | Contents |
|---|---|
| `src/main.cpp` | Calibration, mode selection and main loop |
| `lib/SensorPanel` | Line sensor reading |
| `lib/PID` | Controller and both sets of gains |
| `lib/MotorDriver` | Motor output |

## Author

Nimesh Muthunayaka
