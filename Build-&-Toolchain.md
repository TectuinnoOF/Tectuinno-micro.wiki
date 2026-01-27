# Build & Toolchain

Esta página cubre el flujo de **síntesis/implementación** con **GOWIN® EDA** (IDE), la **generación de bitstreams** (`.fs` / `.gar`) y el uso de **Programmer CLI** para programar la **Tang Nano 9K (GW1NR‑9C)**. También incluye recomendaciones para **entornos headless/CI**.

---

## 1) Prerrequisitos
- **Herramientas**: GOWIN® EDA con **Programmer** instalado (Windows o Linux, o bajo **Wine**).
- **Proyecto**: archivo **`.gprj`** del repositorio con la configuración de dispositivo y restricciones.
- **Hardware**: Tang Nano 9K (GW1NR‑9C), cable USB‑JTAG.
- **Permisos**: drivers (Windows) o `udev`/grupos (Linux). Consulta la página **Getting‑Started**.

> Recomendación: usa la edición **Windows bajo Wine** en Linux si la versión nativa presenta problemas de detección del cable. Para programar, siempre puedes recurrir a **Programmer CLI**.

---

## 2) Flujo en GOWIN IDE (GUI)

### Abrir el proyecto
1. Inicia **GOWIN IDE**.
2. **File → Open Project** y selecciona el archivo **`.gprj`** del repositorio.
3. Verifica el **dispositivo**: `GW1NR‑9C` (Tang Nano 9K). Ajusta si fuera necesario desde **Project → Device**.

### Revisar restricciones y top
- Asegura que el módulo `top` sea el **Top‑Level** del proyecto.
- Revisa el archivo de **constraints** (por ejemplo, `.cst`) que mapea pines (I/O, reloj, UART, SPI) a los pads de la placa.

### Síntesis
- Ejecuta **Synthesis** desde el flow del IDE. Revisa el **Log** y el **reporte de uso de recursos** (LUTs, FFs, BRAM).

### Implementación (Place & Route)
- Ejecuta **Place & Route**. Comprueba los **informes de temporización** (slack) y que no haya **violaciones**. Si existen, revisa frecuencias/constraints.

### Generación de bitstream
- Genera el archivo **`.fs`** (bitstream) y, si lo deseas, el paquete **`.gar`** (formato contenedor del programador GOWIN) desde el panel **Programmer** o el menú **Export**.
- Ubicación de salida: el IDE colocará los artefactos en el directorio de implementación del proyecto (varía según tu configuración). Guarda una copia en tu carpeta `bitstream/` si quieres versionarla.

> Consejo: si deseas que el diseño persista incluso despúes de apagar la placa: 
> 1. Abre el panel **Programer** dirígete a la sección `Configure Device`. 

<img width="868" height="607" alt="image" src="https://github.com/user-attachments/assets/e21f8339-0aea-4944-810e-d16b3e03ec70" />


> 2. En `Access Mode` selecciona el flujo de **Embedded Flash Mode**, y presiona el boton `save`.

<img width="473" height="406" alt="image" src="https://github.com/user-attachments/assets/8b652e9d-3611-40ad-8078-7d6cfa100f8b" />

> Para pruebas rápidas y temporales, basta con que selecciones **SRAM Mode**, ya que de esta manera el diseño se carga en memoria volátil y se pierde al reiniciar la placa.

---

## 3) Programmer CLI (CLI de programación)

La CLI se instala con el IDE y suele estar en `.../Programmer/bin/`.

### Linux (nativo)
```bash
cd /opt/gowin/Programmer/bin/
sudo ./programmer_cli \
  --device GW1NR-9C \
  --run 5 \
  --fsFile /ruta/al/bitstream.fs \
  --cable-index 1
```

### Windows (CMD)
```bat
REM Example: run Programmer CLI on Windows
cd "C:\\Gowin\\Gowin_Vx.x.x\\Programmer\\bin"
programmer_cli.exe ^
  --device GW1NR-9C ^
  --run 5 ^
  --fsFile C:\\ruta\\bitstream.fs ^
  --cable-index 1
```

### Wine (Linux)
```bash
export WINEPREFIX="$HOME/.wine-gowin"
wine "$WINEPREFIX/drive_c/Gowin/Gowin_Vx.x.x/Programmer/bin/programmer_cli.exe" \
  --device GW1NR-9C --run 5 \
  --fsFile Z:\\home\\TUUSUARIO\\ruta\\bitstream.fs \
  --cable-index 1
```

#### Parámetros útiles (resumen)
- `--device` : modelo de FPGA objetivo (Tang Nano 9K → `GW1NR-9C`).
- `--fsFile` : ruta al bitstream (`.fs` o `.gar`).
- `--run 5` : modo/flujo interno del programador (mantener si tu flujo lo requiere).
- `--cable-index` : índice del cable JTAG (si tienes varios conectados, ajusta).
- (Opcional) `--channel` : canal del FTDI cuando aplica.

> **Tip**: ejecuta con privilegios si el cable no es detectado, y verifica permisos/`udev` en Linux. Usa `--verbose` si la CLI lo soporta para logs detallados.

---

## 4) Headless / Integración CI

El IDE de GOWIN no expone oficialmente un flujo de síntesis 100% CLI multiplataforma documentado para entornos CI públicos. Dos estrategias habituales:

### Estrategia A — Artefactos preconstruidos
- Compila localmente (o en un runner controlado) y **sube el `.fs`/`.gar` como artefacto** de Release.
- En CI, solo descarga el artefacto y programa dispositivos (si procede), o empaqueta para distribución.

**Script ejemplo (Linux)**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Inputs
FS_FILE="bitstream/tectuino_v5.fs"
CABLE_INDEX=1
PROG_BIN="/opt/gowin/Programmer/bin/programmer_cli"

# Sanity checks
[ -f "$FS_FILE" ] || { echo "Missing FS: $FS_FILE"; exit 1; }
[ -x "$PROG_BIN" ] || { echo "Missing programmer_cli: $PROG_BIN"; exit 1; }

# Program (SRAM/FLASH depends on --run mode configured in your setup)
sudo "$PROG_BIN" \
  --device GW1NR-9C \
  --run 5 \
  --fsFile "$FS_FILE" \
  --cable-index "$CABLE_INDEX"
```

### Estrategia B — Runner dedicado (self‑hosted)
- Instala GOWIN IDE en un **runner Windows** (o Linux+Wine) controlado por ti.
- Ejecuta la **síntesis/implementación** con el IDE (interactiva o con tareas programadas) y publica el **artefacto** (`.fs`/`.gar`).
- Posteriormente, lanza **Programmer CLI** desde CI para programar dispositivos o preparar releases.

**Plantilla GitHub Actions (artefacto)**
```yaml
name: Build-and-Publish
on:
  workflow_dispatch:
  push:
    tags:
      - 'v*'
jobs:
  publish-bitstream:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Download prebuilt bitstream
        # In a real setup, you would build on a self-hosted runner and upload the .fs
        run: |
          mkdir -p bitstream
          cp path/to/local/tectuino_v5.fs bitstream/tectuino_v5.fs
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: tectuino_v5_fs
          path: bitstream/tectuino_v5.fs
```
*(Ajusta este flujo a tu estrategia: si construyes en un runner Windows, añade un job que coloque el `.fs` en `bitstream/` y lo suba como artefacto o Release.)*

---

## 5) Buenas prácticas
- **Versiona** los bitstreams publicados (nombra con `vX.Y.Z`).
- **Separa** proyectos/equivalentes de placa por carpeta (evita confusiones de device/constraints).
- **Guarda** los reportes de síntesis y temporización junto a cada release para trazabilidad.
- **Automatiza** la programación con scripts y documenta los parámetros usados (`--run`, `--cable-index`, etc.).
- **Verifica** siempre en placa: LEDs, UART, SPI (analizador lógico recomendado).

---

## 6) Problemas comunes
- **Device not found / cable open failed**: revisa drivers/`udev`, prueba otro puerto/cable, ejecuta con privilegios.
- **Timing violations**: reduce frecuencia/constraints, simplifica el diseño o revisa rutas críticas.
- **Bitstream no persiste**: programa a **Embedded Flash Mode** y verifica operación de borrado/escritura.
- **Wine sin USB**: confirma `wineusb -l`, mapping `Z:` y permisos sobre `/dev/bus/usb`.

---

> Si deseas un flujo 100% automatizado (build + program) con runner dedicado, documenta la versión exacta de GOWIN IDE, los proyectos `.gprj` usados y adjunta el log de síntesis/implementación al Release. Esto facilita reproducibilidad y soporte.

