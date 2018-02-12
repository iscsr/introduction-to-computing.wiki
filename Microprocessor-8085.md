8085 is an 8-bit microprocessor designed by Intel. 
It has the following configuration 

* 16-bit address bus, which can address upto 64KB of Memory
* 8 bit Accumulator: A 
* Six 8-bit registers: B,C,D,E,H and L
* A 16-bit program counter (PC)
* A 16-bit stack pointer (SP)


Reduced Instruction set of 8085

|Instruction|#Bytes|Read it as|Opcode|Function|
|-----------|-----------|----------|------|--------|
|ADD A|1|Add A|87|Add|
|HLT|1|Halt|76|Halt|
|ADD B|1|Add B|80|Add A+B => A|
|CMP B|1|Compare B|B8|Compare B with A|
|JMP <Label>|3|Jump to label|C3|Jump to Label|
|MOV A,B|1|Move B to A|78|Move contents of B => A|
|MOV B,A|1|Move A to B|47|Move contents of A => B|
|IN Port|2|Load A with value at Port|DB|Port => A|
|OUT Port|2|Store the value in A at Port|D3|A => Port|    

Fetch-Decode-Execute Cycle:


1. Instruction at address given by PC is loaded in to Instruction Register
1. PC is incremented by 1/2/3 based on length of the instruction , ie. 1 byte. +1, 2 byte = +2, 3 = +3
1. Decode the instruction
1. If this is an indirect addressing or memory operation, load the data in the register.
1. Execute the decoded Instruction.
1. Repeat until you get 76(HLT)
