---
description: Patrón para levantar un servidor HTTP local con endpoints REST usando solo la librería estándar de Python (http.server + socketserver). Usar cuando el proyecto necesite servir un dashboard HTML con llamadas /api/* sin instalar Flask ni FastAPI, especialmente en Windows sin permisos de instalación.
---

Patrón consolidado para servidores HTTP locales con endpoints REST usados en proyectos de análisis Enel.

## Dependencias

```python
import os
import sys
import json
import time
import webbrowser
import threading
import http.server
import socketserver
from pathlib import Path
from urllib.parse import urlparse, parse_qs
```

Solo librería estándar. Sin pip.

---

## Fix UTF-8 en Windows (emojis y tildes)

Agregar al inicio del script, antes de cualquier print:

```python
if hasattr(sys.stdout, "reconfigure"):
    sys.stdout.reconfigure(encoding="utf-8", errors="replace")
if hasattr(sys.stderr, "reconfigure"):
    sys.stderr.reconfigure(encoding="utf-8", errors="replace")
```

---

## Handler con endpoints GET y POST

```python
OUTPUT_DIR = Path(__file__).resolve().parent / "output"
PORT = 8000

class DashboardHandler(http.server.SimpleHTTPRequestHandler):
    def log_message(self, format, *args):  # noqa: A002
        pass  # silenciar logs de cada request

    def end_headers(self):
        # Deshabilitar caché del navegador (archivos siempre frescos)
        self.send_header("Cache-Control", "no-store, no-cache, must-revalidate")
        self.send_header("Pragma", "no-cache")
        super().end_headers()

    def _json_response(self, result: dict) -> None:
        body = json.dumps(result, ensure_ascii=False, default=str).encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", len(body))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        # Endpoint con querystring: /api/detalle?id=123
        if self.path.startswith("/api/detalle"):
            qs = parse_qs(urlparse(self.path).query)
            item_id = (qs.get("id") or [""])[0]
            try:
                result = {"ok": True, "data": get_detalle(item_id)}
            except Exception as exc:
                result = {"ok": False, "error": str(exc)}
            self._json_response(result)
            return

        # Endpoint simple sin parámetros
        if self.path == "/api/lista":
            try:
                result = {"ok": True, "items": get_all_items()}
            except Exception as exc:
                result = {"ok": False, "error": str(exc)}
            self._json_response(result)
            return

        # Fallback: archivos estáticos (HTML, JS, CSS, JSON)
        super().do_GET()

    def do_POST(self):
        _POST_ROUTES = ("/api/accion", "/api/cerrar", "/api/reabrir")
        if self.path not in _POST_ROUTES:
            self.send_response(404)
            self.end_headers()
            return

        length  = int(self.headers.get("Content-Length", 0))
        payload = json.loads(self.rfile.read(length) or b"{}")

        try:
            if self.path == "/api/accion":
                result = ejecutar_accion(payload)
            elif self.path == "/api/cerrar":
                result = cerrar_item(payload.get("id", ""), payload.get("notas", ""))
            elif self.path == "/api/reabrir":
                result = reabrir_item(payload.get("id", ""))
        except Exception as exc:
            result = {"ok": False, "error": str(exc)}

        self._json_response(result)
```

---

## Servidor con apertura automática del browser

```python
def serve_and_open():
    os.chdir(OUTPUT_DIR)  # raíz del servidor = carpeta output/

    with socketserver.TCPServer(("", PORT), DashboardHandler) as httpd:
        url = f"http://localhost:{PORT}/?v={int(time.time())}"
        print(f"[SERVER] Sirviendo {OUTPUT_DIR}")
        print(f"         Abriendo {url}")
        print("         Presiona Ctrl+C para detener.\n")

        # Abrir navegador tras delay para que el server esté listo
        threading.Timer(0.8, webbrowser.open, args=(url,)).start()

        try:
            httpd.serve_forever()
        except KeyboardInterrupt:
            print("\n[SERVER] Detenido.")
```

---

## Wrapper de pasos del pipeline con manejo de errores

```python
def _try_step(name: str, fn, fatal: bool = False) -> bool:
    """Ejecuta fn() midiendo tiempo. fatal=True aborta el proceso si falla."""
    t0 = time.perf_counter()
    try:
        fn()
        elapsed = time.perf_counter() - t0
        s = int(elapsed)
        fmt = f"{s//60}m {s%60}s" if s >= 60 else f"{s}s"
        print(f"[OK] {name} completado en {fmt}")
        return True
    except SystemExit as e:
        if fatal:
            sys.exit(e.code)
        print(f"[WARN] {name} finalizó con sys.exit={e.code}. Continuando.")
        return False
    except Exception as e:
        import traceback
        level = "[ERROR]" if fatal else "[WARN]"
        print(f"{level} {name} falló: {e}")
        traceback.print_exc()
        if fatal:
            sys.exit(1)
        return False
```

---

## Fetch desde el dashboard (JavaScript)

```javascript
// POST
async function llamarApi(endpoint, payload) {
    const resp = await fetch(endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload),
    });
    return await resp.json();
}

// GET con querystring
async function obtenerDetalle(id) {
    const resp = await fetch(`/api/detalle?id=${encodeURIComponent(id)}`);
    return await resp.json();
}
```

---

## Notas

- `os.chdir(OUTPUT_DIR)` es necesario para que `SimpleHTTPRequestHandler` sirva archivos desde ahí.
- El parámetro `?v=timestamp` en la URL fuerza que el browser recargue el dashboard aunque la URL sea la misma.
- Para manejar CORS (si el HTML está en otro origen): agregar `self.send_header("Access-Control-Allow-Origin", "*")` en `end_headers`.
- En Windows, `TCPServer` puede fallar con `[WinError 10048]` si el puerto ya está en uso. Envolver en try/except y sugerir `netstat -ano | findstr :8000`.
