# Robotic Hand Using EEG / EMG

This repository archives an undergraduate Cornell ECE robotics project that was later published in *Circuit Cellar* magazine in October 2017 as "Building a Robot Hand" by Michael Haidar, Jason Hwang, and Srikrishnaa Vadivel.

## Overview

The project used forearm biosignal sensing, analog filtering and amplification, microcontroller-side classification, and servo actuation to map human finger motion onto a robotic hand.

Core elements:

- Surface EMG sensing from forearm muscle contractions using silver chloride electrodes
- Analog front-end with instrumentation amplification plus high-pass and low-pass filtering
- Microchip PIC32 firmware for ADC sampling, moving-average filtering, threshold logic, and finger identification
- Servo-driven robotic hand actuation using fishing-line tendon routing
- Human-interface and embedded-systems integration spanning sensing, signal processing, control, and mechatronics

Although this repo follows the requested `robotic-hand-eeg` naming, the published article itself describes the sensing approach as non-invasive surface EMG.

## Publication

- Haidar, M., Hwang, J., and Vadivel, S. (2017). "Building a Robot Hand." *Circuit Cellar*, Issue 327, October 2017.

## Repository Contents

- `Building_robotic_hand_Circuit_Cellar_2017.pdf`: the published article

## Highlights

- Demonstrated non-invasive biosignal-controlled robotic-hand motion
- Combined embedded firmware, analog electronics, and electromechanical actuation in one system
- Used classification logic over filtered sensor channels to identify finger intent
- Showcased early work relevant to robotics, embedded systems, signal processing, and human-machine interfaces
