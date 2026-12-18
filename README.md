# Servo motor tester

A standalone board for checking servo movement without writing firmware or connecting a development board. Turning the potentiometer changes the control pulse width and lets the operator observe the servo response.

![Servo motor tester PCB visualization](https://saleem-shahzad.vercel.app/uploads/1779342054132-screenshot-2026-05-21-103409-248c32e6.jpg)

## How the board works

| Section | Function |
| --- | --- |
| NE555 timer | Generates the repeating control pulses. |
| Potentiometer and timing network | Vary pulse width to adjust the commanded position. |
| Servo header | Provides the interface to the servo under test. |
| Input terminal and LED | Connect power and indicate when the board is energized. |

## PCB design

I used KiCad to arrange the through-hole parts on a compact board. The layout keeps the adjustment knob and servo connection accessible during repeated bench tests. The design workflow included electrical and design rule checks and a 3D layout review.

---

**Saleem Shahzad** · [Project gallery](https://saleem-shahzad.vercel.app/projects/2) · [Discuss a project](https://saleem-shahzad.vercel.app/#contact)
