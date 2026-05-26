---
description: Patrón para exportar DataFrames de pandas a Excel con múltiples hojas usando openpyxl. Usar cuando el usuario necesite generar archivos Excel adjuntos en reportes, separar datos en hojas temáticas, o entender cómo estructurar salidas Excel desde Python.
---

Patrón para generar archivos Excel desde pandas con múltiples hojas.

## Dependencias

```python
import pandas as pd
import os
```

Instalar: `pip install openpyxl`

---

## ExcelWriter con múltiples hojas

```python
def exportar_excel(df_completo: pd.DataFrame, df_pendientes: pd.DataFrame, out_dir: str, nombre: str) -> str:
    path = os.path.join(out_dir, nombre)
    with pd.ExcelWriter(path, engine="openpyxl") as writer:
        df_completo.to_excel(writer,    sheet_name="todas_fallas",          index=False)
        df_pendientes.to_excel(writer,  sheet_name="pendientes_en_proceso",  index=False)
    return path
```

- `index=False` evita escribir el índice numérico de pandas como columna.
- El `with` garantiza que el archivo se cierre correctamente incluso si hay error.

---

## Patrón de archivos por tipo (usado en el proyecto)

```python
def generar_excels(df_rel: pd.DataFrame, df_no: pd.DataFrame, out_dir: str) -> list[str]:
    paths = []

    # --- Relevantes ---
    df_pend_rel = df_rel[df_rel["estado_atencion"].isin(["Pendiente", "En proceso"])].copy() \
                  if "estado_atencion" in df_rel.columns else df_rel.iloc[0:0]
    p1 = os.path.join(out_dir, "fallas_relevantes_resumen.xlsx")
    with pd.ExcelWriter(p1, engine="openpyxl") as w:
        df_rel.to_excel(w, sheet_name="todas_fallas", index=False)
        df_pend_rel.to_excel(w, sheet_name="pendientes_en_proceso", index=False)
    paths.append(p1)

    # --- No relevantes ---
    df_pend_no = df_no[df_no["estado_atencion"].isin(["Pendiente", "En proceso"])].copy() \
                 if "estado_atencion" in df_no.columns else df_no.iloc[0:0]
    p2 = os.path.join(out_dir, "fallas_no_relevantes_resumen.xlsx")
    with pd.ExcelWriter(p2, engine="openpyxl") as w:
        df_no.to_excel(w, sheet_name="todas_fallas", index=False)
        df_pend_no.to_excel(w, sheet_name="pendientes_en_proceso", index=False)
    paths.append(p2)

    # --- Consolidado local (no se adjunta al correo) ---
    df_all = pd.concat([
        df_rel.assign(TIPO_FALLA="RELEVANTE"),
        df_no.assign(TIPO_FALLA="NO RELEVANTE"),
    ], ignore_index=True, sort=False)
    p3 = os.path.join(out_dir, "consolidado.xlsx")
    with pd.ExcelWriter(p3, engine="openpyxl") as w:
        df_all.to_excel(w, sheet_name="todas_fallas", index=False)

    # OJO: p3 NO se agrega a paths → no se adjunta
    return paths
```

---

## Filtrar por estado antes de exportar

```python
ESTADOS_ACTIVOS = ["Pendiente", "En proceso"]

df_pendientes = df[df["estado_atencion"].isin(ESTADOS_ACTIVOS)].copy() \
                if "estado_atencion" in df.columns else df.iloc[0:0].copy()
```

---

## Combinar múltiples DataFrames en un Excel

```python
df_consolidado = pd.concat([df_a, df_b], ignore_index=True, sort=False)
# sort=False preserva el orden original de columnas (no ordena alfabéticamente)
```

---

## Carpeta de salida con timestamp

```python
from datetime import datetime

out_dir = os.path.join("salidas", datetime.now().strftime("%Y%m%d_%H%M%S"))
os.makedirs(out_dir, exist_ok=True)
```

Estructura resultante:
```
salidas/
└── 20260423_143022/
    ├── fallas_relevantes_resumen.xlsx
    ├── fallas_no_relevantes_resumen.xlsx
    └── consolidado.xlsx   ← solo local, no adjunto
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `ModuleNotFoundError: openpyxl` | No instalado | `pip install openpyxl` |
| `PermissionError` | El archivo Excel está abierto | Cerrar el Excel antes de ejecutar |
| Columnas desordenadas al concat | `sort=True` por defecto | Usar `sort=False` |
| Hoja con nombre muy largo | Excel limita a 31 caracteres | Acortar el `sheet_name` |
| Índice numérico en primera columna | `index=True` por defecto | Usar `index=False` siempre |
