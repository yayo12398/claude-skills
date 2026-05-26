---
description: Patrón para generar tablas HTML transpuestas desde Python: filas=métricas, columnas=períodos (meses u otro eje temporal). Incluye highlight del peor período, coloreo por estado, y helper _fc_cells. Útil en informes de series temporales donde hay pocas métricas y muchos períodos.
---

Tabla HTML transpuesta generada desde Python: **filas = métricas, columnas = períodos**.

## Por qué transponer

En informes de series temporales (ej: cargabilidad mensual) la presentación natural es:
- Orientación normal: filas=meses, columnas=métricas → muchas filas, pocas columnas.
- **Orientación transpuesta**: filas=métricas, columnas=meses → pocas filas, muchas columnas.

La versión transpuesta permite comparar el perfil temporal de cada métrica de un vistazo,
y cabe mejor en pantalla con `overflow-x:auto`.

---

## Patrón básico con helper `_fc_cells`

```python
import json

# Datos de entrada
meses    = ["2025-04", "2025-05", ..., "2026-04"]   # lista ordenada
valores  = {mes: float for mes in meses}              # diccionario mes→valor

# Detectar el peor período (ej: máximo de FU después)
_worst = max(range(len(meses)), key=lambda i: valores.get(meses[i], -1))

# Estilos para la columna del peor mes
_W_TH = "border-left:2px solid rgba(192,0,0,0.6);border-right:2px solid rgba(192,0,0,0.6);font-weight:700;color:#900"
_W_TD = "border-left:2px solid rgba(192,0,0,0.5);border-right:2px solid rgba(192,0,0,0.5)"

def _fc_cells(values_list, fmt_fn, style_fn=None):
    """Genera <td> para cada período; resalta el peor y aplica style_fn opcional."""
    cells = ""
    for i, (mes, v) in enumerate(zip(meses, values_list)):
        extra = f";{_W_TD}" if i == _worst else ""
        bg    = style_fn(mes) if style_fn else ""
        cells += f"<td class='c' style='{bg}{extra}'>{fmt_fn(v)}</td>"
    return cells

# Construir encabezado
th_worst = f"<th style='{_W_TH}'>{meses[_worst]}</th>"
header_cells = "".join(
    f"<th style='{_W_TH}'>{m}</th>" if i == _worst else f"<th>{m}</th>"
    for i, m in enumerate(meses)
)
header = f"<tr><th>Métrica</th>{header_cells}</tr>"

# Colores por estado
def _bg_estado(mes):
    est = estado_por_mes.get(mes, "sin_datos")
    return {
        "viable":    "background:rgba(76,175,80,0.15)",
        "prealerta": "background:rgba(255,152,0,0.15)",
        "critico":   "background:rgba(244,67,54,0.15)",
    }.get(est, "background:rgba(180,180,180,0.08)")

# Filas de métricas
row_i   = f"<tr><td class='metrica-lbl'>I después (A)</td>{_fc_cells(i_vals,   lambda v: f'{v:.1f}')}</tr>"
row_fu  = f"<tr><td class='metrica-lbl'>FU (%)       </td>{_fc_cells(fu_vals,  lambda v: f'{v:.1f}%', _bg_estado)}</tr>"
row_est = f"<tr><td class='metrica-lbl'>Estado       </td>{_fc_cells(est_vals, lambda v: v)}</tr>"

# Tabla final
tabla_html = (
    '<div style="overflow-x:auto;margin-bottom:1rem">'
    '<table class="tabla-sim" style="width:100%">'
    f'<thead>{header}</thead>'
    f'<tbody>{row_i}{row_fu}{row_est}</tbody>'
    '</table></div>'
)
```

---

## CSS requerido

```css
.tabla-sim { border-collapse: collapse; font-size: 13px; }
.tabla-sim th,
.tabla-sim td { border: 1px solid #ddd; padding: 4px 8px; }
.metrica-lbl  { font-weight: 600; white-space: nowrap; background: #f8f8f8; }
.r  { text-align: right;  font-variant-numeric: tabular-nums; }
.c  { text-align: center; }
```

---

## Convenciones

- El peor período se detecta por el máximo de la métrica principal (ej: `uso_despues_pct`).
- El highlight del peor período es solo **borde** (no fondo) en el `<th>` y los `<td>` de datos. El fondo lo controla `style_fn` (estado), para evitar conflictos visuales.
- `class='c'` (center) para celdas de datos y estados. `class='r'` (right + tabular-nums) si los valores son numéricos y se deben alinear.
- `style_fn` recibe el mes (string `YYYY-MM`) y devuelve una propiedad CSS inline (ej: `"background:rgba(76,175,80,0.15)"`). Devolver string vacío para sin estilo.
- La tabla NO va dentro de `<details>` cuando es el resumen principal — solo las tablas densas secundarias son plegables.

---

## Extensión: tabla de acumulado corriente (running sum)

Para un resumen de transferencias con Σ acumulado:

```python
acum_run = 0.0
for t in transferencias:
    acum_run += float(t["delta_A"])
    fu_run = round(acum_run / cn * 100, 1) if cn > 0 else None
    fu_str = f"{fu_run:.1f}%" if fu_run is not None else "—"
    filas += (
        f"<tr>"
        f"<td>{t['idx']}</td>"
        f"<td class='r'>{t['delta_A']:.1f}</td>"
        f"<td class='r'>{acum_run:.1f}</td>"   # Σ Δ (A)
        f"<td class='r'>{fu_str}</td>"          # FU cons. (%)
        f"</tr>"
    )
# Fila de totales
filas += (
    f"<tr style='font-weight:600;background:#f0f4fa'>"
    f"<td colspan='2'>Total</td>"
    f"<td class='r'>{acum_run:.1f}</td>"
    f"<td class='r'>{round(acum_run/cn*100,1):.1f}%</td>"
    f"</tr>"
)
```

---

## Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Tabla demasiado estrecha | Falta `style="width:100%"` en `<table>` | Agregar `style="width:100%"` al `<table>` y `overflow-x:auto` al wrapper |
| Peor mes no resaltado en header | Highlight solo en `<td>`, no en `<th>` | Aplicar `_W_TH` al `<th>` del peor mes al construir `header_cells` |
| `style_fn` rompe el borde del peor mes | Se sobreescribe con background inline | Concatenar con `;` — CSS inline es por propiedad, no reemplaza todo |
| Columnas de métricas sin alinear | `<td>` sin clase | Agregar `class='r'` (números) o `class='c'` (texto/estado) |
