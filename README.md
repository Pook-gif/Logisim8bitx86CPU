# Logisim8bitx86CPU

This is a CPU I am designing in Logisim Evolution, and as I continue to expand and work on it, commits should appear in this repository.
I am doing this for fun and primarily to fuel my masochist-like brain with dopamine called learning abstract topics, and I have made a 3 bit CPU before but it is not nearly as impressive to go here.

## Intentions/Goal

- Make an 8 bit CPU and design a ISA for it in [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution)
- Have the CPU execute very basic arithmetic such as 1 + 1


## Caveats

- There is little to no documentation online for CPU design, however, I already know where to begin thankfully because I decided to watch a 2 hour video to help get me started
- This is **not** a fully fledged CPU!!!!!! Feel free to fork this and expand on it in your free time
- This is **not** based on the [x86 architecture](https://en.wikipedia.org/wiki/X86), and as such, it cannot execute x86 instructions.

## Software required

https://github.com/logisim-evolution/logisim-evolution?tab=readme-ov-file#download - Logisim Evolution


##  The ISA
| Operand               | Opcode | Function                                             |
| --------------------- | ------ | ---------------------------------------------------- |
| NOP                   | 0000   | Do nothing                                           |
| LDA A, IMM            | 0001   | Load immediate 8-bit value into register A           |
| LDB B, IMM            | 0010   | Load immediate 8-bit value into register B           |
| ADD                   | 0011   | Add A + B, store result in A                         |
| SUB                   | 0100   | Subtract B from A, store result in A                 |
| AND                   | 0101   | Bitwise AND of A & B, store in A                     |
| OR                    | 0110   | Bitwise OR of A & B, store in A                      |
| XOR                   | 0111   | Bitwise XOR of A & B, store in A                     |
| NOT A                 | 1000   | Bitwise NOT of A, store in A                         |
| STA ADDR              | 1001   | Store value of A into RAM at address ADDR            |
| STB ADDR              | 1010   | Store value of B into RAM at address ADDR            |
| LDA ADDR              | 1011   | Load value from RAM at address ADDR into A           |
| LDB ADDR              | 1100   | Load value from RAM at address ADDR into B           |
| JMP ADDR              | 1101   | Jump to instruction at address ADDR                  |
| JZ ADDR               | 1110   | Jump to ADDR if A == 0                               |
| OUT A                 | 1111   | Output value of register A (e.g., to display or bus) |
