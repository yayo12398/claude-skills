---
description: Patrones regex para parsear texto no estructurado en español: acentos en clases de caracteres, meses en español, búsqueda de primera ancla entre múltiples patrones, segmentación por secciones, lookahead/lookbehind, y normalización de saltos de línea Windows. Usar cuando haya que extraer datos de correos, reportes o logs en español con estructura variable.
---

Patrones consolidados para parsing de texto en español usados en proyectos Enel (correos de fallas eléctricas).

## Dependencias

```python
import re
```

Solo librería estándar.

---

## Normalización base (saltos de línea Windows y espacios)

```python
def normalize_text(text: str) -> str:
    """Normaliza saltos de línea y elimina espacios trailing por línea."""
    if not text:
        return ""
    text = text.replace("\r\n", "\n").replace("\r", "\n")
    text = "\n".join(line.rstrip() for line in text.split("\n"))
    return text.strip()
```

---

## Acentos en regex

```python
# Patrón explícito para caracteres con tilde
r"Condici[oó]n"        # o o ó
r"Tensi[oó]n"
r"Novedades\s+m[aá]s"
r"Actuaci[oó]n"
r"Duraci[oó]n"
r"N[uú]mero"
r"F[aá]cil"

# En clases de caracteres: incluir versión con y sin tilde
r"[a-záéíóúüñA-ZÁÉÍÓÚÜÑ]+"   # palabra en español completo
r"[A-ZÁÉÍÓÚÜÑ][a-záéíóúüñ]+" # Palabra Con Mayúscula Inicial

# Alternativa: normalizar antes de comparar
import unicodedata
def sin_tildes(texto: str) -> str:
    return ''.join(
        c for c in unicodedata.normalize('NFD', texto)
        if unicodedata.category(c) != 'Mn'
    )
```

---

## Meses en español

```python
MESES_ES = {
    "enero":1, "febrero":2, "marzo":3, "abril":4,
    "mayo":5, "junio":6, "julio":7, "agosto":8,
    "septiembre":9, "octubre":10, "noviembre":11, "diciembre":12,
}

PAT_FECHA_ES = re.compile(
    r"(\d{1,2})\s+de\s+(enero|febrero|marzo|abril|mayo|junio|julio|agosto|"
    r"septiembre|octubre|noviembre|diciembre)\s+(?:de\s+)?(\d{4})",
    re.IGNORECASE
)

def parse_fecha_es(texto: str) -> date | None:
    """Extrae fecha de texto como '14 de marzo de 2026'."""
    from datetime import date
    m = PAT_FECHA_ES.search(texto)
    if not m:
        return None
    dia, mes_str, anio = int(m.group(1)), m.group(2).lower(), int(m.group(3))
    mes = MESES_ES.get(mes_str)
    if not mes:
        return None
    return date(anio, mes, dia)


# Días de la semana (para filtrar líneas de día)
PAT_DIA_SEMANA = re.compile(
    r"^(LUNES|MARTES|MI[EÉ]RCOLES|JUEVES|VIERNES|S[AÁ]BADO|DOMINGO)",
    re.IGNORECASE | re.MULTILINE
)
```

---

## Búsqueda de primera ancla entre múltiples patrones

```python
def find_first(patterns: list[str], text: str):
    """
    Retorna (start_index, match_obj, pattern) del primer match (menor índice).
    Útil para detectar qué sección aparece primero en un texto con estructura variable.
    """
    best = None
    for p in patterns:
        m = re.search(p, text)
        if not m:
            continue
        if best is None or m.start() < best[0]:
            best = (m.start(), m, p)
    return best  # None si ningún patrón hace match


# Uso para segmentar secciones
anchor_patterns = {
    "sec1": [r"(?im)^\s*1\.\-\s*.+$", r"(?im)\b1\.\-\s+Condici[oó]n\b"],
    "sec2": [r"(?im)^\s*2\.\-\s*.+$", r"(?im)\b2\.\-\s+Novedades\b"],
    "mt":   [r"(?im)^\s*Media\s+Tensi[oó]n\s*$"],
    "bt":   [r"(?im)^\s*Baja\s+Tensi[oó]n\s*$"],
}

anchors = {}
for k, pats in anchor_patterns.items():
    hit = find_first(pats, text)
    if hit:
        anchors[k] = hit[1]  # match_obj
```

---

## Segmentación: extraer bloque entre dos anclas

```python
def extract_between(text: str, start_m, end_m=None) -> str:
    """Extrae texto desde el fin del match de inicio hasta el inicio del match de fin."""
    start = start_m.end()
    end   = end_m.start() if end_m else len(text)
    return text[start:end].strip()
```

---

## Lookahead para separar bloques repetidos

```python
# Separar bloques EVENTO usando lookahead (sin consumir el separador)
PAT_EVENTO_SEP = re.compile(
    r"(?=^\s*EVENTO\s*[:\-])",
    re.MULTILINE | re.IGNORECASE
)
bloques = PAT_EVENTO_SEP.split(texto_mt)

# Separar por UO usando lookahead (no consume la línea UO)
UOS_CONOCIDAS = ["Chacabuco", "Pac[ií]fico", "Cordillera", "Florida"]
uo_pattern = "|".join(UOS_CONOCIDAS)
PAT_UO = re.compile(
    rf"(?=^\s*UO\s+(?:{uo_pattern})\b)",
    re.MULTILINE | re.IGNORECASE
)
bloques_uo = PAT_UO.split(texto_bt)
```

---

## Extracción de ticket DF

```python
PAT_DF = re.compile(r"\bDF\d{12}\b", re.IGNORECASE)

def extract_ticket(text: str) -> str:
    """Extrae el primer ticket DF123456789012 del texto."""
    m = PAT_DF.search(text)
    return m.group(0).upper() if m else ""

def extract_all_tickets(text: str) -> list[str]:
    return [m.group(0).upper() for m in PAT_DF.finditer(text)]
```

---

## Corte de firma

```python
def cut_signature(text: str) -> tuple[str, bool]:
    """Corta el texto en la primera firma encontrada. Retorna (texto_cortado, fue_cortado)."""
    sig_patterns = [
        r"(?im)^\s*Atte\.,?\s*$",
        r"(?im)^\s*Atte\.,?\s+",
        r"(?im)^\s*Atentamente[:,]?\s*$",
        r"(?im)^\s*Saludos[:,]?\s*$",
        r"(?im)^\s*Enel\s+Distribuci[oó]n\s*$",
    ]
    hit = find_first(sig_patterns, text)
    if not hit:
        return text, False
    idx = hit[0]
    return text[:idx].rstrip(), True
```

---

## Notas

- Usar `re.IGNORECASE | re.MULTILINE` como flags por defecto en texto de correos.
- `re.DOTALL` solo cuando el patrón deba cruzar saltos de línea; no combinarlo por defecto (hace los patrones impredecibles).
- Para patrones críticos de producción, compilarlos con `re.compile()` a nivel de módulo para reutilizar el objeto compilado.
- `find_first()` es preferible a iterar `re.search()` manualmente cuando hay múltiples anclas posibles para la misma sección.
- Los patrones con tildes explícitas (`[oó]`) son más seguros que normalizar el texto, porque preservan el original para mostrar en reportes.
