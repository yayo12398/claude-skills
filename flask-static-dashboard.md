---
description: Patrón para servidor Flask que sirve un dashboard HTML/CSS/JS modular con CORS, endpoints REST GET/POST, rutas relativas a BASE_DIR y apertura automática en el navegador. Usar cuando el proyecto necesite un backend Python con Flask que lea/escriba datos y sirva archivos estáticos organizados en subcarpetas (css/, js/).
---

Patrón Flask para dashboards locales con archivos estáticos y API REST.

## Dependencias

```python
from flask import Flask, request, jsonify, send_from_directory
from flask_cors import CORS
import pandas as pd
import os
```

Instalar: `pip install flask flask-cors pandas openpyxl`

---

## Estructura de archivos esperada

```
proyecto/
├── server.py
├── app.html          ← página principal
├── css/
│   └── estilos.css
├── js/
│   ├── config.js
│   └── ...
└── dato/
    └── datos.xlsx    ← base de datos
```

---

## Servidor base con rutas relativas

```python
app      = Flask(__name__)
CORS(app)  # permite fetch() desde el HTML aunque corra en file://

BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
DATA_PATH  = os.path.join(BASE_DIR, "dato", "datos.xlsx")  # SIEMPRE relativo a BASE_DIR

# Página principal
@app.route('/')
def index():
    return send_from_directory(BASE_DIR, 'app.html')

# Archivos estáticos: css/estilos.css, js/config.js, etc.
@app.route('/<path:path>')
def static_proxy(path):
    return send_from_directory(BASE_DIR, path)
```

**Regla crítica**: nunca hardcodear rutas absolutas como `C:\Users\nombre\...`.
Siempre usar `os.path.join(BASE_DIR, ...)` para que funcione en cualquier PC.

---

## Endpoint GET /get-data

```python
@app.route('/get-data', methods=['GET'])
def get_data():
    try:
        if not os.path.exists(DATA_PATH):
            print(f"[SERVER] Archivo no encontrado: {DATA_PATH}")
            return jsonify([])
        df = pd.read_excel(DATA_PATH, sheet_name="Hoja1")
        df = df.where(pd.notnull(df), "")   # NaN → "" para JSON seguro
        print(f"[SERVER] {len(df)} filas cargadas.")
        return jsonify(df.values.tolist())  # lista de listas, sin encabezados
    except Exception as e:
        print(f"[SERVER] Error: {e}")
        return jsonify({"status": "error", "message": str(e)}), 500
```

---

## Endpoint POST /save-data

```python
HEADERS = ["Col1", "Col2", "Fecha", "Valor"]  # debe coincidir con columnas del Excel

@app.route('/save-data', methods=['POST'])
def save_data():
    try:
        data = request.json
        df   = pd.DataFrame(data, columns=HEADERS)

        # Normalizar fechas DD-MM-YYYY antes de guardar
        if 'Fecha' in df.columns:
            df['Fecha'] = (
                pd.to_datetime(df['Fecha'], dayfirst=True, errors='coerce')
                .dt.strftime('%d-%m-%Y')
                .fillna("")
            )

        with pd.ExcelWriter(DATA_PATH, engine='openpyxl') as writer:
            df.to_excel(writer, sheet_name="Hoja1", index=False)

        return jsonify({"status": "success"})
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500
```

---

## Arranque del servidor

```python
if __name__ == '__main__':
    print(f"[SERVER] Excel: {DATA_PATH}")
    print(f"[SERVER] Existe: {os.path.exists(DATA_PATH)}")
    app.run(host='0.0.0.0', port=5000)
```

---

## Script .bat de lanzamiento (Windows)

```bat
@echo off
:: Verificar Python
python --version >nul 2>&1
if errorlevel 1 ( echo ERROR: Python no encontrado & pause & exit /b )

:: Instalar dependencias silenciosamente
pip install flask flask-cors pandas openpyxl >nul 2>&1

:: Liberar puerto si está ocupado
for /f "tokens=5" %%a in ('netstat -aon ^| findstr :5000 ^| findstr LISTENING') do (
    taskkill /PID %%a /F >nul 2>&1
)

:: Iniciar servidor en background y abrir navegador
start "Servidor" /min python server.py
timeout /t 2 /nobreak >nul
start http://localhost:5000/app.html
```

---

## Fetch desde el frontend (JavaScript)

```javascript
const API_BASE = (
    window.location.protocol === 'file:' ||
    window.location.hostname === 'localhost'
) ? 'http://localhost:5000' : '';

// GET
async function cargarDatos() {
    const resp = await fetch(`${API_BASE}/get-data`, { cache: 'no-store' });
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
    return await resp.json();  // → array de arrays
}

// POST
async function guardarDatos(dbArray) {
    const resp = await fetch(`${API_BASE}/save-data`, {
        method:  'POST',
        headers: { 'Content-Type': 'application/json' },
        body:    JSON.stringify(dbArray)
    });
    return await resp.json();
}
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `404` en `css/estilos.css` | `send_from_directory` no sube a subdirectorios | Flask sí soporta rutas con `/` — verificar que el archivo exista |
| `PermissionError` al guardar Excel | El archivo está abierto en Excel | Cerrar Excel antes de guardar desde la app |
| `[WinError 10048]` | Puerto 5000 ocupado | Matar proceso con `netstat` o cambiar puerto |
| JSON con `NaN` inválido | pandas no reemplazó nulos | Usar `df.where(pd.notnull(df), "")` antes de `jsonify` |
| Ruta incorrecta en otro PC | Path hardcodeado con nombre de usuario | Siempre usar `BASE_DIR` relativo |
