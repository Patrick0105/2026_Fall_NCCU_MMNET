# Arduino Parking Sensor Lab

English | [繁體中文](README.zh-TW.md)

Lab material for the Multimedia Networks course at National Chengchi University, Fall 2026. Seven sketches add one part at a time and end in a parking sensor: it measures distance with ultrasound and shows it with LEDs, a digit and a buzzer. The bonus step sends the distance to a phone over Bluetooth.

## Sketches

| Folder | What it does |
|---|---|
| [`01_blink`](01_blink) | Blinks the LED on the board |
| [`02_led`](02_led) | Cycles green, yellow and red LEDs |
| [`03_buzzer`](03_buzzer) | Plays a melody on a passive buzzer from a string of notes |
| [`04_ultrasonic`](04_ultrasonic) | Measures distance with an HC-SR04 and prints it over serial |
| [`05_display`](05_display) | Tests each segment of a seven-segment display, then counts from 0 to 9 |
| [`06_radar`](06_radar) | The parking sensor: all parts together |
| [`07_bonus_bluetooth`](07_bonus_bluetooth) | The parking sensor, also sending every reading to a phone |

## Wiring (Arduino Uno)

The pins are the same in every sketch, so nothing has to be rewired between steps.

| Part | Pins |
|---|---|
| Green, yellow, red LED | A0, A1, A2 |
| Seven-segment display, segments a to g | D2 to D8 |
| Passive buzzer | D9 |
| HC-SR04 | D13 (TRIG), D12 (ECHO) |
| Bluetooth serial module, 9600 baud | D10 (receive), D11 (send) |

## How the parking sensor works

**Distance.** A 10 µs pulse on TRIG starts a measurement and `pulseIn` times the echo. The time in microseconds divided by 58 is the distance in centimeters. If no echo arrives within 30 ms, the reading counts as out of range.

**Filtering.** The output is the median of the last 5 readings. A single missed echo reads as 999 cm, which would pull an average far off but leaves the median unchanged.

**Timing.** The loop compares `millis()` with the time of the last measurement and measures every 60 ms. It never calls `delay()`, so beeping does not hold up measuring. The one wait left is `pulseIn`, at most 30 ms per measurement.

**Feedback.** The digit shows tens of centimeters, or a dash from 100 cm up and when there is no echo.

| Distance | LED | Buzzer |
|---|---|---|
| 50 cm or more | Green | Silent |
| 20 to 49 cm | Yellow | 1 kHz beep every 120 to 600 ms, faster when closer |
| Under 20 cm | Red | 2 kHz beep with every measurement, close to a continuous tone |

## Running it

1. Open the `.ino` file of a folder in the Arduino IDE, select Arduino Uno and upload.
2. In steps 6 and 7, set `COMMON_ANODE` to `true` for a common-anode display. `NEAR` and `FAR` set the two distance limits.
3. For step 7, set the Bluetooth module to 9600 baud and change `NAME` to your group.
4. Distances also appear in the serial monitor at 9600 baud.

The slides (PDF, in Chinese) are password-protected for the class.

## License

Copyright (c) 2026 Patrick. All rights reserved.
