# Inversor DC-AC didáctico de doble canal

**Diseño y desarrollo de un inversor DC-AC didáctico para análisis de comportamiento y características funcionales en prácticas del laboratorio de conversión de energía.**

Trabajo de grado de Ingeniería Electrónica, Universidad El Bosque (2026).
Autores: **Camilo Andrés Herrera Hoyos** y **Mariapaula Marentes Niño**. Director: Ing. Fredy Rolando García Bello.

Equipo de laboratorio con dos inversores **mutuamente excluyentes**, controlados por un ESP32-S3 con pantalla táctil, para que los estudiantes observen la modulación SPWM, el filtrado y el control V/f de un motor.

| | Canal 1: monofásico | Canal 2: trifásico |
|---|---|---|
| Topología | Puente H, SPWM unipolar | Puente de dos niveles, SPWM con ley V/f en lazo abierto |
| Conmutadores | 4× IRFP360 (TO-247) | 6× IRLZ44A (TO-220) |
| Bus DC | 200 VDC, 40 W máximo | 12 VDC (motor) hasta 24 VDC (cargas RL) |
| Salida | 120 VRMS, 60 Hz, ma = 0,88 | Fundamental de ~10 Hz a ~1,2 kHz |
| Conmutación | 10 kHz | 10 kHz a 20 kHz, seleccionable |
| Carga | RL o la que arme el estudiante (filtro LC teórico, Cf = 6,8 µF, Lf ≈ 1,15 mH) | Motor A2212/13T 1000KV, 14 polos |
| Drivers | 2× IR2110 | 3× IR2110 |

---

## Arquitectura

```mermaid
flowchart LR
  subgraph CTRL["Control"]
    MCU["ESP32-S3-N16R8<br/>MCPWM0 → CH1, MCPWM1 → CH2<br/>tiempo muerto 800 ns"]
    TFT["TFT ILI9341 de 2,8 pulgadas<br/>+ táctil XPT2046"]
    MCU <--> TFT
  end
  MCU -- "HIN/LIN + EN_CH1" --> D1["2× IR2110"] --> P1["Puente H<br/>4× IRFP360<br/>bus 200 VDC"] --> L1["Carga monofásica<br/>120 VRMS, 60 Hz"]
  MCU -- "HIN/LIN + EN_CH2" --> D2["3× IR2110"] --> P2["Puente trifásico<br/>6× IRLZ44A<br/>bus 12 a 24 VDC"] --> L2["Motor A2212/13T"]
  L1 -. "I_CH1 (ACS712)" .-> MCU
  L2 -. "I_U, I_V (ACS712)" .-> MCU
```

- **Sensado:** solo corrientes (una en CH1; fases U y V en CH2, con W = −(iU + iV)), a través de ADC1 con calibración `esp_adc_cali`.
- **Protección por software:** compara cada muestra con el umbral del canal activo (±2 A en CH1, ±15 A en CH2), deshabilita los drivers y detiene el MCPWM. Los fusibles quedan como respaldo.
- **Seguridad del usuario:** los IR2110 no son aislados, así que la protección del usuario se logra con sensores aislados, un aislador USB o un portátil a batería, carcasa cerrada y bornes IEC 61010. Los negativos de las dos fuentes de potencia nunca se unen.
- **Interfaz:** todo se maneja en la pantalla táctil, sin botones físicos. Máquina de estados: ARRANQUE → ESPERA → CONFIGURACIÓN → ARMADO → OPERACIÓN, más ERROR_SENSOR y FALLA.

El detalle vigente del diseño (pines, valores y pendientes) está en [`CONTEXTO_PROYECTO.md`](CONTEXTO_PROYECTO.md).

---

## Firmware

C con **ESP-IDF 5.3** y **LVGL 9.2**, en [`firmware/`](firmware/).

```bash
cd firmware
idf.py set-target esp32s3
idf.py build
idf.py -p COMx flash monitor
```

- **Prueba de banco** (MCU sin drivers ni potencia): `idf.py -B build_banco -DMODO_BANCO=1 build flash monitor`. El procedimiento está en [`firmware/PRUEBA_BANCO.md`](firmware/PRUEBA_BANCO.md).
- **Pruebas en el PC:** `make -C firmware/test`. Recorren la máquina de estados con hardware simulado, comprueban que nunca se habilitan los dos canales a la vez y verifican la fundamental de la SPWM con una DFT.

> ⚠️ **Antes de conectar potencia:** en la versión actual de `firmware/main/config.h`, `USAR_PARO_EMERGENCIA` y `USAR_PROTECCION_SOBRECORRIENTE` están en **0** (sin paro de emergencia ni disparo por sobrecorriente, cambio del 2026-11-07). Para el modo final, ponerlos en **1** y volver a compilar.

## Simulaciones

Los scripts de MATLAB de los anexos (simulación del Canal 1, ley V/f, tiempo muerto y pérdidas) están en [`simulaciones/matlab/`](simulaciones/matlab/) y su equivalente en Python en [`simulaciones/python/`](simulaciones/python/). Con el Canal 1 a 10 kHz y ma = 0,88, la simulación da 121,7 VRMS con un THD de 1,2 % (objetivo: THD ≤ 10 %).

---

## Dónde está cada cosa

| Carpeta / archivo | Contenido |
|---|---|
| [`CONTEXTO_PROYECTO.md`](CONTEXTO_PROYECTO.md) | Estado vigente del diseño. **Empezar aquí.** |
| [`CAMBIOS.md`](CAMBIOS.md) | Historial de decisiones con fecha. |
| [`AGENTS.md`](AGENTS.md) | Reglas de trabajo para Claude, Antigravity y el equipo. |
| `hardware/easyeda/` | Proyecto EasyEDA Pro (`.epro2`, binario: lo edita una sola persona a la vez). |
| `hardware/esquematicos/` | Planos esquemáticos A3 y tabla de huellas. |
| `hardware/diagramas/` | Diagrama de bloques (PNG y SVG; todavía muestra la versión anterior con el elevador de 64 V a 200 V). |
| `firmware/` | Código del ESP32-S3, prueba de banco y pruebas en el PC. |
| `simulaciones/` | Scripts de MATLAB y Python de las figuras y anexos. |
| `documento/` | Anteproyecto, plantilla del documento de grado, Capítulo 3 y avances en `.docx`. |
| `documento/figuras/` | Figuras del documento de grado. |
| `docs/CONTEXTO_MANUAL_USUARIO.md` | Base del manual de usuario (Anexo A del documento). |
| `docs/historico/` | Contexto anterior con la Raspberry Pi Pico. **No usar como fuente de decisiones.** |
| `datasheets/`, `referencias/` | Hojas de datos de los componentes evaluados, notas de aplicación y guías de diseño de PCB. |

El documento de grado vigente vive en Google Drive (`Documento_Proyecto_Grado_Herrera_Marentes`). Los `.docx` de `documento/` son respaldos de avances anteriores.

## Verificación

Las mediciones se hacen con multímetro y osciloscopio con FFT (no se usa analizador de potencia). Los criterios de aceptación se mantienen en el mínimo necesario para cumplir los requisitos del anteproyecto.
