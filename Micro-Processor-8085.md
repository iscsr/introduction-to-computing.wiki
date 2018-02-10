8085 is an 8-bit microprocessor designed by Intel. 
It has the following configuration 

* 16-bit address bus, which can address upto 64KB of Memory
* 8 bit Accumulator: A 
* Six 8-bit registers: BC, DE, HL
* A 16-bit program counter (PC)
* A 16-bit stack pointer (SP)


Reduced Instruction set of 8085

|Instruction|Read it as|Opcode|Function|
|-----------|----------|------|--------|
|ADD A|Add A|87|Add|
|HLT|Halt|76|Halt|
|LDA <Address>|Load Address|3A|Load into Accumulator value stored at Address|
|ADD B|Add B|80|Add A+B => A|
|CMP A|Compare A|BF|Compare A with A|
|CMP B|Compare B|B8|Compare B with A|
|JMP <Label>|Jump to label|C3|Jump to Label|
|MOV A, B|Move B to A|78|Move contents of B => A|
|MOV B,A|Move A to B|47|Move contents of A => B|