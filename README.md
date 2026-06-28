import RPi.GPIO as GPIO
import time

# GPIO Mode
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)

# Passive Buzzer Pin
BUZZER = 18

# Button Pins
buttons = {
    5: 262,    # Sa (C4)
    6: 294,    # Ri (D4)
    13: 330,   # Ga (E4)
    19: 349,   # Ma (F4)
    26: 392,   # Pa (G4)
    16: 440,   # Da (A4)
    20: 494,   # Ni (B4)
    21: 523    # Sa (C5)
}

# Setup button pins
for pin in buttons:
    GPIO.setup(pin, GPIO.IN, pull_up_down=GPIO.PUD_UP)

# Setup buzzer
GPIO.setup(BUZZER, GPIO.OUT)
buzzer = GPIO.PWM(BUZZER, 262)
buzzer.start(0)

print("Music Box Ready...")

try:
    while True:
        pressed = False

        for pin, freq in buttons.items():
            if GPIO.input(pin) == GPIO.LOW:
                buzzer.ChangeFrequency(freq)
                buzzer.ChangeDutyCycle(50)
                pressed = True
                break

        if not pressed:
            buzzer.ChangeDutyCycle(0)

        time.sleep(0.02)

except KeyboardInterrupt:
    buzzer.stop()
    GPIO.cleanup()
    # standalone-music-box
    # Standalone Raspberry Pi Music Box

## Overview
This project implements a standalone digital music box using Raspberry Pi. The system generates the musical notes Sa, Ri, Ga, Ma, Pa, Da, Ni, and Sa using GPIO-connected push buttons and a passive buzzer.

## Features

- Eight musical notes
- Push button interface
- Passive buzzer output
- Python implementation
- GPIO based hardware control

## Hardware

- Raspberry Pi 4 Model B
- Passive Buzzer
- 8 Push Buttons
- Breadboard
- Jumper Wires

## Software

- Raspberry Pi OS
- Python 3
- RPi.GPIO

## Circuit

GPIO18 → Passive Buzzer

GPIO5 → Sa

GPIO6 → Ri

GPIO13 → Ga

GPIO19 → Ma

GPIO26 → Pa

GPIO16 → Da

GPIO20 → Ni

GPIO21 → Higher Sa

Each button is connected between GPIO and GND.

## Running

```bash
pip3 install -r requirements.txt

python3 music_box.py
