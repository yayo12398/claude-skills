---
description: Patrón para conectar a MySQL con SQLAlchemy + PyMySQL en proyectos Python. Usar cuando el usuario trabaje con bases de datos MySQL internas (Enel), necesite armar un engine, ejecutar consultas parametrizadas, manejar grandes listas con IN, o estructurar la configuración de conexión.
---

Patrón consolidado para conexiones MySQL usadas en proyectos de análisis Enel Chile.

## Dependencias

```python
from sqlalchemy import create_engine, text, bindparam
import pandas as pd
import os
from dataclasses import dataclass
```

Instalar: `pip install sqlalchemy pymysql pandas`

---

## Configuración de conexión

```python
@dataclass
class DBConfig:
    host: str
    user: str
    password: str
    database: str

def get_db_config() -> DBConfig:
    return DBConfig(
        host=os.getenv("DB_HOST", "ewaahicdca00"),
        user=os.getenv("DB_USER", "usuario"),
        password=os.getenv("DB_PASS", "contraseña"),
        database=os.getenv("DB_NAME", "nombre_bd"),
    )

def conectar_bd(cfg: DBConfig):
    url = f"mysql+pymysql://{cfg.user}:{cfg.password}@{cfg.host}/{cfg.database}?charset=utf8mb4"
    engine = create_engine(url, pool_pre_ping=True)
    return engine
```

- `pool_pre_ping=True` reconecta automáticamente si la conexión estaba inactiva.
- Las credenciales se leen desde variables de entorno con fallback hardcodeado.

---

## Consulta simple con parámetros

```python
q = text("SELECT * FROM `tabla` WHERE FECHA >= :start AND FECHA < :end")
df = pd.read_sql(q, engine, params={"start": start, "end": end})
```

---

## Consulta con IN sobre lista grande (chunking)

El driver PyMySQL falla con listas muy grandes en `IN`. Usar chunks de 1000:

```python
def read_sql_in_chunks(conn, base_sql: str, ids: list[str], chunk_size: int = 1000) -> pd.DataFrame:
    if not ids:
        return pd.DataFrame()
    stmt = text(base_sql).bindparams(bindparam("ids", expanding=True))
    frames = []
    for i in range(0, len(ids), chunk_size):
        frames.append(pd.read_sql_query(stmt, con=conn, params={"ids": ids[i:i + chunk_size]}))
    return pd.concat(frames, ignore_index=True) if frames else pd.DataFrame()

# Uso:
base_sql = "SELECT * FROM tabla WHERE IDA IN :ids"
with engine.connect() as conn:
    df = read_sql_in_chunks(conn, base_sql, ids_list)
```

---

## Múltiples bases en la misma consulta

Se puede referenciar otra BD en el mismo server con notación `database.tabla`:

```sql
SELECT r.IDA, u.EQUIPO_OPERADO
FROM qv_server.relacion_retim_gemas AS r
INNER JOIN auxiliar.dim_cds_postcarga AS d ON d.REFERENCIA = r.REFERENCIA
INNER JOIN sitio_quality.info_uat AS u ON u.INCIDENCIA_ID = d.INCIDENCIA_ID
WHERE r.IDA IN :ids
```

Esto requiere que el usuario tenga permisos en todas las BDs del mismo servidor.

---

## Manejo de errores y logging

```python
import logging
logger = logging.getLogger(__name__)

def conectar_bd(cfg: DBConfig):
    try:
        engine = create_engine(...)
        logger.info("Conexión a MySQL establecida.")
        return engine
    except Exception as e:
        logger.error(f"Error al conectar: {e}")
        raise
```

---

## Bases de datos en uso (proyectos Enel)

| Variable | Host | BD | Usuario | Propósito |
|---|---|---|---|---|
| `get_db_config()` | ewaahicdca00 | meyg | OperAnalisys | Fallas procesadas |
| `get_db_config_qv_server()` | ewaahicdca00 | qv_server | user_nmt | SAIDI, RETIM, GEMAS |
| auxiliar | ewaahicdca00 | auxiliar | user_nmt | dim_cds_postcarga |
| sitio_quality | ewaahicdca00 | sitio_quality | user_nmt | info_uat (UAT/CS) |
| appeficienciaora | ewaahicdca00.enelint.global | appeficienciaora | oraread | ODTs Oracle |

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `Access denied for user` | Credenciales incorrectas | Revisar usuario/contraseña o variables de entorno |
| `Can't connect to MySQL server` | VPN desconectada | Conectar a VPN corporativa |
| `OperationalError: (2006)` | Conexión perdida por timeout | `pool_pre_ping=True` la restablece automáticamente |
| `ValueError: expanding bindparams not supported` | SQLAlchemy versión antigua | Actualizar: `pip install -U sqlalchemy` |
