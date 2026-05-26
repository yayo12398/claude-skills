---
description: Patrón para scripts Python que deben ejecutarse tanto desde CLI/lanzador con argparse como desde Spyder/Jupyter con valores hardcodeados. Usar cuando el usuario necesite un script dual-mode, capture stdout+stderr a archivo y buffer simultáneamente (TeeStream), o quiera logging acotado en memoria para exportar a Excel/HTML.
---

Patrón consolidado para scripts de análisis que corren en dos modos: CLI automatizado y desarrollo en IDE.

## Problema

Un mismo script debe funcionar:
- **Modo CLI/lanzador**: recibe argumentos via `argparse` (usado en producción, Tkinter launcher).
- **Modo IDE (Spyder)**: sin argumentos, con valores hardcodeados para desarrollo/depuración.

---

## Patrón parse_args con detección de modo

```python
import argparse
import sys

def parse_args():
    # Si no hay argumentos, retornar None → modo IDE
    if len(sys.argv) == 1:
        return None

    p = argparse.ArgumentParser()
    p.add_argument("--anio",        type=int, required=True)
    p.add_argument("--mes",         type=int, required=True)
    p.add_argument("--maniobra_id", type=str, required=True)
    p.add_argument("--carpeta_datos", type=str, default=".")
    p.add_argument("--dfs",         nargs="*", default=None)
    p.add_argument("--av20_sistema", type=int, default=1)
    p.add_argument("--col_fecha",   type=str, default="FECHA_INI_APARATO")
    return p.parse_args()
```

---

## Bloque de fallback IDE

```python
def main():
    args = parse_args()

    if args is None:
        # Clase mínima como contenedor (sin dataclass ni namedtuple)
        class Args:
            pass
        args = Args()
        args.anio           = 2026
        args.mes            = 2
        args.maniobra_id    = "HA1026005165"
        args.carpeta_datos  = "."
        args.dfs            = None
        args.av20_sistema   = 1
        args.col_fecha      = "FECHA_INI_APARATO"
    
    # A partir de aquí el código es idéntico en ambos modos
    anio          = args.anio
    maniobra_id   = args.maniobra_id
    ...
```

**Por qué `class Args` y no `argparse.Namespace`:** evita importar nada extra y es más legible que un dict.

---

## TeeStream — captura stdout+stderr a archivo y buffer

```python
import sys
import io
from collections import deque

class TeeStream:
    """
    Escribe en múltiples streams simultáneamente.
    `buffer` (deque) almacena todo en memoria para exportarlo después (ej. log en Excel).
    """
    def __init__(self, *streams, buffer=None):
        self.streams = streams
        self.buffer  = buffer  # deque o None

    def write(self, message):
        for s in self.streams:
            try:
                s.write(message)
            except Exception:
                pass
        if self.buffer is not None:
            self.buffer.append(message)

    def flush(self):
        for s in self.streams:
            try:
                s.flush()
            except Exception:
                pass
```

---

## Uso completo: log a archivo + buffer acotado en memoria

```python
from datetime import datetime
import os

def main():
    args = parse_args()
    # ... fallback IDE ...

    ts = datetime.now().strftime("%Y%m%d_%H%M%S")
    carpeta_logs = os.path.join(args.carpeta_datos, "logs_consola")
    os.makedirs(carpeta_logs, exist_ok=True)
    ruta_log = os.path.join(carpeta_logs, f"consola_{args.anio}{args.mes:02d}_{args.maniobra_id}_{ts}.txt")

    # Buffer acotado: evita que logs muy largos revienten la RAM
    buffer_mem = deque(maxlen=200_000)

    stdout_old, stderr_old = sys.stdout, sys.stderr

    with open(ruta_log, "w", encoding="utf-8") as f_log:
        sys.stdout = TeeStream(sys.__stdout__, f_log, buffer=buffer_mem)
        sys.stderr = TeeStream(sys.__stderr__, f_log, buffer=buffer_mem)

        try:
            # --- código de análisis aquí ---
            ...
            log_info = "".join(buffer_mem)  # capturar antes de restaurar
        except Exception as e:
            import traceback
            print(f"\n❌ ERROR:\n{e}\n{traceback.format_exc()}")
        finally:
            sys.stdout = stdout_old
            sys.stderr = stderr_old

    print(f"Log guardado en: {ruta_log}")
```

---

## Convenciones de nombrado de logs

```
logs_consola/
  consola_202602_HA1026005165_20260223_143012.txt
  └── YYYYMM_maniobra_id_timestamp.txt
```

---

## Integración con lanzador Tkinter

El lanzador llama al script con `subprocess.run(["python", "main.py", "--anio", str(anio), ...])`.
Con este patrón, el mismo `main.py` funciona desde el lanzador Y desde Spyder sin modificaciones.

Ver skill `tkinter-launcher.md` para el patrón del launcher.

---

## Cuándo usar `deque(maxlen=N)` vs lista abierta

| Caso | Recomendación |
|---|---|
| Análisis cortos (< 1000 líneas de log) | Lista abierta: `buffer = []` |
| Análisis largos o en producción | `deque(maxlen=200_000)` — descarta los más antiguos si desborda |
| Solo guardar a archivo (no exportar) | Omitir `buffer`, usar solo `TeeStream(sys.__stdout__, f_log)` |
