# Simulator for the Malyx instruction set architecture

This ISA is loosely inspired by [projects](https://www.cc.gatech.edu/~rama/CS2200-External/projects/p2/LC-2200-32.html) from a class I used to TA around 2003 at Georgia Tech, CS-2200, and the MIPS ISA.  The simulator and processor designs and implementations however are original and are not based on the projects.

## Register File

| Number | Name | Description | Callee Saved? |
| ----: | ---- | --- | :---------: |
| 0 | `$zero` | always zero (by hardware) | :x: |
| 1 | `$at` | assembler temporary | :x: |
| 2 | `$v0` | return value | :x: |
| 3 | `$t0` | temporary value | :x: |
| 4 | `$t1` | temporary value | :x: |
| 5 | `$t2` | temporary value | :x: |
| 6 | `$t3` | temporary value | :x: |
| 7 | `$t4` | temporary value | :x: |
| 8 | `$s0` | saved value | :heavy_check_mark: |
| 9 | `$s1` | saved value | :heavy_check_mark: |
| 10 | `$s2` | saved value | :heavy_check_mark: |
| 11 | `$s3` | saved value | :heavy_check_mark: |
| 12 | `$sp` | stack pointer | :heavy_check_mark: |
| 13 | `$fp` | frame pointer | :heavy_check_mark: |
| 14 | `$ra` | return address | :heavy_check_mark: |
| 15 | `$k0` | reserved for interrupts | :x: |

## Instruction Formats

All instructions are 32-bits in length.  The opcode is always the first 5 bits.

### R-type

```
0         1         2         3
01234567890123456789012345678901
--------------------------------
OOOOOAAAABBBB000000000000000DDDD
```
O: Op-code\
A: Register Operand A\
B: Register Operand B\
D: Destination Register

### I-type

```
0         1         2         3
01234567890123456789012345678901
--------------------------------
OOOOOAAAABBBBIIIIIIIIIIIIIIIIIII
```

O: Op-code\
A: Register Operand A\
B: Register Operand B\
I: Immediate value, maximum 19-bits

### J-type

```
0         1         2         3
01234567890123456789012345678901
--------------------------------
OOOOOIIIIIIIIIIIIIIIIIIIIIIIIIII
```

O: Op-code\
I: Immediate value, maximum 27-bits

## Instruction Set Reference

| Mnemonic | Type | Opcode | Description | Example |
| -------- | ---- | ------ | ----------- | ------- |
| `add` | R-type | `00000` | Add register values (signed) | `add $s0, $t0, $t1` |
| `addi` | I-type | `01000` | Add register value and immediate value (signed) | `addi $s0, $t0, 15` |
| `lw` | I-type | `01001` | Load register value in memory at address in register + immediate offset | `lw $t0, 0x11($fp)` |
| `sw` | I-type | `01010` | Store word in memory at address in register + immediate offset in register | `sw $t0, 0x11($fp)` |
| `beq` | I-type | `01011` | Compare register values, if equal branch to PC + 1 + immediate offset | `beq $a0, $t1, foo` |
| `jal` | J-type | `10000` | Store PC + 1 in $ra, jump to address | `jal bar` |
| `jr` | R-type | `00001` | Jump to address in register | `jr $ra` |
| `or` | R-type | `00010` | Bitwise OR register values | `or $s0, $t0, $t1` |
| `and` | R-type | `00011` | Bitwise AND register values | `and $s0, $t0, $t1` |
| `slt` | R-type | `00100` | Set to 1 if less than | `slt $at, $t0, $t1` |
| `slti` | I-type | `01100` | Set to 1 if register value less than immediate value | `slti $at, $t0, 15` |
