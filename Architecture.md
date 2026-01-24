# Top-level design / Arquitectura del SoC

Este apartado está dedicado a explicar la arquitectura de nuestro microcontrolador desde una perspectiva técnica, mostrando tanto su estructura general como los módulos que lo conforman.

## Diagrama de Bloques

![0](https://github.com/user-attachments/assets/22de655d-2c11-4614-b409-66d87a7550d2)

### Módulos principales

### reg_in

El módulo **reg_in** recibe como entradas las señales de `clk`(reloj), `cs` (chip select), que indica si este periférico está siendo seleccionado, y un `data_in` de 8 bits. Su salida es `data_reg`, un registro de 32 bits.

Dentro del módulo se utiliza un bloque combinacional `always_comb`, ya que su funcionamiento no depende directamente del reloj. La lógica es sencilla:

- Si cs = 0 (activo bajo), el contenido de `data_in` se transfiere a `data_reg`.

- Si cs = 1, la salida `data_reg` se coloca en alta impedancia (z), desconectándose del bus para evitar conflictos con otros periféricos.

El propósito de este módulo es habilitar el uso de periféricos de entrada, como botones o switches, permitiendo que sus estados puedan ser leídos por el procesador a través del bus de datos.

### uart_rx

El módulo **`uart_rx`** implementa la recepción de datos mediante el protocolo **UART**, transformando la señal serial que entra por el pin `rx_pin` en un byte paralelo que puede ser leído por el procesador.

#### Parámetros principales
- `CLK_FRE = 27` → frecuencia del reloj del sistema en MHz.  
- `BAUD_RATE = 9600` → velocidad de transmisión en baudios.  

Con estos parámetros se calcula el número de ciclos de reloj que dura cada bit:  CYCLE = CLK_FRE * 1,000,000 / BAUD_RATE

Esto permite sincronizar la recepción con la duración exacta de cada bit UART.

#### Señales de entrada
- `clk`: reloj del sistema.  
- `rst_n`: reset asíncrono, activo en bajo.  
- `rx_data_ready`: indica si el dato recibido ya fue procesado.  
- `rx_pin`: línea serial de entrada.  
- `addr[1:0]`: selecciona qué registro interno se quiere leer.  

#### Señales de salida
- `datarec[7:0]`: dato recibido o información de estado, según el valor de `addr`.  
- `rx_data_valid`: indica si el byte recibido es válido y está listo para usarse.  


#### Multiplexor de salida (always_comb)
El bloque combinacional decide qué información se entrega en `datarec` según `addr`:
- `00`: entrega el contenido de `rx_data` (último byte recibido).  
- `01`: entrega un byte donde los 7 bits superiores son ceros y el bit menos significativo indica validez (`rx_data_valid`).  
- `10` y `11`: reservados para transmisión, salida en alta impedancia (`z`).  
- Si `rx_data_ready = 1`, la salida también se coloca en alta impedancia.  

#### Máquina de estados (FSM)
El módulo utiliza una FSM para recibir un byte completo siguiendo el protocolo UART:

- **S_IDLE (reposo)**  
  RX está en alto (1). Espera el inicio de transmisión.  
  **Transición:** cuando se detecta un flanco descendente (`rx_negedge`).

- **S_START (bit de inicio)**  
  Confirma el start bit y espera un período de baudio.  
  **Transición:** al finalizar el tiempo del bit.

- **S_REC_BYTE (recepción de datos)**  
  Se reciben los 8 bits de datos.  
  Cada bit se muestrea en la mitad del período y se guarda en `rx_bits[0..7]`.  
  **Transición:** después de recibir el bit número 7.

- **S_STOP (bit de parada)**  
  Verifica que RX regrese a 1.  
  Espera medio período como seguridad.  
  **Transición:** al finalizar el stop bit.

- **S_DATA (dato listo)**  
  El byte recibido se copia a `rx_data`.  
  Se activa `rx_data_valid = 1`.  
  El procesador sabe que el dato está disponible.  
  **Transición:** cuando el CPU lee el dato, vuelve a **IDLE**.

### Señales internas
- `rx_data`: almacena el último byte recibido.  
- `rx_bits[7:0]`: almacenamiento temporal de los bits conforme llegan.  
- `rx_d0`, `rx_d1`: registros de retardo para estabilizar la señal RX.  
- `rx_negedge = rx_d1 && ~rx_d0`: detecta el flanco descendente en RX (inicio de transmisión).  
- `cycle_cnt`: contador de ciclos para medir la duración de cada bit.  
- `bit_cnt`: contador de bits recibidos (0 a 7).  
- `state`, `next_state`: controlan el estado actual y el siguiente de la FSM.  
- `busy`: indica si el módulo está ocupado recibiendo datos.  

### imem

El módulo **`imem`** implementa la **memoria de instrucciones** del procesador RISC-V.  
Su función principal es almacenar el programa que se ejecutará y permitir su **reprogramación vía UART**, cargando instrucciones byte a byte en la RAM interna.

#### Señales principales
- **Entradas:**
  - `a [31:0]`: dirección de instrucción solicitada por el procesador.  
  - `clk`: reloj del sistema.  
  - `reset`: señal de reinicio.  
  - `w_uart`: habilitación de escritura desde UART.  
  - `dat_uart [7:0]`: dato recibido por UART (un byte).  

- **Salidas:**
  - `rd [31:0]`: instrucción leída desde la memoria.  
  - `res_pc`: señal que controla el reinicio del **Program Counter (PC)**.  

#### Memoria interna
- Se define una **RAM de 256 palabras de 32 bits**:  
  logic [31:0] RAM[255:0];

- Inicialmente se carga con el archivo  mediante:
 $readmemh("riscvtest.txt", RAM);

 - La lectura es alineada a palabra:
  assign rd = RAM[a[31:2]];

#### Escritura vía UART

El módulo permite reprogramar la memoria escribiendo **byte a byte** en las posiciones de RAM:

- **a_uart**: contador que indica la posición actual de escritura.  
- Según los dos bits menos significativos (`a_uart[1:0]`), el byte recibido (`dat_uart`) se coloca en:  
  - `00`: bits [7:0]  
  - `01`: bits [15:8]  
  - `10`: bits [23:16]  
  - `11`: bits [31:24]  

De esta forma, cada instrucción de **32 bits** se reconstruye a partir de cuatro bytes recibidos por UART.

#### Máquina de estados (FSM)

El módulo utiliza una **FSM** para controlar la recepción y carga de instrucciones:

- **s0 (estado inicial)**  
  - `res_pc = 1` → el PC no se reinicia.  
  - Espera la llegada de datos UART (`w_uart = 1`).  
  - **Transición:** pasa a **s1** cuando llega un dato.  

- **s1 (contador de 1 segundo)**  
  - Incrementa `cnt_1seg` hasta ≈ 27 millones de ciclos (≈ 1 segundo).  
  - Durante este tiempo sigue recibiendo datos UART.  
  - **Al finalizar:** `res_pc = 0` (reset del PC) y transición a **s2**.  

- **s2 (reset detectado)**  
  - Estado de transición para asegurar que el CPU detecte el reset.  
  - Pasa inmediatamente a **s3**.  

- **s3 (estabilización)**  
  - Contador de ≈ 2.7 millones de ciclos (≈ 0.1 segundos).  
  - Permite estabilizar el sistema antes de volver a **s0**.  
  - **Transición:** regresa a **s0** y queda listo para recibir nuevos datos.  

### Señales de Interconexión

Estas señales son fundamentales para que el procesador pueda comunicarse con las memorias y los periféricos del sistema. Cada una cumple un rol específico dentro del flujo de ejecución:

- **MemWrite**: Señal de control que se activa cuando el procesador necesita realizar una escritura en la memoria de datos.
- **WriteData**: Contiene el valor que el procesador desea almacenar en la memoria de datos.
- **DataAdr**: Indica la dirección de memoria o periférico al que se quiere acceder, funcionando como selector de destino.
 - **ReadData**: Representa la información que el procesador recibe al efectuar una lectura desde la memoria o un periférico.