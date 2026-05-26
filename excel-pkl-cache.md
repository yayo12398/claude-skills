---
description: Patrón para acelerar lecturas de archivos Excel grandes con caché .pkl invalidado por mtime. Usar cuando el usuario lea el mismo .xlsx repetidamente en un proceso, necesite reducir tiempos de carga en análisis iterativos, o trabaje con archivos Excel de varias hojas que no cambian entre ejecuciones.
---

Patrón consolidado de caché `.pkl` para lecturas Excel usado en proyectos de análisis Enel Chile.

## Por qué usar esto

`pd.read_excel()` sobre un `.xlsx` de 50k filas puede tardar 10–30 segundos.
`pd.read_pickle()` sobre el mismo dato serializado tarda < 1 segundo.
La caché se invalida automáticamente si el `.xlsx` es más nuevo que el `.pkl`.

---

## Patrón para archivo completo (una hoja)

```python
def _leer_excel_con_cache(path: str) -> pd.DataFrame:
    base, _ = os.path.splitext(path)
    cache = base + ".pkl"

    # Si el cache existe y es más nuevo o igual que el Excel, usarlo
    if os.path.exists(cache) and os.path.getmtime(cache) >= os.path.getmtime(path):
        return pd.read_pickle(cache)

    df = pd.read_excel(path)
    df.to_pickle(cache)
    return df
```

Convención de nombre: `archivo.xlsx` → `archivo.pkl` (mismo directorio).

---

## Patrón para hoja específica

```python
def _leer_excel_hoja_con_cache(ruta_excel: str, hoja: str) -> pd.DataFrame:
    cache = ruta_excel.replace(".xlsx", f"__{hoja}.pkl")

    if os.path.exists(cache):
        try:
            return pd.read_pickle(cache)
        except Exception as e:
            print(f"[WARN] Cache corrupto/incompatible: {cache} -> {e}. Se regenerará.")
            try:
                os.remove(cache)
            except Exception:
                pass  # si está bloqueado (otro proceso), continuar igual

    df = pd.read_excel(ruta_excel, sheet_name=hoja)
    try:
        df.to_pickle(cache)
    except Exception as e:
        print(f"[WARN] No se pudo escribir cache {cache}: {e}")
    return df
```

Convención de nombre: `archivo.xlsx` + hoja `Datos` → `archivo__Datos.pkl`.

**Diferencia con el patrón de archivo completo:** la hoja no tiene mtime propio (el Excel es un zip),
por eso se confía en que el `.pkl` existe y es válido. Si el Excel cambia, eliminar el `.pkl` manualmente
o añadir validación por mtime del `.xlsx`.

---

## Uso típico

```python
# En cargar_datos_mensual():
retim_eventos  = _leer_excel_hoja_con_cache(ruta_retim, "retim_eventos")
retim_maniobras = _leer_excel_hoja_con_cache(ruta_retim, "retim_maniobras")
cuadrilla      = _leer_excel_con_cache(ruta_cuadrilla)
```

---

## Cuándo NO usar

- El archivo Excel cambia en cada ejecución (datos en tiempo real, reportes recientes).
- El proceso corre en un servidor compartido donde múltiples usuarios podrían sobreescribir el cache.
- El `.pkl` puede quedar desactualizado silenciosamente si el Excel se actualiza sin cambiar su mtime
  (ej. sistemas que copian archivos preservando timestamps).

---

## Compatibilidad de versiones

El formato `.pkl` de pandas puede ser incompatible entre versiones mayores.
Si se actualiza pandas, borrar los `.pkl` existentes para forzar regeneración:

```bash
find . -name "*.pkl" -delete
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `UnpicklingError` | `.pkl` generado con otra versión de pandas/numpy | Eliminar el `.pkl` y releer desde Excel |
| Cache no se invalida | El Excel se reemplazó pero el mtime quedó igual | Tocar el mtime: `os.utime(path, None)` o borrar el `.pkl` |
| `PermissionError` al escribir `.pkl` | Archivo bloqueado por Excel abierto | Capturar excepción e ignorar (se usará el cache previo) |
| Memoria insuficiente | `.pkl` de varios GB cargado en RAM | Leer solo las columnas necesarias: `pd.read_excel(path, usecols=[...])` |
