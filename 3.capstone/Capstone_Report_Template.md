# Nand2Tetris-I Capstone Report — Make the Computer Draw a Box

**Name:** ____________________  
**Roll number:** 2501730015  
**Personal number K:** 15  
**Course:** Nand2Tetris-I (ETCCNT301)

## 1. Objective
Build the Hack computer integration and a Python assembler, then write a Hack assembly program that displays a black rectangle while a keyboard key is pressed and clears it when no key is pressed.

## 2. Personalised box dimensions
K = 15. Starting row = 15. Height = 20 rows. Width = 16 × ((15 mod 4) + 1) = 64 pixels. The box begins at the left edge.

## 3. Hardware implementation
The project contains CPU.hdl, Memory.hdl and Computer.hdl. These integration files use standard built-in Hack components for the ALU, registers, PC, RAM, Screen, Keyboard and ROM. Insert actual screenshots of the official test results:
- CPU.tst
- Memory.tst
- ComputerAdd.tst
- ComputerMax.tst
- ComputerRect.tst

## 4. Python assembler
The assembler uses two passes. Pass 1 removes comments and blank lines and records labels at ROM instruction addresses. Pass 2 translates A-instructions and C-instructions into 16-bit machine instructions and assigns new variables RAM addresses starting at 16. Since K mod 3 = 0, the assembler exports labels and variables with their addresses to symbols.txt.

## 5. Box program and result
Box.asm checks the memory-mapped keyboard address. If a key is pressed, it fills four consecutive screen words on each of 20 rows with -1 (all pixels black). If no key is pressed, it writes 0 to those words. Each screen row contains 32 words.

**Insert CPU Emulator screenshot here after running Box.hack.**

## 6. Mistake fixed
Describe one real mistake encountered during testing, how it was identified and how it was corrected. Complete this section after testing; do not invent a result.

## 7. Conclusion
The project combines Hack hardware integration, assembly language, memory-mapped screen and keyboard I/O, and a two-pass Python assembler. Correctness must be confirmed using the official Hardware Simulator tests and CPU Emulator.
