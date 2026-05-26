---
description: Patrón para leer configuración y credenciales desde archivos .ini con configparser. Usar cuando el usuario necesite separar credenciales del código, leer múltiples secciones de conexión, o pasar cfg_path como argumento para que el módulo sea portátil entre entornos.
---

Patrón consolidado para gestión de configuración con `configparser` usado en proyectos de análisis Enel Chile.

## Dependencias

```python
import configparser
import os
```

`configparser` es parte de la librería estándar de Python — no requiere instalación.

---

## Estructura del archivo config.ini

```ini
[mysql_retim]
host     = ewaahicdca00
user     = user_nmt
password = Config2024#
database = qv_server

[mysql_cuadrilla]
host     = ewaahicdca00
user     = OperAnalisys
password = ArrozConHuevo#56
database = meyg
```

Convención: una sección por servidor/base de datos. Los nombres de clave en minúsculas.

---

## Lectura básica

```python
cfg = configparser.ConfigParser()
cfg.read(cfg_path, encoding="utf-8")

host     = cfg["mysql_retim"]["host"]
user     = cfg["mysql_retim"]["user"]
password = cfg["mysql_retim"]["password"]
database = cfg["mysql_retim"]["database"]
```

---

## Patrón de función de engine (encapsula lectura + URL)

Patrón usado en todos los módulos de `extraccion/`:

```python
def _engine(cfg_path: str, seccion: str = "mysql_retim"):
    cfg = configparser.ConfigParser()
    cfg.read(cfg_path, encoding="utf-8")
    s = cfg[seccion]
    url = (
        f"mysql+pymysql://{s['user']}:{s['password']}"
        f"@{s['host']}/{s['database']}?charset=utf8mb4"
    )
    return create_engine(url)
```

- La función recibe `cfg_path` como argumento → el módulo es portable.
- Cada función pública de extracción acepta `cfg_path` y lo pasa a `_engine()`.

---

## Ubicar config.ini relativo al script

Para módulos dentro de subcarpetas (ej. `extraccion/extraer_X.py`):

```python
# Sube un nivel desde el directorio del script (e.g. extraccion/ → proyecto/)
PROJECT_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
cfg_path = os.path.join(PROJECT_ROOT, "config.ini")
```

Para `main.py` en la raíz:

```python
cfg_path = os.path.join(args.carpeta_datos, "config.ini")
```

---

## Pasar cfg_path como argumento (patrón portátil)

```python
# En main.py
cfg_path = os.path.join(args.carpeta_datos, "config.ini")
extraer_retim(anio, mes, out_dir=carpeta_retim, cfg_path=cfg_path)

# En extraccion/extraer_datos_mysql_rango.py
def extraer_retim(anio: int, mes: int, out_dir: str, cfg_path: str):
    engine = _engine(cfg_path, seccion="mysql_retim")
    ...
```

Ventaja: el mismo módulo funciona desde distintas rutas de trabajo sin tocar rutas hardcodeadas.

---

## Múltiples secciones — cambiar BD sin cambiar código

```python
# Conectar a qv_server (RETIM)
engine_retim = _engine(cfg_path, "mysql_retim")

# Conectar a telecontrol_systems (usando credenciales de mysql_cuadrilla)
def _engine_tlc(cfg_path: str):
    cfg = configparser.ConfigParser()
    cfg.read(cfg_path, encoding="utf-8")
    s = cfg["mysql_cuadrilla"]
    url = (
        f"mysql+pymysql://{s['user']}:{s['password']}"
        f"@{s['host']}/telecontrol_systems?charset=utf8mb4"  # BD diferente, mismas credenciales
    )
    return create_engine(url)
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `KeyError: 'mysql_retim'` | El .ini no se encontró o la ruta es incorrecta | Verificar `cfg_path` con `os.path.exists(cfg_path)` antes de leer |
| `MissingSectionHeaderError` | El archivo .ini tiene BOM o encoding incorrecto | Leer con `encoding="utf-8-sig"` para tolerar BOM |
| Contraseña con `%` rompe la URL | Caracteres especiales en la contraseña | Usar `urllib.parse.quote_plus(password)` antes de armar la URL |
| `cfg["seccion"]["clave"]` devuelve `None` | La clave existe pero sin valor | Usar `cfg.get("seccion", "clave", fallback="default")` |
