---
description: Patrón para definir rangos de fechas dinámicos en Python con pandas. Cubre modo lookback (strings tipo "7d", "2w", "1m", "1y"), modo absoluto (start/end explícitos), parseo robusto de fechas en formatos mixtos (dd/mm/yyyy y yyyy-mm-dd), y filtrado naive sin timezone. Usar cuando un script de análisis necesite un rango configurable por CLI o por parámetro.
---

Patrón consolidado para rangos de fechas dinámicos usados en scripts de análisis Enel Chile.

## Dependencias

```python
import re
import pandas as pd
```

Solo pandas (estándar en proyectos de análisis).

---

## Parsear string de lookback

```python
def parse_lookback(s: str) -> pd.Timedelta | pd.DateOffset:
    """
    Convierte string de lookback a offset pandas.
    Formatos: '7d' (días), '2w' (semanas), '1m' (meses), '1y' (años)
    """
    s = (s or "").strip().lower()
    m = re.fullmatch(r"(\d+)([dwmy])", s)
    if not m:
        raise ValueError(f"Formato lookback inválido: '{s}'. Usa por ejemplo: 7d, 2w, 1m, 1y")
    n, u = int(m.group(1)), m.group(2)
    if u == "d": return pd.Timedelta(days=n)
    if u == "w": return pd.Timedelta(weeks=n)
    if u == "m": return pd.DateOffset(months=n)
    if u == "y": return pd.DateOffset(years=n)
```

---

## Computar rango por lookback

```python
def compute_range_lookback(
    end_date_str: str | None,
    lookback: str,
) -> tuple[pd.Timestamp, pd.Timestamp]:
    """
    end_date_str: 'YYYY-MM-DD' (si None → hoy)
    Retorna: (start_inclusive, end_exclusive) — ambos naive.
    """
    end = pd.to_datetime(end_date_str).normalize() if end_date_str else pd.Timestamp.today().normalize()
    start = (end - parse_lookback(lookback)).normalize()
    return start, end + pd.Timedelta(days=1)  # end_exclusive incluye el día end completo
```

---

## Computar rango absoluto

```python
def compute_range_abs(
    start_date_str: str,
    end_date_str: str | None,
) -> tuple[pd.Timestamp, pd.Timestamp]:
    """
    start_date_str: 'YYYY-MM-DD' (inclusivo)
    end_date_str:   'YYYY-MM-DD' (inclusivo). Si None → hoy.
    Retorna: (start_inclusive, end_exclusive)
    """
    start = pd.to_datetime(start_date_str).normalize()
    end   = pd.to_datetime(end_date_str).normalize() if end_date_str else pd.Timestamp.today().normalize()
    return start, end + pd.Timedelta(days=1)
```

---

## Resolver rango (modo automático)

```python
def resolve_range(
    start_date: str | None,
    end_date: str | None,
    lookback: str = "7d",
) -> tuple[pd.Timestamp, pd.Timestamp]:
    """
    Si se provee start_date → modo absoluto.
    Si no → modo lookback.
    """
    if start_date:
        return compute_range_abs(start_date, end_date)
    return compute_range_lookback(end_date, lookback)
```

**Uso:**
```python
start, end_exc = resolve_range(start_date=None, end_date=None, lookback="30d")
# → últimos 30 días hasta hoy
```

---

## Parseo robusto de fechas en formatos mixtos

MySQL y Excel pueden retornar fechas en distintos formatos (dd/mm/yyyy, yyyy-mm-dd, con o sin hora).

```python
def parse_fecha_series(s: pd.Series) -> pd.Series:
    """
    Convierte una columna de strings a datetime.
    Soporta: dd/mm/yyyy, dd/mm/yyyy hh:mm:ss, yyyy-mm-dd, yyyy-mm-dd hh:mm:ss
    """
    if s is None or len(s) == 0:
        return pd.to_datetime(s)
    dt1 = pd.to_datetime(s, errors="coerce", dayfirst=True)   # formato chileno primero
    dt2 = pd.to_datetime(s, errors="coerce", dayfirst=False)  # ISO como fallback
    return dt1.fillna(dt2)
```

---

## Columna datetime desde SQL (computed column)

Para evitar parsing en Python cuando el formato es inconsistente, calcular la columna en la query:

```sql
-- MySQL: fecha en dd/mm/yyyy o yyyy-mm-dd → DATETIME
COALESCE(
    STR_TO_DATE(`FECHA_INICIO`, '%d/%m/%Y %H:%i:%s'),
    STR_TO_DATE(`FECHA_INICIO`, '%d/%m/%Y')
) AS `DT_INI`
```

```python
# Luego en pandas, el filtro es simple y sin ambigüedades:
df["DT_INI"] = pd.to_datetime(df["DT_INI"], errors="coerce")
mask = (df["DT_INI"] >= start) & (df["DT_INI"] < end_exc)
df = df.loc[mask]
```

---

## Integración con argparse (CLI)

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--lookback",    default="7d",  help="Ej: 7d, 14d, 2w, 1m, 1y")
parser.add_argument("--start-date",  default=None,  help="YYYY-MM-DD (ignora lookback)")
parser.add_argument("--end-date",    default=None,  help="YYYY-MM-DD (si no, usa hoy)")
args = parser.parse_args()

start, end_exc = resolve_range(args.start_date, args.end_date, args.lookback)
print(f"Rango: [{start} → {end_exc}) (end exclusivo)")
```

---

## Ajuste para lunes (incluir fin de semana)

Cuando el script corre el lunes y se quiere incluir viernes-sábado-domingo:

```python
fecha_obj = pd.Timestamp.today().normalize() - pd.Timedelta(days=1)  # "ayer"

ini_dia = fecha_obj.normalize()
fin_dia_exc = ini_dia + pd.Timedelta(days=1)

if ini_dia.weekday() == 6:  # domingo → extender a viernes
    ini_dia = ini_dia - pd.Timedelta(days=2)
```

---

## Notas

- Siempre trabajar con timestamps **naive** (sin timezone) para consistencia con MySQL y Excel.
- `end_exclusive = end_date + 1 day` → el filtro `>= start AND < end_exc` incluye el día `end_date` completo.
- `pd.DateOffset(months=1)` maneja correctamente los meses con distinto número de días (no usar `Timedelta(days=30)`).
- Para lookback de "últimos N días" desde un script diario, usar `end_date = ayer` y `lookback = "Nd"`.
