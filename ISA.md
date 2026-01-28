# Instrucciones soportadas / ISA subset

## Lista completa de las instrucciones implementadas

| **op**         | **Funct3** | **Funct7** | **Type** | **Instruction**       | **Description**              | **Operation**                                |
|----------------|------------|------------|----------|-----------------------|------------------------------|----------------------------------------------|
| 0000011 (3)    | 010        | -          | I        | `lw rd, imm(rs1)`     | Load Word                    | `rd = [Address]31:0`                         |
| 0100011 (35)   | 010        | -          | S        | `sw rs2, imm(rs1)`    | Store Word                   | `[Address]31:0 = rs2`                        |
| 0110011 (51)   | 000        | 0000000    | R        | `add rd, rs1, rs2`    | add                          | `rd = rs1 + rs2`                             |
| 0110011 (51)   | 000        | 0100000    | R        | `sub rd, rs1, rs2`    | sub                          | `rd = rs1 - rs2`                             |
| 0110011 (51)   | 111        | 0000000    | R        | `and rd, rs1, rs2`    | and                          | `rd = rs1 & rs2`                             |
| 0110011 (51)   | 110        | 0000000    | R        | `or rd, rs1, rs2`     | or                           | `rd = rs1 | rs2`                             |
| 0110011 (51)   | 010        | 0000000    | R        | `slt rd, rs1, rs2`    | set less than                | `rd = (rs1 < rs2)`                           |
| 1100011 (99)   | 000        | -          | B        | `beq rs1, rs2, label` | Branch if =                  | `if (rs1 == rs2) PC = BTA`                   |
| 0010011 (19)   | 000        | -          | I        | `addi rd, rs1, imm`   | add immediate                | `rd = rs1 + SignExt(imm)`                    |
| 0010011 (19)   | 111        | -          | I        | `andi rd, rs1, imm`   | and immediate                | `rd = rs1 & SignExt(imm)`                    |
| 0010011 (19)   | 110        | -          | I        | `ori rd, rs1, imm`    | or immediate                 | `rd = rs1 | SignExt(imm)`                    |
| 0010011 (19)   | 010        | -          | I        | `slti rd, rs1, imm`   | set less than immediate      | `rd = (rs1 < SignExt(imm))`                  |
| 1101111 (111)  | -          | -          | J        | `jal rd, label`       | jump and link                | `PC = JTA, rd = PC + 4`                      |
| 1100111 (103)  | 000        | -          | I        | `jalr rd, rs1, imm`   | jump and link register       | `PC = rs1 + SignExt(imm), rd = PC + 4`       |
| 0110111 (55)   | -          | -          | U        | `lui rd, upimm`       | load upper immediate         | `rd = {upimm, 12’b0}`                        |