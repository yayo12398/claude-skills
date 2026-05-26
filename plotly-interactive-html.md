---
description: Patrón para generar gráficos interactivos con Plotly graph_objects exportados a HTML autocontenido (offline, sin CDN). Usar cuando el usuario necesite barras apiladas con hover personalizado, líneas/regiones verticales de hitos temporales, anotaciones con coordenadas mixtas (xref="x"/yref="paper"), anti-solapamiento greedy de etiquetas, o salida con fig.write_html().
---

Patrón consolidado de Plotly `graph_objects` usado en proyectos de análisis Enel Chile.

## Dependencias

```python
import plotly.graph_objects as go
import pandas as pd
```

Instalar: `pip install plotly`

---

## Estructura mínima

```python
fig = go.Figure()
# ... agregar trazas, shapes, anotaciones
fig.update_layout(...)
fig.write_html(ruta, auto_open=False)  # HTML offline sin CDN
```

---

## Barras apiladas con hover personalizado

```python
customdata = [
    [bt, mt, f.strftime("%Y-%m-%d %H:%M:%S"), equipo, desc]
    for bt, mt, f, equipo, desc in zip(bt_vals, mt_vals, fechas, eq_vals, desc_vals)
]
_hover = (
    "<b>%{customdata[3]}</b><br>"
    "BT: %{customdata[0]:,.0f} &nbsp; MT: %{customdata[1]:,.0f}<br>"
    "Hora: %{customdata[2]}<br>"
    "Op.: %{customdata[4]}"
    "<extra></extra>"
)

for nombre, y_vals, color in [
    ("Clientes BT", bt_vals, "#3498db"),
    ("Clientes MT", mt_vals, "#95a5a6"),
]:
    fig.add_trace(go.Bar(
        x=x_vals, y=y_vals,
        name=nombre,
        marker_color=color,
        width=0.8,
        customdata=customdata,
        hovertemplate=_hover,
    ))

fig.update_layout(barmode="stack")
```

---

## Líneas verticales de hitos (vline)

```python
# Normal: línea sólida / Estimado: punteada + semitransparente
es_estimado = et in hitos_estimados  # set[str], e.g. {"T1"}
fig.add_vline(
    x=ix,  # índice numérico en el eje X
    line=dict(
        color="#f39c12",
        dash="dot" if es_estimado else "dash",
        width=2,
    ),
    opacity=0.6 if es_estimado else 1.0,
)
```

---

## Anotaciones con coordenadas mixtas

Plotly permite mezclar `xref="x"` (datos) con `yref="paper"` (fracción 0–1 del área del gráfico):

```python
fig.add_annotation(
    x=ix,          # posición en datos
    y=1.07,        # por encima del área (>1.0 = fuera del plot)
    xref="x",      # referenciado al eje de datos
    yref="paper",  # referenciado al área (0=abajo, 1=arriba)
    text=f"<b>T1</b>&nbsp;&nbsp;{tiempo.strftime('%H:%M')}",
    showarrow=False,
    font=dict(size=11, color="#f39c12"),
    bgcolor="rgba(255,255,255,0.88)",
    bordercolor="#f39c12",
    borderwidth=1,
    borderpad=3,
    xanchor="right",  # "left"/"right"/"center"
    yanchor="bottom",
)
```

**Capas estándar de altura (yref="paper"):**
| Zona | y aprox. | Contenido |
|---|---|---|
| Barras | 0–1 | Datos y marcadores |
| Encabezados de sección | 0.86–0.93 | Alert / Logistic / Repair |
| Brackets ST/SM | 1.01–1.03 | `add_shape` + `add_annotation` |
| Hitos T0-T3 (nivel 0) | 1.07 | Primera fila de etiquetas |
| Hitos T0-T3 (nivel 1) | 1.14 | Segunda fila (anti-solapamiento) |

---

## Anti-solapamiento greedy de anotaciones

Cuando dos hitos caen muy cerca, se les asigna niveles distintos de altura:

```python
MIN_GAP = max(2, n_ticks // 8)  # adaptativo: más laxo en gráficos densos
levels_assigned = []
for k, (ix, et) in enumerate(hitos_sorted):
    if k == 0:
        levels_assigned.append(0)
        continue
    prev_ix = hitos_sorted[k - 1][0]
    prev_level = levels_assigned[-1]
    if ix - prev_ix < MIN_GAP:
        levels_assigned.append(0 if prev_level > 0 else 1)
    else:
        levels_assigned.append(0)

# Renderizar con paper_y = 1.07 + level * 0.07
```

---

## Regiones coloreadas (vrect)

```python
fig.add_vrect(
    x0=ix_t0, x1=ix_t1,
    fillcolor="#e74c3c",
    opacity=0.10,
    line_width=0,
    layer="below",  # detrás de las barras
)
```

---

## Brackets (shapes tipo "line")

```python
kw = dict(xref="x", yref="paper", line=dict(color="black", width=2))
fig.add_shape(type="line", x0=x0b, x1=x1b, y0=1.01, y1=1.01, **kw)  # barra horizontal
fig.add_shape(type="line", x0=x0b, x1=x0b, y0=1.01, y1=0.975, **kw)  # tick izq.
fig.add_shape(type="line", x0=x1b, x1=x1b, y0=1.01, y1=0.975, **kw)  # tick der.
```

---

## Marcadores scatter (puntos sobre barras)

```python
fig.add_trace(go.Scatter(
    x=manual_x, y=manual_y,
    mode="markers",
    marker=dict(symbol="triangle-down", size=12, color="#c0392b"),
    name="Manual",
    text=manual_text,
    hoverinfo="text",
))
```

Símbolos útiles: `"triangle-down"`, `"circle"`, `"diamond"`, `"star"`.

---

## Ejes personalizados y modo compacto

```python
modo_denso = n_ticks > 22

fig.update_layout(
    xaxis=dict(
        tickmode="array",
        tickvals=tick_vals,
        ticktext=["" for _ in tick_vals],  # marcas sin etiqueta (se usan anotaciones)
        range=[-0.5, x_vals[-1] + 0.5],
    ),
    yaxis=dict(
        title="Clientes afectados",
        range=[-y_max * 0.08, y_max * 1.16],  # espacio para marcadores superiores
    ),
    barmode="stack",
    template="plotly_white",
    margin=dict(t=160, b=120 if modo_denso else 175),
    height=600 if modo_denso else 625,
    legend=dict(
        x=0.01, y=0.99,
        bgcolor="rgba(255,255,255,0.85)",
        bordercolor="#ddd", borderwidth=1,
    ),
)
```

---

## Exportar HTML offline (sin CDN)

```python
fig.write_html(ruta_guardado, auto_open=False)
# El HTML resultante incluye Plotly.js embebido (~3 MB) — funciona sin internet.
```

Para incrustar en otro HTML sin iframe, usar `fig.to_html(include_plotlyjs="cdn")` (requiere internet) o `fig.to_html(include_plotlyjs=True)` (autocontenido).

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| Anotación fuera del área visible | `y > 1.1` con `yref="paper"` sin margen superior | Aumentar `margin=dict(t=...)` en `update_layout` |
| `ValueError: shapes must use same xref` | `add_shape` con xref distinto en la misma figura | Especificar siempre `xref` y `yref` explícitamente |
| Gráfico vacío en HTML | `fig.write_html` antes de `update_layout` | El orden no importa; revisar que haya trazas |
| `TypeError: unhashable type: 'Timestamp'` | `fecha_to_idx` con índice Timestamp no hasheable | Asegurar que las fechas sean `pd.Timestamp` exactos al indexar |
