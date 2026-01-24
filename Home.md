
# Tectuinno‑micro (Monociclo v5)

![FPGA](https://img.shields.io/badge/FPGA-Gowin%20GW1NR--9C-blue)  
![License](https://img.shields.io/badge/License-GPLv3-green)  
![Latest Release](https://img.shields.io/github/v/release/TectuinnoOF/Tectuinno-micro?display_name=tag)

## Descripción
**Tectuinno‑micro** es un microcontrolador **RISC‑V monociclo** implementado en **SystemVerilog** y orientado a **aprendizaje, investigación y prototipado** sobre FPGA **Sipeed Tang Nano 9K**. Expone periféricos mapeados en memoria (GPIO/LEDs, entradas, SPI, UART, DMEM) y un subconjunto práctico de instrucciones base RISC‑V para programación en ensamblador.

### Objetivos
- Ofrecer un **core RISC‑V comprensible** (monociclo) para cursos y pruebas de laboratorio.  
- Proveer un **mapa de periféricos claro** y ejemplos mínimos en ensamblador.  
- Facilitar **programación por IDE** (Gowin EDA) o **CLI** (`programmer_cli`).  
- Integrarse con **Tectuinno‑IDE** para editar/guardar `.asm` y flujos de programación.

## Estado actual
- **Versión**: v5 (monociclo).  
- **Target**: **Tang Nano 9K** (GW1NR‑9C).  
- **Toolchain**: Gowin EDA (Standard/Education), programador JTAG/USB y `programmer_cli`.  
- **Periféricos**: `reg_led rl1` (p10[3:0]), `SPI spi_0` (status/shift/freq), `dmem dmem` (RAM de datos), `reg_in reg_lec1` (port_in[7:0]),
                   `uart_rx ur0` (UART RX), `reg_led rl2` (semaforo[2:0]), `reg_led rl3` (m_cd[1:0]), `reg_led rl4` (m_pasos[2:0]), 
                   `reg_led rl5` (m_servo), `reg_led rl6` (fpga_leds [4:0]).
- **Licencia**: GPLv3.

## Enlaces rápidos
- **Releases**: https://github.com/TectuinnoOF/Tectuinno-micro/releases  
- **README del proyecto**: https://github.com/TectuinnoOF/Tectuinno-micro  
- **IDE Tectuinno** (edición `.asm` y programación): https://github.com/TectuinnoOF/Tectuinno-IDE  
- **Sipeed – Tang Nano 9K (Wiki)**: https://wiki.sipeed.com/hardware/en/tang/Tang-Nano-9K/Nano-9K.html  
- **Sipeed – Guía de instalación del IDE (Gowin EDA)**: https://wiki.sipeed.com/hardware/en/tang/Tang-Nano-Doc/install-the-ide.html  
- **Gowin – Descarga de GOWIN® EDA**: https://www.gowinsemi.com/en/support/download_eda/  

> Consejo: si tu red bloquea descubrimiento automático, usa programación por **USB/JTAG** desde Gowin IDE o ejecuta `programmer_cli` apuntando directamente al cable.

## ¿Para quién es?
- **Estudiantes y docentes** que buscan un core RISC‑V didáctico y reproducible.  
- **Ingenieros** que requieren una base clara para extender periféricos o experimentar con ISA.  
- **Entusiastas** que inician en FPGA con un flujo documentado y ejemplos mínimos.

## ¿Cómo empezar?
1. Visita **Getting‑Started** para instalación y programación (GUI/CLI).  
2. Revisa **Memory‑and‑Peripherals** para el mapeo de direcciones.  
3. Ejecuta los **Examples** en ensamblador (LEDs, switches, SPI/UART).  

---
> Esta página es una visión general. La configuración detallada del IDE, mapeo de I/O, subconjunto ISA y ejemplos están en las secciones de la wiki.