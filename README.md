# Door Locker Security System (2× ATmega32)

A password-protected door lock built on two ATmega32 microcontrollers that talk over UART. One ECU is the user interface, the other controls the door, the alarm and the password memory. Simulated in Proteus.

## How it works

| ECU | Role | Hardware |
| --- | --- | --- |
| **HMI_ECU** | Takes the password from the keypad and shows menus and status on the LCD | 4×4 keypad, 16×2 LCD |
| **Control_ECU** | Checks the password, stores it in external EEPROM, drives the door motor and alarm | 24C16 EEPROM (I2C), DC motor via L293D (PWM), PIR sensor, buzzer |

1. On first start the user sets a 5-digit password and confirms it; it is saved in the external EEPROM.
2. Main menu: **open door** or **change password**. Both ask for the current password first.
3. Correct password → the motor unlocks the door, holds it open while the PIR sensor sees someone, then locks it again. The LCD shows each step.
4. Three wrong attempts → the system locks for one minute and sounds the buzzer.
5. Between commands the Control ECU waits in idle sleep mode and wakes on the next UART command.
6. A lost or corrupted UART byte is detected; both ECUs stop safely and show a communication error.

## Software structure

Layered drivers written per peripheral (GPIO, UART, TWI/I2C, timers, PWM, sleep mode) with a small application layer and a shared command protocol (`communication.c/.h`) between the two ECUs.

```
HMI_ECU/       LockerHMI.c (application), keypad, lcd, lcddisplay, timer, uart, gpio
Control_ECU/   LockerCRL.c (application), external_eeprom, twi, motor, pwm, pir, buzzer,
               alerttiming, sleepmode, wakeup, timer, uart, gpio
simulation/    Final_Project.pdsprj (Proteus 8)
```

## Tools

Embedded C · AVR-GCC (Eclipse) · Proteus 8 · ATmega32 at 8 MHz

## Credits

Built as the final project of the Microcontroller II course (Edges for Training), 2025. The LCD, keypad, TWI and external EEPROM drivers come from the course material and keep their original author headers; the application logic, communication protocol, timing, sleep/wake-up, motor, PIR and buzzer drivers are my own work.
