---
description: Patrón para mantener un repositorio histórico Excel con upsert por clave primaria. Cubre lectura de todas las hojas, upsert por IDA (insert nuevos + update existentes), recálculo de columnas derivadas (ej. FRECUENCIA), ordenamiento por fecha, y reescritura preservando otras hojas. Usar cuando el proyecto necesite un Excel maestro acumulativo que se actualice diariamente sin duplicar filas.
---

Patrón de repositorio Excel con upsert incremental por clave primaria usando pandas + openpyxl.

## Dependencias

```python
import pandas as pd
import os, shutil
from datetime import datetime
from typing import Dict, Optional, Tuple
```

Instalar: `pip install pandas openpyxl`

---

## Cargar todas las hojas del Excel

```python
def _load_excel_sheets(path: str) -> Dict[str, pd.DataFrame]:
    """Carga todas las hojas. Si el archivo no existe, retorna dict vacío."""
    if not os.path.exists(path):
        return {}
    xls = pd.ExcelFile(path)
    return {sh: pd.read_excel(xls, sheet_name=sh) for sh in xls.sheet_names}
```

---

## Detectar hoja principal automáticamente

```python
def _detect_main_sheet(sheets: Dict[str, pd.DataFrame], preferred: str = "retim_eventos_fmt") -> Optional[str]:
    if not sheets:
        return None
    if preferred in sheets:
        return preferred
    for sh, df in sheets.items():
        if isinstance(df, pd.DataFrame) and "IDA" in df.columns:
            return sh
    return next(iter(sheets.keys()))
```

---

## Upsert por clave primaria

```python
def _upsert_by_ida(
    repo_df: pd.DataFrame,
    nuevos_df: pd.DataFrame,
    *,
    id_col: str = "IDA",
    exclude_update_cols: Tuple[str, ...] = ("FRECUENCIA",),
) -> Tuple[pd.DataFrame, int, int]:
    """
    Upsert por clave primaria.
    - Filas nuevas (IDA no existe en repo): se insertan.
    - Filas existentes (IDA ya está): se actualizan todas las columnas excepto las excluidas.
    - Columnas excluidas (ej. FRECUENCIA): no se sobreescriben porque se recalculan aparte.
    Retorna: (df_actualizado, n_insertados, n_actualizados)
    """
    if nuevos_df is None or nuevos_df.empty:
        return repo_df.copy() if repo_df is not None else pd.DataFrame(), 0, 0

    repo_df = repo_df.copy() if repo_df is not None else pd.DataFrame()

    def _norm_id(s: pd.Series) -> pd.Series:
        return s.astype(str).str.strip().replace({"": pd.NA})

    nuevos = nuevos_df.copy()
    nuevos[id_col] = _norm_id(nuevos[id_col])
    nuevos = nuevos.dropna(subset=[id_col]).drop_duplicates(subset=[id_col], keep="last")

    if repo_df.empty:
        return nuevos, len(nuevos), 0

    repo = repo_df.copy()
    repo[id_col] = _norm_id(repo[id_col])
    repo = repo.dropna(subset=[id_col])

    repo  = repo.set_index(id_col, drop=False)
    nuevos = nuevos.set_index(id_col, drop=False)

    ids_repo   = set(repo.index.astype(str).tolist())
    ids_new    = set(nuevos.index.astype(str).tolist())
    ids_insert = sorted(ids_new - ids_repo)
    ids_update = sorted(ids_new & ids_repo)

    # Actualizar existentes (columnas comunes, excluyendo las protegidas)
    update_cols = [c for c in nuevos.columns if c in repo.columns and c not in exclude_update_cols]
    if update_cols and ids_update:
        repo.loc[ids_update, update_cols] = nuevos.loc[ids_update, update_cols]

    # Insertar nuevas (crear columnas faltantes en repo)
    for c in nuevos.columns:
        if c not in repo.columns:
            repo[c] = pd.NA

    if ids_insert:
        repo = pd.concat([repo, nuevos.loc[ids_insert, repo.columns]], axis=0)

    repo = repo.reset_index(drop=True)
    return repo, len(ids_insert), len(ids_update)
```

---

## Recalcular columna derivada (FRECUENCIA por alimentador)

```python
def _alim_key(df: pd.DataFrame) -> pd.Series:
    """Clave de alimentador: prefiere CODIGO_ALIM; cae a ALIM."""
    if "CODIGO_ALIM" in df.columns and df["CODIGO_ALIM"].notna().any():
        key = df["CODIGO_ALIM"].fillna("").astype(str).str.strip()
        if "ALIM" in df.columns:
            alim = df["ALIM"].fillna("").astype(str).str.strip()
            key = key.where(key.ne(""), alim)
        return key
    if "ALIM" in df.columns:
        return df["ALIM"].fillna("").astype(str).str.strip()
    return pd.Series([""] * len(df), index=df.index)


def _recompute_frecuencia(df: pd.DataFrame) -> pd.DataFrame:
    """Recalcula FRECUENCIA como conteo histórico por clave de alimentador."""
    if df is None or df.empty:
        return df
    key = _alim_key(df)
    freq = key.groupby(key).transform("size")
    freq = pd.to_numeric(freq, errors="coerce").fillna(0).astype("int64")
    freq = freq.where(key.ne(""), 0)   # clave vacía → frecuencia 0
    df = df.copy()
    df["FRECUENCIA"] = freq
    return df
```

---

## Función principal: actualizar repositorio

```python
def actualizar_repositorio_excel(
    *,
    repo_path: str,
    df_nuevos: pd.DataFrame,
    sheet_name: Optional[str] = None,
    backup: bool = True,
) -> Dict[str, object]:
    """
    Lee el Excel maestro, hace upsert, recalcula derivadas y reescribe.
    Preserva todas las hojas que no sean la principal.
    Retorna dict con n_insertados, n_actualizados, n_total.
    """
    if df_nuevos is None or df_nuevos.empty:
        return {"changed": False, "n_insertados": 0, "n_actualizados": 0, "n_total": None}

    os.makedirs(os.path.dirname(repo_path) or ".", exist_ok=True)
    sheets = _load_excel_sheets(repo_path)
    main_sheet = sheet_name or _detect_main_sheet(sheets) or "retim_eventos_fmt"
    repo_df = sheets.get(main_sheet, pd.DataFrame())

    updated_df, n_ins, n_upd = _upsert_by_ida(repo_df, df_nuevos)
    updated_df = _recompute_frecuencia(updated_df)

    # Ordenar por fecha descendente
    if "FECHA_INICIO" in updated_df.columns:
        dt = pd.to_datetime(updated_df["FECHA_INICIO"], errors="coerce", dayfirst=True)
        updated_df = updated_df.assign(_dt=dt).sort_values("_dt", ascending=False).drop(columns=["_dt"])

    # Backup solo si hubo cambios
    if backup and os.path.exists(repo_path) and (n_ins + n_upd) > 0:
        ts = datetime.now().strftime("%Y%m%d_%H%M%S")
        shutil.copy2(repo_path, repo_path.replace(".xlsx", f".bak_{ts}.xlsx"))

    # Reescritura preservando otras hojas
    sheets[main_sheet] = updated_df
    with pd.ExcelWriter(repo_path, engine="openpyxl") as writer:
        for sh, df in sheets.items():
            if df is None or not isinstance(df, pd.DataFrame):
                continue
            df.to_excel(writer, sheet_name=sh, index=False)

    return {
        "repo_path": repo_path,
        "changed": (n_ins + n_upd) > 0,
        "n_insertados": n_ins,
        "n_actualizados": n_upd,
        "n_total": int(len(updated_df)),
        "main_sheet": main_sheet,
    }
```

---

## Backfill: cargar eventos históricos desde múltiples Excel

```python
import glob

def backfill_desde_archivos(
    repo_path: str,
    patron_archivos: str,           # ej. "salidas/*.xlsx"
    hojas_buscar: list[str] = None, # ej. ["eventos_dia", "eventos_30d"]
    id_col: str = "IDA",
) -> None:
    """
    Recorre archivos diarios, extrae todas las filas con IDA no presente en el repo
    y hace un upsert masivo. Útil cuando el repo quedó desactualizado por días sin ejecución.
    """
    if hojas_buscar is None:
        hojas_buscar = ["eventos_dia", "eventos_7d", "eventos_30d"]

    sheets = _load_excel_sheets(repo_path)
    main_sheet = _detect_main_sheet(sheets) or "retim_eventos_fmt"
    ids_repo = set(sheets.get(main_sheet, pd.DataFrame()).get(id_col, pd.Series()).astype(str).str.strip())

    faltantes_por_ida = {}
    for arch in sorted(glob.glob(patron_archivos)):
        xls = pd.ExcelFile(arch)
        for sh in hojas_buscar:
            if sh not in xls.sheet_names:
                continue
            df = pd.read_excel(xls, sheet_name=sh)
            if id_col not in df.columns:
                continue
            df[id_col] = df[id_col].astype(str).str.strip()
            for _, row in df[~df[id_col].isin(ids_repo)].iterrows():
                if row[id_col] not in faltantes_por_ida:
                    faltantes_por_ida[row[id_col]] = row

    if faltantes_por_ida:
        df_backfill = pd.DataFrame(list(faltantes_por_ida.values()))
        res = actualizar_repositorio_excel(repo_path=repo_path, df_nuevos=df_backfill, backup=True)
        print(f"Backfill: +{res['n_insertados']} insertados | total={res['n_total']}")
    else:
        print("Backfill: sin eventos nuevos.")
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `KeyError: 'IDA'` al hacer upsert | Hoja principal no tiene columna IDA | Verificar `_detect_main_sheet` o pasar `sheet_name` explícito |
| Filas duplicadas tras concat | IDA normalizada difiere por espacios | `str.strip()` antes de indexar |
| `PermissionError` al escribir | Excel abierto en otro proceso | Cerrar el archivo antes de ejecutar |
| FRECUENCIA siempre 1 | Clave de alimentador vacía o inconsistente | Revisar `_alim_key`: CODIGO_ALIM vacío cae a ALIM |
| Backup acumulado innecesario | Backup incondicional | Solo hacer backup cuando `n_ins + n_upd > 0` |
