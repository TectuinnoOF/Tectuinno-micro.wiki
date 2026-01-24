# Top-level design / Arquitectura del SoC

Este apartado está dedicado a explicar la arquitectura de nuestro microcontrolador desde una perspectiva técnica, mostrando tanto su estructura general como los módulos que lo conforman.

## Diagrama de Bloques

![0](https://github.com/user-attachments/assets/22de655d-2c11-4614-b409-66d87a7550d2)

### Módulos 

- **reg_in**: Permite obtener datos de entrada desde periféricos externos como botones o switches.
- **uart_rx**: Encargado de la recepción de datos mediante comunicación UART.
- **imem**: Memoria de instrucciones, utilizada para almacenar el programa que se desea ejecutar.
- **dmem**: Memoria de datos, destinada a guardar resultados de operaciones e información temporal como variables.
- **riscvsingle**: El núcleo del microcontrolador. Es el procesador RISC-V de un solo ciclo que coordina la ejecución de instrucciones y la interacción con los demás módulos.
- **decod_4_16**: Decodificador que genera las señales de selección adecuadas para activar el periférico correspondiente según la dirección de memoria.
- **SPI**: Módulo de comunicación serial síncrona, utilizado para intercambiar datos con periféricos externos.
- **uart_rx_wtr**: Módulo especializado para habilitar la conexión WiFi del microcontrolador. Permite recibir instrucciones desde la IDE y transmitirlas a través de la red.
- **reg_led rl1**: Controla un display tipo P10, útil para prácticas de visualización.
- **reg_led rl2**: Maneja un semáforo, ideal para ejercicios de control de señales.
- **reg_led rl3**: Controla un motor de corriente directa (DC), fundamental para prácticas de movimiento básico.
- **reg_led rl4**: Encargado de controlar un motor a pasos, permitiendo movimientos precisos.
- **reg_led rl5**: Módulo para el control de un servomotor, común en aplicaciones de robótica.
- **reg_led rl6**: Controla los LEDs integrados en la placa Tang Nano 9K, útiles para pruebas rápidas y visualización de estados.