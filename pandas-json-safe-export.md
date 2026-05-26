---
description: Patrón para exportar DataFrames de pandas a JSON de forma segura: manejo de NaN/NaT/numpy types, estadísticas (promedio/mediana/max/min), reintentos por bloqueo de archivo (OneDrive/red), y tipo-casting de columnas string a numérico. Usar cuando se exporte pandas a JSON para consumo frontend o cuando los archivos Excel estén en OneDrive.
---

Patrón consolidado para exportación JSON usada en proyectos de análisis Enel (dashboard de fallas).

## Dependencias

```python
import json
import math
import time
from datetime import datetime, date
from pathlib import Path
import numpy as np
import pandas as pd
```

---

## Función _safe: serialización de cualquier valor pandas/numpy

```python
def _safe(val):
    """Convierte NaN / NaT / numpy tipos a tipos JSON-serializables."""
    if val is None:
        return None
    if isinstance(val, float) and math.isnan(val):
        return None
    if isinstance(val, (np.integer,)):
        return int(val)
    if isinstance(val, (np.floating,)):
        v = float(val)
        return None if math.isnan(v) else round(v, 2)
    if isinstance(val, (pd.Timestamp, datetime, date)):
        return str(val)[:10]   # solo fecha, sin hora
    if isinstance(val, np.bool_):
        return bool(val)
    return val


def _df_to_records(df: pd.DataFrame) -> list[dict]:
    """DataFrame → lista de dicts con todos los valores seguros para JSON."""
    records = []
    for row in df.to_dict(orient="records"):
        records.append({k: _safe(v) for k, v in row.items()})
    return records
```

---

## Estadísticas de series numéricas

```python
def _round2(val):
    if val is None or (isinstance(val, float) and math.isnan(val)):
        return None
    return round(float(val), 2)


def _tiempos_stats(series: pd.Series) -> dict | None:
    """Promedio, mediana, max, min de una serie numérica. Retorna None si está vacía."""
    s = pd.to_numeric(series, errors="coerce").dropna()
    if s.empty:
        return None
    return {
        "promedio": _round2(s.mean()),
        "mediana":  _round2(s.median()),
        "max":      _round2(s.max()),
        "min":      _round2(s.min()),
    }


def _histograma_estados(df: pd.DataFrame, col: str) -> list[dict]:
    """Frecuencia + porcentaje de cada valor único en una columna."""
    if col not in df.columns or df.empty:
        return []
    vc = df[col].fillna("Sin información").value_counts()
    total = vc.sum()
    return [
        {"estado": str(k), "count": int(v), "pct": round(v / total * 100, 1)}
        for k, v in vc.items()
    ]
```

---

## Lectura con reintento por bloqueo de archivo (OneDrive)

```python
def _load_sheet(path: Path, sheet: str) -> pd.DataFrame:
    """Lee una hoja de Excel con reintentos para manejar bloqueos temporales de OneDrive."""
    for attempt in range(3):
        try:
            return pd.read_excel(path, sheet_name=sheet, dtype=str)
        except Exception as e:
            if attempt < 2:
                print(f"  [WARN] {path.name} ({sheet}) bloqueado, reintentando... ({e})")
                time.sleep(1.5)
            else:
                raise
    return pd.DataFrame()  # nunca llega aquí, pero satisface el type checker


def _load_cruce_file(path: Path) -> dict[str, pd.DataFrame]:
    """Carga múltiples hojas con reintento."""
    sheets = ["cruce_detalle", "sin_odt", "tiempos_por_ticket", "resumen_criticidad"]
    result = {}
    for sheet in sheets:
        try:
            result[sheet] = _load_sheet(path, sheet)
        except Exception as e:
            print(f"  [WARN] No se pudo cargar {sheet}: {e}")
            result[sheet] = pd.DataFrame()
    return result
```

---

## Tipo-casting de columnas string a numérico

```python
# Los Excel leídos con dtype=str necesitan conversión explícita antes de calcular
NUMERIC_COLS = [
    "dias_creacion_a_asignacion",
    "dias_creacion_a_programacion",
    "dias_creacion_a_ejecucion",
    "dias_creacion_a_hoy",
    "dias_vigencia",
]

def cast_numeric(df: pd.DataFrame, cols: list[str]) -> pd.DataFrame:
    """Convierte columnas string a float, errores → NaN."""
    for col in cols:
        if col in df.columns:
            df[col] = pd.to_numeric(df[col], errors="coerce")
    return df
```

---

## Serialización del JSON final

```python
def write_json(data: dict, output_path: Path) -> None:
    """Escribe el JSON con indentación y encoding UTF-8."""
    output_path.parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2, default=_safe)
    print(f"[JSON] Escrito: {output_path} ({output_path.stat().st_size // 1024} KB)")


def build_dashboard_data(cruce_path: Path, consolidado_path: Path) -> dict:
    """Ejemplo de estructura de data para el dashboard."""
    sheets = _load_cruce_file(cruce_path)
    df_cruce   = cast_numeric(sheets["cruce_detalle"], NUMERIC_COLS)
    df_tiempos = cast_numeric(sheets["tiempos_por_ticket"], NUMERIC_COLS)

    return {
        "generado_en": datetime.now().isoformat(),
        "kpis": {
            "total_tickets": len(df_tiempos),
            "tiempo_prom_ejecucion_dias": _round2(
                pd.to_numeric(df_tiempos.get("dias_creacion_a_ejecucion", pd.Series()),
                              errors="coerce").mean()
            ),
        },
        "distribucion_estados": _histograma_estados(df_tiempos, "estado_combinado"),
        "tiempos": {col: _tiempos_stats(df_tiempos[col])
                    for col in NUMERIC_COLS if col in df_tiempos.columns},
        "tickets": _df_to_records(df_tiempos),
    }
```

---

## Notas

- Siempre leer Excel con `dtype=str` y convertir a numérico explícitamente — evita que pandas interprete mal columnas mixtas.
- `_safe()` debe aplicarse a cada valor individual, no solo al dict completo. Usar `{k: _safe(v) for k, v in row.items()}`.
- Los reintentos de OneDrive son necesarios cuando el archivo está sincronizando; 1.5s de delay + 3 intentos cubre la mayoría de los casos.
- Para NaT (Not a Time), `isinstance(val, pd.Timestamp)` lo captura si el valor es `pd.NaT` — verificar que el check de None venga primero.
