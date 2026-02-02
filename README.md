# Audio DSP Board Project Submission

This repository contains my submission for the audio DSP board project, created as part of the course [Mixed Signal design] by Phil's lab.

The project goal was to design a **microcontroller-based audio DSP board** for experimenting with audio effects pedals, following the techniques taught in the course.

---

## Design Requirements

- Stereo input and output  
- Microcontroller-based DSP (STM32H743VITx)  
- JTAG programming support  
- No external RAM or USB required  
- ADC inputs for potentiometers to control effect parameters  
- Simple, flexible design intended for experimentation  

---

## Hardware Overview

- **MCU:** STM32H743VITx  
- **Audio Codec:** CS4270  
- **Analog Front/Back Ends:** Op-amp buffering stages  
- **Power Supply:**  
  - 3.3 V (TLV76733QWDR)  
  - 5 V for codec and op-amps (NCP718)  

---

## PCB Layout Notes

- The analog circuitry is isolated from digital sections as much as possible, following course recommendations.  
- The design is intended for learning and experimentation; there is room for optimization and improvement.

---

## Purpose

This project was designed to:

- Experiment with audio effects algorithms  
- Apply practical PCB layout techniques  
- Explore microcontroller-based DSP for music/effects  

Feedback and suggestions for improvement are welcome.

---

dabsa
