# STM32L476RG: 7-Segment Display (Bare-Metal)

This project demonstrates how to interface a **common-anode 7-segment LED display** with an **STM32L476RG** microcontroller using **bare-metal programming** (without HAL or CMSIS).

## 🚀 Features
- Displays digits 0–9 sequentially
- Direct register-level GPIO configuration
- Manual delay loop (no timers)
- Simple lookup table (`segLUT[]`) for segment patterns

## 🛠 Hardware Used
- STM32L476RG Nucleo Board
- 7-Segment LED Display (Common Anode)
- Resistors (~220Ω for each segment)
- Breadboard and jumper wires

## 🧠 Key Concepts
- GPIO Clock enabling via `RCC->AHB2ENR`
- GPIOB pin mode setting (MODER register)
- Segment pattern logic via output data register (`ODR`)
- Bitwise operations for setting/clearing pins
