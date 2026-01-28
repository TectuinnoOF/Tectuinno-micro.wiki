## Lista completa de las instrucciones implementadas

| **op (código)** | **Funct3** | **Funct7** | **Tipo** | **Instrucción**      | **Descripción**             | **Operación**                          |
|-----------------|------------|------------|----------|----------------------|-----------------------------|----------------------------------------|
| 0000011 (3)     | 010        | -          | I        | `lw rd, imm(rs1)`    | Cargar palabra desde memoria| `rd = [Address]31:0`                   |
| 0100011 (35)    | 010        | -          | S        | `sw rs2, imm(rs1)`   | Guardar palabra en memoria  | `[Address]31:0 = rs2`                  |
| 0110011 (51)    | 000        | 0000000    | R        | `add rd, rs1, rs2`   | Suma                        | `rd = rs1 + rs2`                       |
| 0110011 (51)    | 000        | 0100000    | R        | `sub rd, rs1, rs2`   | Resta                       | `rd = rs1 - rs2`                       |
| 0110011 (51)    | 111        | 0000000    | R        | `and rd, rs1, rs2`   | AND lógico                  | `rd = rs1 & rs2`                       |
| 0110011 (51)    | 110        | 0000000    | R        | `or rd, rs1, rs2`    | OR lógico                   | `rd = rs1 | rs2`                       |
| 0110011 (51)    | 010        | 0000000    | R        | `slt rd, rs1, rs2`   | Menor que (set less than)   | `rd = (rs1 < rs2)`                     |
| 1100011 (99)    | 000        | -          | B        | `beq rs1, rs2, label`| Salto condicional si igual| |`if (rs1 == rs2) PC = BTA`              |
| 0010011 (19)    | 000        | -          | I        | `addi rd, rs1, imm`  | Suma inmediata              | `rd = rs1 + SignExt(imm)`              |
| 0010011 (19)    | 111        | -          | I        | `andi rd, rs1, imm`  | AND inmediato               | `rd = rs1 & SignExt(imm)`              |
| 0010011 (19)    | 110        | -          | I        | `ori rd, rs1, imm`   | OR inmediato                | `rd = rs1 | SignExt(imm)`              |
| 0010011 (19)    | 010        | -          | I        | `slti rd, rs1, imm`  | Menor que inmediato         | `rd = (rs1 < SignExt(imm))`            |
| 1101111 (111)   | -          | -          | J        | `jal rd, label`      | Salto y enlace              | `PC = JTA, rd = PC + 4`                |
| 1100111 (103)   | 000        | -          | I        | `jalr rd, rs1, imm`  | Salto y enlace a registro   | `PC = rs1 + SignExt(imm), rd = PC + 4` |
| 0110111 (55)    | -          | -          | U        | `lui rd, upimm`      | Cargar inmediato superior   | `rd = {upimm, 12’b0}`                  |