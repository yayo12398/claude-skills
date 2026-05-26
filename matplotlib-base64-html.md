---
description: Patrón para generar gráficas matplotlib, guardarlas como PNG y embeberlas en HTML como base64. Usar cuando el usuario necesite incluir gráficas en correos Outlook, reportes HTML standalone, o cualquier salida que no pueda referenciar archivos externos.
---

Patrón para gráficas matplotlib embebidas en HTML, usado en reportes de correo donde las imágenes no pueden ser archivos externos.

## Dependencias

```python
import matplotlib.pyplot as plt
import base64
import os
from io import BytesIO
```

---

## Flujo: generar PNG → convertir a base64 → incrustar en HTML

### Paso 1 — Guardar gráfica a archivo PNG

```python
def crear_grafica(df: pd.DataFrame, out_dir: str, filename: str = "grafica.png") -> str:
    fig, axes = plt.subplots(1, 3, figsize=(18, 4))
    fig.patch.set_facecolor("white")

    # ... lógica de la gráfica ...

    plt.tight_layout(pad=2.0)
    out_path = os.path.join(out_dir, filename)
    plt.savefig(out_path, dpi=150, bbox_inches="tight", facecolor="white", edgecolor="none")
    plt.close()   # ← SIEMPRE cerrar para liberar memoria
    return out_path
```

### Paso 2 — Convertir PNG a base64

```python
def imagen_a_base64(ruta: str) -> str:
    with open(ruta, "rb") as f:
        return base64.b64encode(f.read()).decode("utf-8")
```

### Paso 3 — Incrustar en HTML

```python
b64 = imagen_a_base64(out_path)
html_img = f'<img src="data:image/png;base64,{b64}" style="max-width:100%;" />'
```

---

## Parámetros de `savefig` recomendados

| Parámetro | Valor | Motivo |
|---|---|---|
| `dpi` | 150 | Nitidez aceptable sin pesar demasiado |
| `bbox_inches` | `"tight"` | Elimina márgenes blancos sobrantes |
| `facecolor` | mismo que `fig.patch` | Evita fondo blanco inesperado |
| `edgecolor` | `"none"` | Sin borde de figura |

---

## Gráficas de barras horizontales con gradiente (estilo corporativo)

```python
GRADIENTE_BARRAS = [
    "#2B1D0E", "#3A2413", "#4A2E1B", "#5C3621", "#6E3F26",
    "#85502E", "#9B6337", "#B0794B", "#C79A6A", "#E2C3A5"
]

def grafica_barras_h(ax, df_conteo, col_cat, col_val, titulo):
    df = df_conteo.sort_values(col_val, ascending=True).tail(8)
    colors = [GRADIENTE_BARRAS[min(i, len(GRADIENTE_BARRAS)-1)] for i in range(len(df))]
    bars = ax.barh(df[col_cat], df[col_val], color=colors, height=0.45)
    for b in bars:
        ax.text(b.get_width() + 0.05, b.get_y() + b.get_height()/2,
                f"{int(b.get_width())}",
                va="center", ha="left", fontsize=10, fontweight="bold")
    ax.set_title(titulo, fontsize=12, fontweight="bold", pad=8)
    ax.grid(axis="x", linestyle="--", alpha=0.3)
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
```

---

## Panel de KPIs (texto grande sobre fondo plano)

```python
def crear_panel_kpis(valores: list[tuple[str, int, str]], out_dir: str) -> str:
    """
    valores: [(titulo, número, color_hex), ...]
    """
    fig, axes = plt.subplots(1, len(valores), figsize=(3 * len(valores), 1.25))
    fig.patch.set_facecolor("#f8f8f8")
    for ax, (titulo, valor, color) in zip(axes, valores):
        ax.set_facecolor("#f8f8f8")
        ax.text(0.5, 0.65, str(valor), fontsize=28, fontweight="bold",
                ha="center", va="center", color=color, transform=ax.transAxes)
        ax.text(0.5, 0.2, titulo, fontsize=8, fontweight="bold",
                ha="center", va="center", color="#666", transform=ax.transAxes)
        ax.axis("off")
    plt.tight_layout(pad=0.5)
    out_path = os.path.join(out_dir, "panel_kpis.png")
    plt.savefig(out_path, dpi=150, bbox_inches="tight", facecolor="#f8f8f8", edgecolor="none")
    plt.close()
    return out_path
```

---

## Variante en memoria (sin archivo intermedio)

Útil cuando el archivo temporal no es necesario:

```python
buf = BytesIO()
plt.savefig(buf, format="png", dpi=150, bbox_inches="tight")
plt.close()
buf.seek(0)
b64 = base64.b64encode(buf.read()).decode("utf-8")
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| Figura en blanco | `plt.close()` llamado antes de `savefig` | Invertir el orden |
| Memoria acumulada | No llamar `plt.close()` en loop | Siempre cerrar después de guardar |
| Texto cortado | `bbox_inches` no configurado | Usar `bbox_inches="tight"` |
| Fondo gris en Outlook | `facecolor` de figura ≠ fondo real | Igualar `fig.patch.set_facecolor()` y `facecolor` en `savefig` |
