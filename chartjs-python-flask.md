---
description: Patrones para integrar Chart.js en proyectos Flask/Python: serialización de configuración desde Python, lifecycle en modales Bootstrap, tooltip filtering, maintainAspectRatio, colores por estado y gráficos embebidos en HTML exportado auto-contenido. Usar cuando se generen gráficos interactivos en una SPA Flask o en reportes HTML descargables.
---

Patrones consolidados de Chart.js usados en proyectos Flask + Bootstrap 5 de ENEL Chile.

## Regla fundamental — `maintainAspectRatio: false`

**Siempre** `maintainAspectRatio: false`. Sin excepción.

```html
<!-- CORRECTO: wrapper fija la altura, canvas la llena -->
<div style="position:relative; height:260px">
  <canvas id="mi-chart"></canvas>
</div>
```

```javascript
new Chart(document.getElementById("mi-chart"), {
  type: "bar",
  data: { ... },
  options: {
    maintainAspectRatio: false,   // ← OBLIGATORIO
    // ...
  }
});
```

**Por qué:** Con `maintainAspectRatio: true`, el ResizeObserver de Chart.js entra en loop al renderizar la leyenda si el canvas viene de un contenedor `display:none`, causando encogimiento progresivo del gráfico.

**Nunca usar** `<canvas style="max-height:Xpx">` sin el wrapper — no funciona con `maintainAspectRatio: false`.

---

## Lifecycle en modales Bootstrap 5

Crear el chart en `shown.bs.modal` (canvas visible y dimensionado). Destruirlo en `hidden.bs.modal`.

```javascript
let miChart = null;

const modal = document.getElementById("mi-modal");

modal.addEventListener("shown.bs.modal", () => {
  const ctx = document.getElementById("canvas-modal");
  miChart = new Chart(ctx, {
    type: "bar",
    data: buildData(),
    options: { maintainAspectRatio: false }
  });
});

modal.addEventListener("hidden.bs.modal", () => {
  if (miChart) { miChart.destroy(); miChart = null; }
});
```

**Por qué:** Si se crea antes del `shown`, el canvas tiene dimensiones 0 y el gráfico queda distorsionado. No agregar `setTimeout` — el evento `shown` ya garantiza visibilidad.

---

## Serializar configuración Chart.js desde Python

`json.dumps` no puede serializar funciones JS. Usar placeholders string y reemplazar post-serialización.

```python
import json

def _cjs_barras(datos, cn, nombre, cid):
    cfg = {
        "type": "bar",
        "data": {
            "labels": [d["mes"] for d in datos],
            "datasets": [{
                "label": nombre,
                "data":  [d["valor"] for d in datos],
                "backgroundColor": [_color_estado(d["estado"]) for d in datos],
            }]
        },
        "options": {
            "maintainAspectRatio": False,
            "scales": {
                "y": {
                    "ticks": { "callback": "PCT_CALLBACK" }
                }
            },
            "plugins": {
                "tooltip": {
                    "callbacks": {
                        "label": "TOOLTIP_CALLBACK"
                    }
                }
            }
        }
    }
    cfg_str = json.dumps(cfg, ensure_ascii=False)
    # Reemplazar placeholders con funciones JS reales
    cfg_str = cfg_str.replace(
        '"PCT_CALLBACK"',
        'function(v){return v+"%"}'
    )
    cfg_str = cfg_str.replace(
        '"TOOLTIP_CALLBACK"',
        'function(ctx){return ctx.dataset.label+": "+ctx.parsed.y.toFixed(1)+"%"}'
    )
    return f'<canvas id="{cid}"></canvas><script>new Chart(document.getElementById("{cid}"),{cfg_str});</script>'
```

**Regla:** El placeholder debe ser un string único (no puede coincidir con otros strings del JSON). Usar nombres en MAYÚSCULAS con sufijo `_CALLBACK`.

---

## Colores por estado (semáforo eléctrico)

```python
_ESTADO_COLOR = {
    "viable":    "rgba(40,167,69,0.75)",    # verde
    "prealerta": "rgba(255,193,7,0.85)",    # amarillo
    "critico":   "rgba(220,53,69,0.85)",    # rojo
}
_ESTADO_COLOR_WORST = "rgba(180,0,0,0.85)" # rojo sólido para peor mes

def _color_estado(estado: str, es_peor: bool = False) -> str:
    if es_peor:
        return _ESTADO_COLOR_WORST
    return _ESTADO_COLOR.get(estado, "rgba(108,117,125,0.7)")
```

---

## Tooltip — mostrar solo datasets relevantes (filtrar líneas de referencia)

```javascript
options: {
  interaction: { mode: "index", intersect: false },
  plugins: {
    tooltip: {
      filter: function(item) {
        // Solo mostrar datasets 0 y 1; ocultar líneas de referencia (2, 3)
        return item.datasetIndex < 2;
      },
      callbacks: {
        label: function(ctx) {
          const pct = ctx.parsed.y.toFixed(1);
          const cn  = ctx.chart.data.datasets[ctx.datasetIndex].cn || 0;
          const amp = (ctx.parsed.y * cn / 100).toFixed(0);
          return ` ${ctx.dataset.label}: ${pct}% (${amp} A)`;
        }
      }
    }
  }
}
```

---

## Peor mes destacado — borde rojo en barra

```javascript
// En el array de colores de fondo y borde
const bgColors    = meses.map((m, i) => i === idxPeor ? "rgba(180,0,0,0.85)" : colorNormal);
const borderColors = meses.map((m, i) => i === idxPeor ? "rgba(140,0,0,1)"    : "transparent");
const borderWidths = meses.map((m, i) => i === idxPeor ? 2 : 0);

// Dataset
{
  data: valores,
  backgroundColor: bgColors,
  borderColor: borderColors,
  borderWidth: borderWidths,
}
```

---

## Gráfico embebido en HTML exportado (auto-contenido)

Para HTML descargables sin servidor, embeber Chart.js desde CDN o inline. Patrón en Python:

```python
_CHARTJS_CDN = '<script src="https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js"></script>'

def generar_html_exportado(datos, nombre):
    cfg = _construir_config(datos)
    cfg_str = json.dumps(cfg).replace('"PCT_CALLBACK"', 'function(v){return v+"%"}')

    return f"""<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>{nombre}</title>
  {_CHARTJS_CDN}
  <style>
    body {{ font-family: 'Segoe UI', sans-serif; margin: 24px; }}
    .chart-wrap {{ position: relative; height: 260px; margin-bottom: 24px; }}
  </style>
</head>
<body>
  <h2>{nombre}</h2>
  <div class="chart-wrap">
    <canvas id="c1"></canvas>
  </div>
  <script>new Chart(document.getElementById("c1"), {cfg_str});</script>
</body>
</html>"""
```

**Nota:** En HTML exportado no hay Bootstrap ni módulos — todos los `options` deben ser valores literales, no referencias a variables JS externas.

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| Gráfico se encoge progresivamente | `maintainAspectRatio: true` + canvas en `display:none` | `maintainAspectRatio: false` + wrapper con altura fija |
| Gráfico plano en modal (altura 0) | Chart creado antes de `shown.bs.modal` | Crear en `shown.bs.modal`, destruir en `hidden.bs.modal` |
| SyntaxError en f-string Python | Backslash `\"` dentro de `{}` en f-string (no permitido < Python 3.12) | Usar concatenación `+` con comillas simples dentro de expresiones |
| Tooltip no aparece al hover | `intersect: true` (default) requiere hover exacto sobre la barra | `interaction: { mode: "index", intersect: false }` |
| Función JS serializada como string | `json.dumps` convierte funciones a strings | Usar placeholder + `.replace()` post-serialización |
