# STM32 GPIO Register Lab

Practical experiments with STM32 GPIO output registers using the
STM32 Nucleo-C031C6 board in Wokwi.

## Experiments

### 1. Output Data Register (ODR)
- Sets PA5 HIGH using ODR.
- Sets the ODR register to zero to make output bits LOW.
- Demonstrates how a full ODR assignment can overwrite other output states.

### 2. Bit Set/Reset Register (BSRR)
- Sets PA5 HIGH using bit 5.
- Resets PA5 using bit 21 (16 + 5).
- Demonstrates atomic pin set/reset operations without overwriting
  unrelated output states.

## Key Concepts
- RCC peripheral clock enable
- GPIO MODER configuration
- ODR output control
- BSRR atomic set/reset operations
- Bit shifting and bit masks

## Hardware and Simulation
- Board: STM32 Nucleo-C031C6
- Simulator: Wokwi

## Wokwi Projects
- ODR: https://wokwi.com/projects/484451834423881729
- BSRR: https://wokwi.com/projects/484452148789102593

## Repository Structure
- `sketch.ino`: BSRR experiment
- `diagram.json`: BSRR simulation configuration
- `Complete ODR experiment/`: ODR experiment files
