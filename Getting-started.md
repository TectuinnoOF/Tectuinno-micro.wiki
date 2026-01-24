# Getting started — Instalación rápida

Esta guía te lleva desde la instalación de herramientas hasta la primera programación de la **Tang Nano 9K (GW1NR‑9C)** con el microcontrolador **Tectuinno‑micro (v5, monociclo)**. Incluye verificación y resolución de problemas frecuentes.

---

## Requisitos (hardware y software)

**Hardware**
- Placa **Sipeed Tang Nano 9K** (GW1NR‑9C) y cable USB‑C/USB.
- (Opcional) Analizador lógico / USB‑UART para depuración.

**Software**
- **GOWIN® EDA / IDE** (Programmer incluido). Versiones habituales: *Education* o *Standard*.
- **Programmer CLI** (instalado junto con GOWIN; binarios en `.../Programmer/bin/`).
- Controladores USB/JTAG instalados (Windows) o reglas `udev` correctas (Linux).
- Repositorios:
  - **Tectuinno‑micro** (este proyecto).
  - **Tectuinno‑IDE** (edición `.asm` y flujos de programación desde el IDE, opcional).

> Nota: Según la revisión de la placa/IDE, la edición *Education* puede funcionar de inmediato. En entornos con JTAG CH552 algunas guías recomiendan *Standard* con licencia. Si una edición falla, prueba la otra.

---

## Instalación

### Windows (recomendado para empezar)
1. Descarga e instala **GOWIN® EDA**. Marca la casilla del **Programmer** y permite instalar los **drivers**.
2. Reinicia el sistema si el instalador lo solicita.
3. Conecta la **Tang Nano 9K** por USB y verifica que el sistema la detecta (Administrador de dispositivos: sin símbolos de error).

### Linux (Ubuntu/Debian derivados)
1. Instala **GOWIN® EDA**. Ubica el directorio del programador, por ejemplo: `/opt/gowin/Programmer/bin/`.
2. **Reglas udev**: copia el archivo de reglas del programador a `/etc/udev/rules.d/` (p. ej., `50-programmer_usb.rules`) y recarga reglas:
   ```bash
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
3. Asegúrate de pertenecer a los grupos adecuados (según reglas/drivers):
   ```bash
   sudo usermod -aG plugdev,dialout $USER
   # cierra sesión y vuelve a entrar
   ```
4. Si el programador necesita descargar/cargar módulos FTDI, añade permiso `sudoers` sin contraseña para `modprobe` (según guía del programador):
   ```bash
   sudo visudo /etc/sudoers.d/gowin_fpga_designer
   # Contenido (ejemplo):
   TUUSUARIO ALL=(root) NOPASSWD: /usr/sbin/modprobe
   ```
5. Verifica detección básica:
   ```bash
   lsusb
   dmesg | tail -n 50
   ```

### Uso con Wine (recomendado)
> Preferimos **Wine** para correr **GOWIN® EDA** y el **Programmer (GUI/CLI)**, evitando instalar la versión Linux. Aun así, por temas de acceso USB, si el cable no es detectado desde Wine, puedes programar con la **CLI nativa** como plan B.

**Preparación del prefix (64‑bit)**
```bash
sudo apt install wine-stable wine64 winetricks
export WINEPREFIX="$HOME/.wine-gowin" WINEARCH=win64
wineboot --init
winecfg  # (opcional: establece Windows 10)
winetricks -q vcrun2015
```

**Instalar GOWIN® EDA (Windows) dentro del prefix**
```bash
echo $WINEPREFIX  # debe apuntar a ~/.wine-gowin
wine /ruta/al/instalador/GOWIN_EDA_Setup.exe
```

**Ejecutar GOWIN IDE (GUI) bajo Wine**
```bash
WINEPREFIX="$HOME/.wine-gowin" wine "C:\Gowin\Gowin_Vx.x.x\IDE\bin\Gowin.exe"
```

**Ejecutar Programmer (GUI) bajo Wine**
```bash
WINEPREFIX="$HOME/.wine-gowin" wine "C:\Gowin\Gowin_Vx.x.x\Programmer\bin\Programmer.exe"
```

**Ejecutar Programmer CLI bajo Wine**
```bash
WINEPREFIX="$HOME/.wine-gowin" wine "C:\Gowin\Gowin_Vx.x.x\Programmer\bin\programmer_cli.exe" \
  --device GW1NR-9C --run 5 \
  --fsFile Z:\home\TUUSUARIO\ruta\bitstream.fs \
  --cable-index 1
```
*(Usa `Z:` para mapear rutas Linux dentro de Wine; ajusta `TUUSUARIO` y la versión de carpeta de Gowin.)*

**Habilitar acceso USB desde Wine**
- Asegúrate de tener `libusb-1.0` instalado (32/64 bits según tu distro).
- Mantén las **reglas udev** de la sección Linux. Wine delega acceso a `/dev/bus/usb/…`; tu usuario debe tener permisos.
- Inicializa servicios de Wine y enumeración USB:
  ```bash
  WINEPREFIX="$HOME/.wine-gowin" wineboot --start
  WINEPREFIX="$HOME/.wine-gowin" wine wineusb -l   # lista dispositivos USB
  ```
- Si `wineusb -l` falla con "Archivo no encontrado":
  - Verifica que `wine` está correctamente instalado y `wineboot --init` se ejecutó sin errores.
  - Confirma mapeo de la unidad `Z:` en `winecfg` → pestaña *Drives*.
  - Revisa permisos sobre `/dev/bus/usb` (grupos y udev).

**Buenas prácticas**
- No ejecutes Wine como root. Mantén el prefix dedicado (`~/.wine-gowin`).
- Si el **Programmer en Wine** no detecta el cable, prueba primero la **CLI en Wine**; si sigue sin detectar, usa la **CLI nativa** (`/opt/gowin/Programmer/bin/programmer_cli`).
- Documenta logs: añade `--verbose` (si disponible) y copia la salida al reportar issues.


---

## Programación rápida (GUI y CLI)

### Opción A — GUI (GOWIN IDE / Programmer)
1. Abre **GOWIN Programmer**.
2. Conecta la **Tang Nano 9K**.
3. Selecciona el **dispositivo** (GW1NR‑9C) y el archivo de bitstream (`.fs` o `.gar`).
4. Elige el **modo** (SRAM Mode/Embedded Flash Mode) según tu flujo.
5. Presiona **Program** y revisa el log. Si aparece un error de cable/driver, consulta la sección *Solución de problemas*.

### Opción B — CLI (Programmer CLI)
1. Navega al directorio del programador, p. ej.:
   ```bash
   cd /opt/gowin/Programmer/bin/
   ```
2. Ejecuta el comando (ejemplo completo):
   ```bash
   sudo ./programmer_cli \
     --device GW1NR-9C \
     --run 5 \
     --fsFile /ruta/al/bitstream.fs \
     --cable-index 1
   ```
   - `--device` selecciona la FPGA objetivo (GW1NR‑9C).
   - `--run 5` indica el modo/flujo interno del programador (mantén si tu flujo lo requiere).
   - `--fsFile` apunta al archivo `.fs` (o `.gar`).
   - `--cable-index` elige el cable USB/JTAG (1 por defecto; ajusta si tienes múltiples cables).
   - (Opcional) `--channel` para cables multi‑puerto (FTDI), p. ej., `--channel 0`.

---

## Verificación post‑programación

- **LEDs**: ejecuta el ejemplo `sw_to_leds.asm` o una secuencia mínima. Escribe en `0x1000_0000` y verifica que los LEDs de usuario cambian.
- **Entradas**: lee `0x4000_0000` (switches/entradas) y confirma que el valor leído se refleja en LEDs si usas el ejemplo “espejo”.
- **UART**: si tu ejemplo emite por UART (`tx_uart0`), verifica con un adaptador USB‑UART y un terminal serie (8‑N‑1; baud según tu configuración de firmware HDL).
- **SPI**: para pruebas simples, escribe en `0x2000_0001` (shift) y observa `clk_spi/tx_spi` con analizador lógico.

> Si programaste a **SRAM**, el diseño se pierde al desconectar alimentación. Para persistencia, programa a **FLASH** desde el Programmer.

---

## Solución de problemas (FAQ)

**"No USB Cable Connection" / "Cable open failed"**
- Reinstala/actualiza drivers (Windows) o reglas **udev** (Linux).
- En Linux, confirma pertenencia a `plugdev`/`dialout` y recarga reglas (`udevadm`).
- Si el programador intenta descargar `ftdi_sio`, permite `modprobe` sin contraseña (sudoers), como se indica arriba.
- Usa otro puerto/cable USB y evita hubs pasivos.

**"GOWIN device not found"**
- Cambia de **Embedded Flash Mode** a **SRAM Mode** (o viceversa) y vuelve a intentar.
- Desconecta y reconecta la placa; prueba con otra velocidad del programador.
- Asegúrate de seleccionar **GW1NR‑9C** y que el bitstream corresponde a Nano 9K.

**Permisos / acceso denegado (Linux)**
- Aplica reglas `udev`, añade usuario a grupos, reinicia sesión.
- Ejecuta `programmer_cli` desde su carpeta real (`/Programmer/bin/`).
- Comprueba `lsusb` y `dmesg` para IDs de vendor/product y conflictos con `ftdi_sio`.

**El IDE no reconoce la placa pero CLI sí (o viceversa)**
- Ejecuta la **CLI** con `sudo` y parámetros `--cable-index/--channel` adecuados.
- Si el IDE fue instalado vía Wine, usa la **CLI nativa**.
- En casos extremos, sustituye la carpeta `Programmer` del IDE por una versión de programador más reciente (mantén copia de seguridad) y prueba desde ahí.

**Programé a Embedded Flash Mode y el diseño anterior sigue corriendo**
- Borra/erase Embedded Flash Mode desde Programmer y vuelve a programar.
- Prueba programación a **SRAM Mode** para descartar problemas de cable/velocidad.

**Baudrate/serial sin respuesta**
- Verifica el baud configurado en tu HDL/ejemplo.
- Prueba con otro adaptador USB‑UART o terminal (minicom, PuTTY).

---

## Enlaces útiles
- **Releases** (bitstreams y ejemplos): <https://github.com/TectuinnoOF/Tectuinno-micro/releases>
- **Repositorio (README)**: <https://github.com/TectuinnoOF/Tectuinno-micro>
- **Tectuinno‑IDE** (edición `.asm` + programador WiFi): <https://github.com/TectuinnoOF/Tectuinno-IDE>
- **Sipeed — Wiki Tang Nano 9K**: guía de placa y conectores.
- **GOWIN® EDA — Descarga**: instaladores y manuales del IDE/Programmer.

---

> Sugerencia: si te encuentras con un problema no listado, captura el **log del Programmer** (GUI/CLI), la versión de IDE y tu sistema operativo. Inclúyelo al abrir un issue en GitHub.
