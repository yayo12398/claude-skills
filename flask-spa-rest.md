---
description: Patrones para construir una SPA con Flask como backend REST: endpoints GET/POST/DELETE, descarga de archivos, persistencia JSON por entidad, respuestas JSON seguras con tipos numpy/pandas, serialización custom y manejo de errores. Usar cuando se construya un dashboard web con Flask sirviendo tanto la SPA como una API /api/*.
---

Patrones consolidados de Flask como backend SPA + REST API usados en proyectos de análisis ENEL Chile.

## Estructura base

```
proyecto/
  app.py                  # Flask app, todos los endpoints
  templates/index.html    # SPA única (Bootstrap 5 + JS vanilla)
  traspaso/               # Módulos de negocio (sin Flask)
  data/                   # Archivos de datos (CSV, Excel)
  resultados/             # Archivos generados (HTML exportados)
  entidades/              # Persistencia JSON por entidad
```

---

## Setup Flask mínimo

```python
from flask import Flask, request, jsonify, send_file, Response
import json, os, io

app = Flask(__name__)

# Serialización custom: maneja NaN, numpy types, etc.
def _json(obj):
    import math, numpy as np, pandas as pd
    def _default(v):
        if isinstance(v, (np.integer,)):          return int(v)
        if isinstance(v, (np.floating,)):
            f = float(v)
            return None if math.isnan(f) else round(f, 4)
        if isinstance(v, np.ndarray):             return v.tolist()
        if isinstance(v, pd.Timestamp):           return str(v)[:10]
        raise TypeError(f"No serializable: {type(v)}")
    return json.dumps(obj, ensure_ascii=False, default=_default)

# Helper para respuesta JSON
def _resp(obj, status=200):
    return app.response_class(_json(obj), status=status, mimetype="application/json")

# Servir la SPA
@app.route("/")
def index():
    return app.send_static_file("index.html")   # o render_template("index.html")

if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

---

## Endpoints GET con parámetros de ruta y query

```python
@app.route("/api/entidades")
def api_listar():
    items = cargar_todos()
    return _resp(items)

@app.route("/api/entidades/<nombre>")
def api_detalle(nombre):
    item = cargar_por_nombre(nombre)
    if item is None:
        return _resp({"error": f"No encontrado: {nombre}"}, 404)
    return _resp(item)

@app.route("/api/feeder/<nom>/tds")
def api_tds(nom):
    equipo = request.args.get("equipo")    # query param opcional
    tds = obtener_tds(nom, equipo=equipo)
    return _resp(tds)
```

---

## Endpoints POST — leer body JSON

```python
@app.route("/api/simular", methods=["POST"])
def api_simular():
    body = request.get_json(force=True, silent=True) or {}

    # Validar campos requeridos
    origen = body.get("origen", "").strip()
    if not origen:
        return _resp({"error": "Campo 'origen' requerido"}, 400)

    # Procesar
    try:
        resultado = calcular(origen, body.get("meses_sel", []))
    except Exception as e:
        return _resp({"error": str(e)}, 500)

    return _resp(resultado)
```

---

## Endpoint DELETE

```python
@app.route("/api/entidades/<nombre>/<int:idx>", methods=["DELETE"])
def api_eliminar(nombre, idx):
    ok = eliminar_por_idx(nombre, idx)
    if not ok:
        return _resp({"error": "No encontrado"}, 404)
    return _resp({"ok": True})
```

---

## Descarga de archivo (HTML, Excel, etc.)

```python
@app.route("/api/descargar_html", methods=["POST"])
def api_descargar_html():
    body = request.get_json(force=True, silent=True) or {}
    nombre = body.get("nombre", "informe")

    html_content = generar_reporte_html(body)   # str

    buf = io.BytesIO(html_content.encode("utf-8"))
    buf.seek(0)
    filename = f"informe_{nombre.replace(' ', '_')}.html"
    return send_file(
        buf,
        mimetype="text/html",
        as_attachment=True,
        download_name=filename,
    )
```

---

## Persistencia JSON por entidad

Patrón: un archivo JSON por entidad en `entidades/<slug>.json`.

```python
import json, os, re

_DIR = os.path.join(os.path.dirname(__file__), "entidades")
os.makedirs(_DIR, exist_ok=True)

def _slug(nombre: str) -> str:
    """Nombre → nombre-de-archivo seguro."""
    return re.sub(r"[^a-zA-Z0-9_\-]", "_", nombre.strip())

def _path(nombre: str) -> str:
    return os.path.join(_DIR, f"{_slug(nombre)}.json")

def cargar(nombre: str) -> dict:
    p = _path(nombre)
    if not os.path.exists(p):
        return {}
    with open(p, "r", encoding="utf-8") as f:
        return json.load(f)

def guardar(nombre: str, data: dict) -> None:
    with open(_path(nombre), "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

def listar_slugs() -> list[str]:
    return [f[:-5] for f in os.listdir(_DIR) if f.endswith(".json")]

def agregar_item(nombre: str, nuevo_item: dict) -> dict:
    data = cargar(nombre)
    items = data.get("items", [])
    nuevo_item["idx"] = len(items) + 1    # índice desde 1
    items.append(nuevo_item)
    data["items"] = items
    guardar(nombre, data)
    return nuevo_item

def eliminar_item(nombre: str, idx: int) -> bool:
    data = cargar(nombre)
    items = data.get("items", [])
    nuevos = [i for i in items if i.get("idx") != idx]
    if len(nuevos) == len(items):
        return False    # no encontrado
    data["items"] = nuevos
    guardar(nombre, data)
    return True
```

---

## Endpoint historial global (todos los archivos JSON)

```python
@app.route("/api/historial_global")
def api_historial_global():
    todos = []
    for slug in listar_slugs():
        data = cargar(slug)
        nombre = data.get("nombre", slug)
        for item in data.get("items", []):
            todos.append({"nombre": nombre, **item})
    todos.sort(key=lambda x: (x.get("fecha", ""), x.get("idx", 0)), reverse=True)
    return _resp(todos)
```

---

## Manejo de errores global

```python
@app.errorhandler(404)
def not_found(e):
    return _resp({"error": "Endpoint no encontrado"}, 404)

@app.errorhandler(500)
def server_error(e):
    return _resp({"error": "Error interno del servidor"}, 500)
```

---

## Notas y errores frecuentes

| Situación | Solución |
|---|---|
| `request.get_json()` retorna `None` | Agregar `force=True, silent=True` — el Content-Type puede faltar |
| `body.get("campo")` con dos nombres posibles | `body.get("campo_nuevo") or body.get("campo_viejo") or ""` |
| `json.dumps` falla con tipos numpy/pandas | Usar `_json()` / `_default()` custom (ver arriba) |
| `send_file` con BytesIO en Flask >= 2.0 | Usar `download_name=` en vez del deprecado `attachment_filename=` |
| Archivo JSON corrupto bloquea toda la ruta | Envolver `json.load` en try/except, devolver `{}` si falla |
| Puerto 5000 ya en uso (macOS/Windows) | Cambiar a `port=5001` o verificar con `netstat -ano \| findstr :5000` |
