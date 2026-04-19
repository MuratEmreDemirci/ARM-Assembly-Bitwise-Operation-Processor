# ARM-Assembly-Bitwise-Operation-Processor
ARM Assembly program that processes a 32-bit binary sequence in 2-bit chunks and performs arithmetic operations (addition, subtraction, multiplication) based on bit patterns, storing results in memory using STM32F407VG on Keil uVision.
# ARM Assembly Bitwise Operation Processor

## 📌 Overview

This project implements an ARM Assembly program that processes a 32-bit data word bit-by-bit (2 bits at a time) and performs arithmetic operations depending on the bit pattern.

## ⚙️ Operation Rules

* `00` → Addition (R1 + R2)
* `01` → Subtraction (R1 - R2)
* `10` → Multiplication (R1 * R2)
* `11` → End program

## 🧠 Algorithm

* Data is stored at memory address `0x20000000`
* Program reads 2 bits at a time from LSB
* Executes operation
* Stores result at `0x20001000`
* Increments memory pointer:

  * +4 for add/sub
  * +8 for multiplication

## 📊 Registers Initialization

* R1 = 0x2154
* R2 = Student Number
* R4 = 0x20001000

## 🧪 Tools Used

* Keil uVision
* STM32F407VG
* ARM Assembly

## 📸 Output

Includes:

* Memory window results
* Register values
* Performance Analyzer output

## 🚀 How to Run

1. Open project in Keil
2. Build & Run
3. Check memory & registers
4. Use Performance Analyzer

## 👨‍💻 Author

Student ID: 1316180150
