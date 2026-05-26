---
description: Patrón para parsear texto/datos no estructurados en múltiples capas usando @dataclass como contenedores tipados, asdict() para serialización, y método to_dict() explícito. Usar cuando haya que extraer datos de texto libre (correos, reportes, logs), estructurarlos, y exportar a pandas/Excel/JSON.
---

Patrón consolidado para pipelines de parseo usados en proyectos de análisis Enel (correos de fallas MT/BT).

## Dependencias

```python
from dataclasses import dataclass, asdict, field
import re
from datetime import date, timedelta
```

Solo librería estándar.

---

## Dataclass como contenedor de un registro parseado

```python
@dataclass
class MTItem:
    # Metadatos del correo
    fecha_correo:        str = ""
    tipo_registro:       str = ""   # EVENTO | TICKET_TURNO | PENDIENTE_VIGENTE
    seccion_origen:      str = ""

    # Campos extraídos por regex
    ticket:              str = ""
    alimentador:         str = ""
    se:                  str = ""
    comuna:              str = ""
    descripcion:         str = ""
    causa:               str = ""
    obs:                 str = ""
    estado:              str = ""
    clientes_afectados:  str = ""
    responsable:         str = ""
    responsable_raw:     str = ""   # texto original sin resolver

    # Campos enriquecidos por lookup externo
    alimentador_limpio:  str = ""
    se_limpio:           str = ""
    comuna_limpia:       str = ""
    codigo_alim:         str = ""

    def to_dict(self) -> dict:
        return asdict(self)
```

**Convención:** campos `_raw` guardan el texto original; campos `_limpio` guardan el valor normalizado por lookup. Facilita debugging.

---

## Función de parseo que retorna list[dict]

```python
PAT_DF = re.compile(r"\bDF\d{12}\b", re.IGNORECASE)

def parse_mt(sections: dict, fecha_correo: date, cleaner) -> list[dict]:
    """
    Parsea el bloque de Media Tensión y retorna lista de dicts.
    sections: salida de segment_email() — dict con claves mt_turno_eventos, mt_pendientes, etc.
    cleaner:  instancia de AlimentadorCleaner para enriquecer alimentador/se/comuna.
    """
    items: list[MTItem] = []

    # Procesar cada bloque de sección
    for linea in _split_eventos(sections.get("mt_turno_eventos", "")):
        item = _parse_evento(linea, fecha_correo, cleaner)
        if item:
            items.append(item)

    for linea in _split_pendientes(sections.get("mt_pendientes", "")):
        item = _parse_pendiente(linea, fecha_correo, cleaner)
        if item:
            items.append(item)

    return [i.to_dict() for i in items]


def _parse_evento(bloque: str, fecha_correo: date, cleaner) -> MTItem | None:
    """Parsea un bloque estructurado EVENTO. Retorna None si no tiene ticket."""
    ticket_m = PAT_DF.search(bloque)
    if not ticket_m:
        return None

    item = MTItem(
        fecha_correo  = str(fecha_correo),
        tipo_registro = "EVENTO",
        seccion_origen= "mt_turno_eventos",
        ticket        = ticket_m.group(0).upper(),
        fecha_evento  = str(fecha_correo - timedelta(days=1)),
    )

    # Extraer campos etiquetados
    item.descripcion       = _extract_label(bloque, "EVENTO")
    item.causa             = _extract_label(bloque, "CAUSA")
    item.obs               = _extract_label(bloque, "OBS")
    item.clientes_afectados= _extract_label(bloque, "CLIENTES AFECTADOS")
    item.estado            = _extract_label(bloque, "ESTADO")
    item.alimentador       = _extract_alimentador(bloque)
    item.responsable_raw, item.responsable = _extract_responsable(bloque)

    # Enriquecer con lookup
    if cleaner and item.alimentador:
        resultado = cleaner.limpiar_fila(item.alimentador, item.se)
        item.alimentador_limpio = resultado["alimentador_limpio"]
        item.se_limpio          = resultado["se_limpio"]
        item.comuna_limpia      = resultado["comuna_limpia"]
        item.codigo_alim        = resultado["codigo_alim"]

    return item
```

---

## Extracción de campos etiquetados (patrón genérico)

```python
# Etiquetas conocidas para cortar en el siguiente campo
_LABELS = [
    "EVENTO", "CAUSA", "OBS", "TICKET", "CLIENTES AFECTADOS",
    r"ACTUACI[OÓ]N", "ESTADO", "Acciones", "Responsable",
]
_LABELS_PAT = "|".join(_LABELS)

def _extract_label(text: str, label: str) -> str:
    """
    Extrae el valor de un campo etiquetado hasta el siguiente campo.
    Ej: "CAUSA: Falla en cable\nOBS: ..." → "Falla en cable"
    """
    pattern = rf"(?i)^\s*{re.escape(label)}\s*[:\-]\s*(.+?)(?=\s*(?:{_LABELS_PAT})\s*[:\-]|\Z)"
    m = re.search(pattern, text, re.DOTALL | re.MULTILINE)
    return m.group(1).strip() if m else ""
```

---

## Múltiples dataclasses por sección

```python
@dataclass
class BTNovedad:
    uo:                  str = ""
    ticket:              str = ""
    alimentador:         str = ""
    alimentador_limpio:  str = ""
    descripcion:         str = ""
    estado:              str = ""
    responsable:         str = ""
    nivel_tension:       str = "BT"   # fijo para BT

    def to_dict(self) -> dict:
        return asdict(self)


def parse_bt(sections: dict, fecha_correo: date, cleaner) -> tuple[list, list, list, list]:
    """Retorna 4 listas: novedades, alto_tmi, operaciones_td, fallas_relevantes."""
    bt_novedades     = _parse_bt_novedades(sections.get("bt_full", ""), fecha_correo, cleaner)
    bt_alto_tmi      = _parse_bt_alto_tmi(sections.get("bt_full", ""), fecha_correo)
    bt_operaciones   = _parse_bt_operaciones(sections.get("bt_full", ""), fecha_correo, cleaner)
    fallas_relevantes= _parse_fallas_relevantes(sections.get("bt_full", ""), fecha_correo)
    return (
        [i.to_dict() for i in bt_novedades],
        [i.to_dict() for i in bt_alto_tmi],
        [i.to_dict() for i in bt_operaciones],
        [i.to_dict() for i in fallas_relevantes],
    )
```

---

## Integración con pandas

```python
import pandas as pd

def items_to_dataframe(items: list[dict], columns_order: list[str] | None = None) -> pd.DataFrame:
    """Convierte lista de dicts (salida de parser) a DataFrame con columnas ordenadas."""
    if not items:
        return pd.DataFrame()
    df = pd.DataFrame(items)
    if columns_order:
        extras = [c for c in df.columns if c not in columns_order]
        df = df[columns_order + extras]
    return df
```

---

## Notas

- Todos los campos del dataclass deben tener valor por defecto (`str = ""`), para que la creación parcial sea válida.
- `asdict()` convierte recursivamente dataclasses anidados — útil si hay sub-estructuras.
- El campo `responsable_raw` es crítico para debug: permite ver qué extrajiste antes de resolver.
- El patrón `_extract_label` con lookahead de `_LABELS_PAT` asegura que el corte sea en la siguiente etiqueta conocida, no en el final del texto.
- Para campos con acento en la etiqueta (ej. `ACTUACIÓN`), usar `re.escape()` + variantes `[OÓ]`.
