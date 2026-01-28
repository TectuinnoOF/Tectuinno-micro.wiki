# Top-level design / Arquitectura del SoC

Este apartado está dedicado a explicar la arquitectura de nuestro microcontrolador desde una perspectiva técnica, mostrando tanto su estructura general como los módulos que lo conforman.

## Diagrama de Bloques

![0](https://github.com/user-attachments/assets/22de655d-2c11-4614-b409-66d87a7550d2)

## Módulos principales

- **`reg_in`**  
  Permite obtener datos de entrada desde periféricos externos, como botones o switches.  
  Proporciona un registro de 32 bits al bus de datos y asegura alta impedancia cuando no está seleccionado.

- **`uart_rx`**  
  Encargado de la recepción de datos mediante comunicación UART.  
  Convierte la señal serial en un byte paralelo y notifica al procesador cuando el dato recibido es válido.

- **`imem`**  
  Memoria de instrucciones utilizada para almacenar el programa que se ejecutará.  
  Puede inicializarse desde archivo y reprogramarse dinámicamente vía UART.

- **`dmem`**  
  Memoria de datos destinada a guardar resultados de operaciones e información temporal, como variables.  
  Comparte espacio con periféricos mapeados en memoria.

- **`riscvsingle`**  
  Núcleo del microcontrolador.  
  Procesador RISC‑V de un solo ciclo que coordina la ejecución de instrucciones y la interacción con los demás módulos.

- **`decod_4_16`**  
  Decodificador de direcciones.  
  Genera las señales de selección adecuadas para activar el periférico correspondiente según la dirección de memoria.

- **`SPI`**  
  Módulo de comunicación serial síncrona.  
  Utilizado para intercambiar datos con periféricos externos, configurable en frecuencia de reloj.

- **`uart_rx_wtr`**  
  Módulo especializado para habilitar la conexión WiFi del microcontrolador.  
  Permite recibir instrucciones desde la IDE y transmitirlas a través de la red.

- **`reg_led rl1`**  
  Controla un display tipo P10, útil para prácticas de visualización.

- **`reg_led rl2`**  
  Especializado para manejar señales como un semáforo, ideal para ejercicios de control de señales.

- **`reg_led rl3`**  
  Controla un motor de corriente directa (DC), fundamental para prácticas de movimiento básico.

- **`reg_led rl4`**  
  Encargado de controlar un motor a pasos, permitiendo movimientos precisos.

- **`reg_led rl5`**  
  Módulo para el control de un servomotor, común en aplicaciones de robótica.

- **`reg_led rl6`**  
  Controla los LEDs integrados en la placa Tang Nano 9K, útiles para pruebas rápidas y visualización de estados.

## Señales de Interconexión

Estas señales son fundamentales para que el procesador pueda comunicarse con las memorias y los periféricos del sistema. Cada una cumple un rol específico dentro del flujo de ejecución:

- **MemWrite**: Señal de control que se activa cuando el procesador necesita realizar una escritura en la memoria de datos.
- **WriteData**: Contiene el valor que el procesador desea almacenar en la memoria de datos.
- **DataAdr**: Indica la dirección de memoria o periférico al que se quiere acceder, funcionando como selector de destino.
 - **ReadData**: Representa la información que el procesador recibe al efectuar una lectura desde la memoria o un periférico.

## Flujo de Ejecución

El flujo de ejecución comienza desde el momento en que el microcontrolador es cargado en la placa.  
Su función principal es **buscar y ejecutar las instrucciones** previamente escritas o enviadas.  
Este proceso se desarrolla en las siguientes etapas:

1. **Búsqueda de la instrucción (Fetch)**  
   - El contador de programa (**PC**) obtiene la dirección de memoria de la instrucción a ejecutar.  
   - La instrucción se carga en el **datapath** para su procesamiento dentro del módulo `riscvsingle`.  


2. **Decodificación (Decode)**  
   - La instrucción pasa al módulo **controller**, también integrado en `riscvsingle`.  
   - El controlador interpreta los campos de la instrucción y activa o desactiva las señales de control que gobiernan los demás módulos.  

3. **Ejecución (Execute)**  
   - Con base en las señales generadas por el controlador, los módulos del sistema trabajan en conjunto.  
   - La **ALU** realiza operaciones aritméticas o lógicas, y los buses de datos permiten la correcta interconexión entre CPU, memorias y periféricos.

4. **Acceso a memoria o periféricos (Mem/Periféricos)**  
   - Según la dirección de memoria utilizada, el sistema puede acceder a la memoria de datos (**dmem**) o a periféricos mapeados.  
   - Ejemplos de periféricos: LEDs, entradas digitales, módulo SPI, módulo UART, entre otros.

5. **Escritura de resultados (Write‑back)**  
   - Los resultados generados por la ALU, la lectura de memoria o el valor de `PC+4` se escriben en el banco de registros.  
   - Este paso asegura que el **PC** avance correctamente y que el procesador continúe con la siguiente instrucción.