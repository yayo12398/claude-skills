---
description: Patrón para usar un archivo Excel (.xlsx) como base de datos persistente con pandas. Cubre lectura segura con NaN→"", manejo de fechas DD-MM-YYYY, rutas relativas, y escritura con ExcelWriter. Usar cuando el proyecto almacene datos en Excel en lugar de una base de datos formal (SQLite/SQL).
---

Patrón para Excel como backend de datos persistente con pandas + openpyxl.

## Dependencias

```python
import pandas as pd
import os
```

Instalar: `pip install pandas openpyxl`

---

## Lectura segura (NaN → "")

```python
def leer_excel(path: str, hoja: str = "Consolidado") -> list[list]:
    """
    Lee el Excel y devuelve lista de listas sin NaN.
    Garantiza que cada fila tenga exactamente N_COLS columnas.
    """
    N_COLS = 16  # ajustar al número de columnas del proyecto

    if not os.path.exists(path):
        return []

    df = pd.read_excel(path, sheet_name=hoja)
    df = df.where(pd.notnull(df), "")  # NaN → "" en todo el DataFrame

    data = df.values.tolist()
    # Padding por si alguna fila tiene menos columnas
    data = [r + [""] * (N_COLS - len(r)) for r in data]
    return data
```

---

## Escritura con normalización de fechas

```python
HEADERS = [
    "Proyecto", "SE", "Tensión", "Alimentador", "Estado", "PUSER",
    # ... resto de columnas
]

def guardar_excel(data: list[list], path: str, hoja: str = "Consolidado") -> None:
    df = pd.DataFrame(data, columns=HEADERS)

    # Normalizar columna de fecha a DD-MM-YYYY
    if 'PUSER' in df.columns:
        df['PUSER'] = (
            pd.to_datetime(df['PUSER'], dayfirst=True, errors='coerce')
            .dt.strftime('%d-%m-%Y')
            .fillna("")
        )

    with pd.ExcelWriter(path, engine='openpyxl') as writer:
        df.to_excel(writer, sheet_name=hoja, index=False)
```

---

## Ruta relativa al script (nunca hardcodear usuario)

```python
BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
EXCEL_PATH = os.path.join(BASE_DIR, "dato", "archivo.xlsx")

# Verificar al arrancar
print(f"Excel path: {EXCEL_PATH}")
print(f"Existe:     {os.path.exists(EXCEL_PATH)}")
```

**Error típico**: hardcodear `C:\Users\nombre_usuario\...` en el código.
Cuando el script se corre en otro PC el archivo no se encuentra y el servidor
retorna `[]` sin mostrar error visible en el frontend.

---

## Manejo de tipos mixtos al leer

Excel puede devolver columnas con tipos mixtos (int, float, str en la misma columna).
Para normalizar todo a string antes de enviar al frontend:

```python
df = df.astype(str)              # todo a string
df = df.replace('nan', '')       # reemplazar "nan" string
df = df.replace('<NA>', '')
```

O, si se quieren preservar los tipos numéricos:

```python
df = df.where(pd.notnull(df), "")   # solo reemplaza NaN, preserva tipos
```

---

## Formato de fechas: leer y escribir consistentemente

| Situación | Formato | Método |
|---|---|---|
| Excel almacena | `DD-MM-YYYY` (string) | `pd.read_excel` lo lee como string |
| Excel almacena | Serial numérico (entero) | Convertir: `new Date((serial-25569)*86400*1000)` en JS |
| Frontend envía | `YYYY-MM-DD` (ISO, desde `<input type="date">`) | `pd.to_datetime(..., dayfirst=False)` |
| Frontend envía | `DD-MM-YYYY` | `pd.to_datetime(..., dayfirst=True)` |
| Guardar en Excel | Siempre `DD-MM-YYYY` string | `.dt.strftime('%d-%m-%Y').fillna("")` |

---

## Inspección rápida del Excel para debugging

```python
import pandas as pd

path = "dato/archivo.xlsx"
xl   = pd.ExcelFile(path)
print("Hojas:", xl.sheet_names)

df = pd.read_excel(path, sheet_name="Consolidado")
print("Columnas:", list(df.columns))
print("Filas:", len(df))
print("NaN por columna:")
print(df.isnull().sum()[df.isnull().sum() > 0])
print("\nMuestra fila 0:")
print(df.iloc[0].to_dict())
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| Servidor retorna `[]` sin error | Ruta hardcodeada apunta al PC del desarrollador original | Usar `BASE_DIR` relativo |
| `KeyError: 'Hoja1'` | El nombre de la hoja no coincide | Verificar con `pd.ExcelFile(path).sheet_names` |
| `PermissionError` al escribir | Excel abierto en otro proceso | Cerrar el archivo antes de guardar |
| Columna con serial numérico en vez de fecha | Excel guardó como número | Convertir en JS: `(serial-25569)*86400*1000` |
| `NaN` en JSON causa error de parseo | pandas no reemplazó todos los nulos | Usar `df.where(pd.notnull(df), "")` antes de `jsonify` |
