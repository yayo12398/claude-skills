---
description: Patrón para generar gráficos Chart.js interactivos desde Python e incrustarlos en un informe HTML autónomo. Cubre serialización JSON con callbacks JS, barras coloreadas por estado, barra de peor caso destacada, gráfico de cargabilidad de trafo, y tablas colapsables. Usar cuando el informe HTML no depende de imágenes estáticas y necesita tooltips interactivos y hover.
---

Patrón para incrustar gráficos Chart.js 4.x en informes HTML generados desde Python.

## Por qué Chart.js en vez de matplotlib/Plotly

- **Sin imágenes pesadas**: el gráfico se renderiza en el navegador con datos JSON livianos.
- **Interactivo**: tooltips al hover, zoom, leyenda clickeable.
- **Autónomo**: CDN en `<script>`, sin servidor de imágenes.
- Diferencia con Plotly: Chart.js es más liviano y su API de configuración es más directa para gráficos de barras coloreadas por condición.

---

## Estructura básica del bloque HTML

```python
import json

_CHARTJS_CDN = "https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"

def _cjs_bloque(cfg: dict, cid: str, altura: int = 200) -> str:
    """Genera un bloque HTML con un gráfico Chart.js."""
    cfg_str = json.dumps(cfg, ensure_ascii=False)
    return (
        f'<div style="position:relative;height:{altura}px;margin-bottom:1rem">'
        f'<canvas id="{cid}"></canvas></div>'
        f'<script>'
        f'(function(){{'
        f'  var ctx = document.getElementById("{cid}").getContext("2d");'
        f'  new Chart(ctx, {cfg_str});'
        f'}})();'
        f'</script>'
    )
```

**Regla crítica**: el canvas DEBE estar en un `div` con `position:relative` y altura fija en px.
En `options` siempre poner `"maintainAspectRatio": false` para que Chart.js respete esa altura.
Sin esto, el ResizeObserver de Chart.js entra en loop y el gráfico se encoge progresivamente.

---

## Callbacks JS en configuración Python (PCT_CALLBACK)

`json.dumps()` no serializa funciones. Para callbacks (ej: formatear eje Y con `%`) usar un placeholder y reemplazar post-serialización:

```python
cfg = {
    "type": "bar",
    "options": {
        "scales": {
            "y": {
                "ticks": { "callback": "PCT_CALLBACK" }
            }
        }
    }
}
cfg_str = json.dumps(cfg, ensure_ascii=False)
cfg_str = cfg_str.replace('"PCT_CALLBACK"', 'function(v){return v+"%"}')
```

El placeholder debe ser un string único que no aparezca en los datos reales.

---

## Barras coloreadas por estado (viable / prealerta / crítico)

```python
COLORES = {
    "viable":    ("rgba( 76,175, 80,0.7)", "rgba( 56,142, 60,1)"),
    "prealerta": ("rgba(255,152,  0,0.7)", "rgba(245,124,  0,1)"),
    "critico":   ("rgba(244, 67, 54,0.7)", "rgba(211, 47, 47,1)"),
    "sin_datos": ("rgba(180,180,180,0.5)", "rgba(120,120,120,1)"),
}

def _colores_estado(tabla: list[dict], key_estado: str) -> tuple[list, list]:
    """Retorna (bg_colors, border_colors) según el estado de cada fila."""
    bg, brd = [], []
    for row in tabla:
        c = COLORES.get(row.get(key_estado, "sin_datos"), COLORES["sin_datos"])
        bg.append(c[0]); brd.append(c[1])
    return bg, brd
```

---

## Destacar peor mes (barra completamente roja sólida)

```python
def _destacar_peor(bg_col: list, brd_col: list, tabla: list, key_metrica: str):
    """
    Reemplaza el color del mes con mayor valor de key_metrica por rojo sólido.
    Retorna (bg_final, brd_final, brd_widths).
    """
    valores = [r.get(key_metrica) for r in tabla]
    worst_idx = max(range(len(valores)), key=lambda i: valores[i] if valores[i] is not None else -1)
    bg_final  = [("rgba(180,0,0,0.85)" if i == worst_idx else c) for i, c in enumerate(bg_col)]
    brd_final = [("rgba(140,0,0,1)"    if i == worst_idx else c) for i, c in enumerate(brd_col)]
    brd_width = [2 if i == worst_idx else 1 for i in range(len(tabla))]
    return bg_final, brd_final, brd_width
```

---

## Gráfico de cargabilidad con líneas de referencia

```python
def _cjs_cargabilidad(tabla: list[dict], trafo_label: str, cid: str) -> str:
    meses   = [r["mes"]           for r in tabla]
    antes   = [r.get("uso_antes_pct")   for r in tabla]
    despues = [r.get("uso_despues_pct") for r in tabla]

    bg_col, brd_col = _colores_estado(tabla, "estado")
    bg_final, brd_final, brd_width = _destacar_peor(bg_col, brd_col, tabla, "uso_despues_pct")

    cfg = {
        "type": "bar",
        "data": {
            "labels": meses,
            "datasets": [
                {
                    "label": "FU (%) después",
                    "data": despues,
                    "backgroundColor": bg_final,
                    "borderColor": brd_final,
                    "borderWidth": brd_width,
                    "order": 2,
                },
                {
                    "label": "FU (%) antes",
                    "data": antes,
                    "type": "line",
                    "borderColor": "rgba(33,150,243,0.8)",
                    "borderDash": [4, 4],
                    "pointRadius": 2,
                    "fill": False,
                    "order": 1,
                },
                {
                    "label": "Prealerta 90%",
                    "data": [90] * len(meses),
                    "type": "line",
                    "borderColor": "rgba(255,152,0,0.6)",
                    "borderDash": [6, 3],
                    "pointRadius": 0,
                    "fill": False,
                    "order": 0,
                },
                {
                    "label": "Crítico 100%",
                    "data": [100] * len(meses),
                    "type": "line",
                    "borderColor": "rgba(244,67,54,0.6)",
                    "borderDash": [6, 3],
                    "pointRadius": 0,
                    "fill": False,
                    "order": 0,
                },
            ],
        },
        "options": {
            "maintainAspectRatio": False,
            "plugins": {
                "title": {"display": True, "text": trafo_label},
                "tooltip": {
                    "mode": "index",
                    "intersect": False,
                    # filtrar datasets de referencia del tooltip:
                    "filter": "FILTER_CALLBACK",
                },
            },
            "scales": {
                "y": {"ticks": {"callback": "PCT_CALLBACK"}}
            },
        },
    }
    cfg_str = json.dumps(cfg, ensure_ascii=False)
    cfg_str = cfg_str.replace(
        '"FILTER_CALLBACK"',
        'function(item){return item.datasetIndex < 2}'
    ).replace('"PCT_CALLBACK"', 'function(v){return v+"%"}')
    return _cjs_bloque({"type": "bar", "data": cfg["data"], "options": cfg["options"]}, cid, 220)
    # nota: pasar cfg directamente (no reconstruir) — esto es solo para ilustrar el patrón
```

**Nota**: en la práctica pasar `cfg` ya construido a `_cjs_bloque` (que llama `json.dumps`). Los callbacks se reemplazan en la string post-serialización.

---

## Tablas colapsables con `<details>`

```python
_CSS_DETAILS = """
details.bloque { margin-bottom: 1rem; border: 1px solid #ddd; border-radius: 4px; }
details.bloque > summary {
    padding: 8px 12px; cursor: pointer; font-weight: 600;
    background: #f5f5f5; user-select: none;
}
details.bloque > summary:hover { background: #e8e8e8; }
.bloque-body { padding: 12px; overflow-x: auto; }
"""

def _tabla_colapsable(titulo: str, tabla_html: str, abierta: bool = False) -> str:
    open_attr = " open" if abierta else ""
    return (
        f'<details class="bloque"{open_attr}>'
        f'<summary>{titulo}</summary>'
        f'<div class="bloque-body">{tabla_html}</div>'
        f'</details>'
    )
```

Convención: los gráficos Chart.js NO van en `<details>` — solo las tablas densas.

---

## Tabla de corrientes/FU — ancho completo

Para que una tabla con muchas columnas (una por mes) se ajuste al ancho de la página:

```python
def _tabla_html(filas_html: str, cabecera_html: str) -> str:
    return (
        '<div style="overflow-x:auto;width:100%">'
        '<table class="tabla-sim" style="width:100%">'
        f'<thead>{cabecera_html}</thead>'
        f'<tbody>{filas_html}</tbody>'
        '</table></div>'
    )
```

Sin `width:100%` en el `<table>` ni en el wrapper, la tabla se ajusta al contenido (demasiado estrecha).

---

## Estructura de un informe HTML autónomo completo

```python
def generar_reporte(datos: dict, ruta_salida: str) -> None:
    grafico1 = _cjs_cargabilidad(datos["tabla"], "Trafo Norte", "c1")
    tabla1   = _tabla_colapsable("Detalle mensual", _tabla_mensual_html(datos["tabla"]))

    html = f"""<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Informe {datos['titulo']}</title>
  <script src="{_CHARTJS_CDN}"></script>
  <style>
    body {{ font-family: 'Segoe UI', sans-serif; max-width: 1100px; margin: 0 auto; padding: 1rem; }}
    {_CSS_DETAILS}
    .tabla-sim {{ border-collapse: collapse; font-size: 13px; }}
    .tabla-sim th, .tabla-sim td {{ border: 1px solid #ddd; padding: 4px 8px; }}
    .r {{ text-align: right; font-variant-numeric: tabular-nums; }}
    .c {{ text-align: center; }}
  </style>
</head>
<body>
  <h1>{datos['titulo']}</h1>
  {grafico1}
  {tabla1}
</body>
</html>"""

    with open(ruta_salida, "w", encoding="utf-8") as f:
        f.write(html)
```

---

## Gráfico dual-escenario (barras + línea punteada de comparación)

Útil cuando hay dos escenarios de la misma métrica: uno realista (barras MAM) y uno conservador (línea punteada). El usuario puede ocultar la línea en la leyenda si no la necesita.

```python
def _cjs_dual(meses, vals_mam, vals_cons, estados, cn, cid):
    """
    Barras coloreadas por estado (MAM) + línea punteada gris (conservador).
    Tooltip muestra FU% + I(A) para cada dataset.
    vals_mam / vals_cons son listas de float (FU%) en el mismo orden que meses.
    """
    bg_col, brd_col = _colores_estado(
        [{"estado": e} for e in estados], "estado"
    )
    bg_final, brd_final, brd_width = _destacar_peor(bg_col, brd_col,
        [{"v": v} for v in vals_mam], "v")

    i_mam  = [round(v * cn / 100, 1) for v in vals_mam]     # A por mes (MAM)
    i_cons = round(max(vals_cons) * cn / 100, 1)             # A escalar conservador

    cfg = {
        "type": "bar",
        "data": {
            "labels": meses,
            "datasets": [
                {
                    "label": "FU Mes a mes (%)",
                    "data": vals_mam,
                    "backgroundColor": bg_final,
                    "borderColor": brd_final,
                    "borderWidth": brd_width,
                    "order": 2,
                },
                {
                    "label": "FU conservador (%)",
                    "data": vals_cons,
                    "type": "line",
                    "borderColor": "rgba(80,80,80,0.65)",
                    "borderDash": [7, 4],
                    "pointRadius": 2,
                    "fill": False,
                    "order": 1,
                },
                {
                    "label": "Prealerta 90%",
                    "data": [90] * len(meses),
                    "type": "line",
                    "borderColor": "rgba(255,152,0,0.6)",
                    "borderDash": [6, 3],
                    "pointRadius": 0,
                    "fill": False,
                    "order": 0,
                },
                {
                    "label": "Crítico 100%",
                    "data": [100] * len(meses),
                    "type": "line",
                    "borderColor": "rgba(244,67,54,0.6)",
                    "borderDash": [6, 3],
                    "pointRadius": 0,
                    "fill": False,
                    "order": 0,
                },
            ],
        },
        "options": {
            "maintainAspectRatio": False,
            "interaction": {"mode": "index", "intersect": False},
            "plugins": {
                "tooltip": {
                    "filter":    "TOOLTIP_FILTER",
                    "callbacks": {"label": "TOOLTIP_LABEL"},
                },
            },
            "scales": {"y": {"ticks": {"callback": "PCT_CALLBACK"}}},
        },
    }

    i_mam_js = json.dumps(i_mam)
    cfg_str = json.dumps(cfg, ensure_ascii=False)
    cfg_str = (
        cfg_str
        .replace('"PCT_CALLBACK"',   'function(v){return v+"%"}')
        .replace('"TOOLTIP_FILTER"', 'function(item){return item.datasetIndex<2}')
        .replace('"TOOLTIP_LABEL"',
            f'function(ctx){{'
            f'var iMam={i_mam_js};'
            f'if(ctx.datasetIndex===0)return " FU MAM: "+ctx.raw.toFixed(1)+"% — I: "+iMam[ctx.dataIndex].toFixed(1)+" A";'
            f'return " FU cons.: "+ctx.raw.toFixed(1)+"% — I: {i_cons:.1f} A";}}'
        )
    )
    return _cjs_bloque_raw(cfg_str, cid, 240)
```

Nota: `_cjs_bloque_raw` es igual a `_cjs_bloque` pero recibe la string ya serializada (con callbacks inyectados) en vez de un dict.

### Patrón para corriente en tooltip de gráficos FU

En cualquier gráfico que muestre FU (%), se puede agregar la corriente en A usando `I = FU% × CN / 100`:

```python
cn = float(trafo.get("cn_trafo") or 0)
after_label = (
    f'function(ctx){{if(ctx.datasetIndex===0)return " I ≈ "+(ctx.raw*{cn:.1f}/100).toFixed(1)+" A";}}'
    if cn else 'function(){}'
)
# En opciones del chart:
cfg["options"]["plugins"]["tooltip"]["callbacks"] = {"afterLabel": "AFTER_LABEL_CB"}
# Post json.dumps:
cfg_str = cfg_str.replace('"AFTER_LABEL_CB"', after_label)
```

---

## Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Gráfico se encoge al cargar | `maintainAspectRatio:true` por defecto | Poner `false` + altura fija en el wrapper div |
| Gráfico 0×0 en modal Bootstrap | Canvas renderizado antes de que el modal sea visible | Crear el Chart en `shown.bs.modal`, destruirlo en `hidden.bs.modal` |
| `JSON parse error` con callbacks | `json.dumps` serializa la función como string con comillas | Usar placeholder `"PCT_CALLBACK"` y `.replace()` post-serialización |
| Tooltip muestra líneas de referencia | Falta filtro en `tooltip.filter` | `function(item){return item.datasetIndex < N_datasets_principales}` |
| Tabla demasiado estrecha | `<table>` sin `width:100%` | Agregar `style="width:100%"` al `<table>` y wrapper con `overflow-x:auto` |
