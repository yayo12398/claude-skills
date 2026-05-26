---
description: Patrón para generar reportes HTML ejecutivos desde Python con tablas estilizadas, semáforos de color, alertas condicionales e imágenes embebidas. Usar cuando el usuario necesite construir un informe HTML para correo o visualización en navegador a partir de DataFrames de pandas.
---

Patrón para generar HTML ejecutivo desde Python, compatible con Outlook y navegadores.

## Principio clave

Outlook renderiza un subconjunto limitado de HTML. Reglas obligatorias:
- **Todos los estilos deben ser inline** (atributo `style="..."`)
- Usar tablas HTML para layout (no `div` + flexbox/grid)
- Imágenes: embebidas como base64 (no URLs externas)
- No usar `<style>` en el `<head>`

---

## Tabla estilizada desde DataFrame

```python
def _df_to_html_styled(df: pd.DataFrame) -> str:
    if df is None or df.empty:
        return "<p>(Sin datos)</p>"

    ESTADO_COLORS = {
        "pendiente":  "#FFCCCC",
        "en proceso": "#FFF9C4",
        "completado": "#C8E6C9",
        "ejecutado":  "#C8E6C9",
    }

    today = datetime.now().date()
    cols = list(df.columns)
    estado_idx     = cols.index("Estado")     if "Estado"     in cols else -1
    compromiso_idx = cols.index("Compromiso") if "Compromiso" in cols else -1

    html = '<table style="width:100%; border-collapse:collapse; font-size:13px;">'
    html += "<thead><tr>"
    for col in cols:
        html += (
            '<th style="background-color:#B0794B; color:white; padding:8px 10px; '
            'border:1px solid #333; text-align:left; font-weight:600;">'
            f"{col}</th>"
        )
    html += "</tr></thead><tbody>"

    for i, (_, row) in enumerate(df.iterrows()):
        row_vals = row.tolist()

        # Fila vencida (compromiso pasado)
        row_vencida = False
        if compromiso_idx >= 0:
            comp_raw = row_vals[compromiso_idx]
            if comp_raw and not pd.isna(comp_raw):
                comp_dt = pd.to_datetime(str(comp_raw), dayfirst=True, errors="coerce")
                if comp_dt is not pd.NaT and comp_dt.date() < today:
                    row_vencida = True

        bg_row = "#FFEBEE" if row_vencida else ("#f9f9f9" if i % 2 == 0 else "#ffffff")
        html += f'<tr style="background-color:{bg_row};">'

        for j, v in enumerate(row_vals):
            s = "" if pd.isna(v) else str(v)
            # Escapar caracteres HTML
            s = s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
            cell_style = "padding:6px 10px; border:1px solid #e0e0e0; color:#333;"
            if j == estado_idx:
                bg = ESTADO_COLORS.get(s.strip().lower())
                if bg:
                    cell_style += f" background-color:{bg}; font-weight:600;"
            html += f'<td style="{cell_style}">{s}</td>'
        html += "</tr>"

    html += "</tbody></table>"
    return html
```

---

## Alerta condicional (bloque de advertencia)

```python
def _alerta_vencidos_html(df: pd.DataFrame, col: str = "Compromiso") -> str:
    if df is None or df.empty or col not in df.columns:
        return ""
    today = datetime.now().date()
    n = sum(
        1 for v in df[col]
        if v and not pd.isna(v)
        and (d := pd.to_datetime(str(v), dayfirst=True, errors="coerce")) is not pd.NaT
        and d.date() < today
    )
    if n == 0:
        return ""
    plural = "s" if n > 1 else ""
    return (
        f'<div style="background-color:#FFEBEE; border-left:4px solid #D32F2F; '
        f'padding:10px 15px; margin-bottom:10px; font-size:13px; color:#B71C1C;">'
        f'&#9888; <strong>{n} compromiso{plural} con fecha vencida</strong> en esta tabla.'
        f'</div>'
    )
```

---

## Estructura del template HTML para correo

```python
def generar_html(tabla_html: str, img_b64: str, titulo: str, fecha: str) -> str:
    return f"""<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"></head>
<body style="margin:0; padding:0; font-family:'Segoe UI', Arial, sans-serif; background-color:#f0f0f0;">
  <div style="max-width:1100px; margin:0 auto; background-color:#ffffff;">

    <!-- HEADER -->
    <table width="100%" cellpadding="0" cellspacing="0" style="background-color:#B0794B;">
      <tr>
        <td style="padding:20px 30px;">
          <span style="color:#ffffff; font-size:22px; font-weight:600;">{titulo}</span><br>
          <span style="color:#F5DEC8; font-size:13px;">Generado: {fecha}</span>
        </td>
      </tr>
    </table>

    <!-- IMAGEN KPI/GRÁFICA -->
    <table width="100%" cellpadding="0" cellspacing="0">
      <tr>
        <td style="padding:20px 35px;">
          <img src="data:image/png;base64,{img_b64}" style="max-width:100%;" />
        </td>
      </tr>
    </table>

    <!-- TABLA DE DATOS -->
    <table width="100%" cellpadding="0" cellspacing="0">
      <tr>
        <td style="padding:0 35px 20px 35px;">
          {tabla_html}
        </td>
      </tr>
    </table>

    <!-- FOOTER -->
    <table width="100%" cellpadding="0" cellspacing="0" style="background-color:#B0794B;">
      <tr>
        <td style="padding:12px 35px; text-align:center;">
          <span style="color:#1a1a1a; font-size:11px;">
            Informe automático · ENEL Chile · Operación y Análisis
          </span>
        </td>
      </tr>
    </table>

  </div>
</body>
</html>"""
```

---

## Filtrar tabla para correo (activas, ordenadas por métrica)

```python
def _tabla_activas_por_saidi(df: pd.DataFrame, col_saidi: str, n: int = 6) -> pd.DataFrame:
    """Filtra activas y devuelve las N de mayor impacto."""
    if df is None or df.empty:
        return df
    activas = df[df["Estado"].isin(["Pendiente", "En proceso"])].copy()
    if col_saidi in activas.columns:
        activas[col_saidi] = pd.to_numeric(activas[col_saidi], errors="coerce").fillna(0)
        activas = activas.sort_values(col_saidi, ascending=False)
    return activas.head(n)
```

---

## Guardar HTML a archivo

```python
html_path = os.path.join(out_dir, "informe.html")
with open(html_path, "w", encoding="utf-8") as f:
    f.write(html_content)
```

---

## Semáforo de estado — colores de referencia

| Estado | Color fondo | Uso |
|---|---|---|
| Pendiente | `#FFCCCC` (rojo claro) | Sin gestión mínima |
| En proceso | `#FFF9C4` (amarillo claro) | Gestión activa |
| Completado / Ejecutado | `#C8E6C9` (verde claro) | Resuelto |
| Compromiso vencido (fila) | `#FFEBEE` | Fecha pasada sin resolución |
