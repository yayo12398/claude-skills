---
description: Patrón para persistencia local con SQLite usando solo la librería estándar: DDL + migraciones automáticas (ADD COLUMN IF NOT EXISTS), row_factory para acceso dict-like, almacenamiento de listas/dicts como JSON strings, y máquina de estados con auditoría. Usar cuando el proyecto necesite una base de datos local ligera con evolución de esquema sin ORM.
---

Patrón consolidado para SQLite usado en proyectos de análisis Enel (seguimiento de notificaciones, auditoría, etc.).

## Dependencias

```python
import json
import sqlite3
from datetime import datetime
from pathlib import Path
```

Solo librería estándar.

---

## Conexión con row_factory

```python
DB_PATH = Path(__file__).resolve().parent.parent / "data" / "mi_bd.db"

def get_conn() -> sqlite3.Connection:
    DB_PATH.parent.mkdir(parents=True, exist_ok=True)
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row  # acceso por nombre: row["campo"]
    return conn
```

---

## DDL + Migraciones automáticas

```python
_DDL = """
CREATE TABLE IF NOT EXISTS registros (
    id                   INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id      TEXT    NOT NULL UNIQUE,
    fecha_envio          TEXT,
    asunto               TEXT,
    body                 TEXT    DEFAULT '',
    destinatarios        TEXT    DEFAULT '[]',   -- JSON list
    tickets              TEXT    DEFAULT '[]',   -- JSON list
    estado               TEXT    DEFAULT 'sin_respuesta',
    cerrado_manualmente  INTEGER DEFAULT 0,
    fecha_cierre         TEXT,
    notas                TEXT    DEFAULT '',
    ultima_actualizacion TEXT
);

CREATE TABLE IF NOT EXISTS eventos (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id TEXT NOT NULL,
    fecha           TEXT,
    tipo            TEXT,
    detalle         TEXT    DEFAULT '',
    FOREIGN KEY (conversation_id) REFERENCES registros(conversation_id)
);
"""

def init_db() -> None:
    """Crea tablas si no existen y aplica migraciones."""
    with get_conn() as conn:
        conn.executescript(_DDL)
        # Migraciones: añadir columnas nuevas sin romper la BD existente
        _migrations = [
            ("registros", "body",               "TEXT DEFAULT ''"),
            ("registros", "fecha_ultimo_contacto", "TEXT DEFAULT ''"),
            ("eventos",   "body",               "TEXT DEFAULT ''"),
        ]
        for table, col, definition in _migrations:
            existing = [r[1] for r in conn.execute(f"PRAGMA table_info({table})").fetchall()]
            if col not in existing:
                conn.execute(f"ALTER TABLE {table} ADD COLUMN {col} {definition}")
                print(f"  [DB] Migración: {table}.{col} agregada")
```

---

## Upsert (INSERT o UPDATE sin tocar estado)

```python
def upsert_registro(conv_id: str, fecha: str, asunto: str,
                    destinatarios: list, tickets: list, body: str = "") -> None:
    """Inserta o actualiza. No toca estado ni cierre."""
    now = datetime.now().isoformat()
    with get_conn() as conn:
        existing = conn.execute(
            "SELECT id FROM registros WHERE conversation_id = ?", (conv_id,)
        ).fetchone()

        if existing:
            conn.execute("""
                UPDATE registros
                SET fecha_envio=?, asunto=?, body=?, destinatarios=?,
                    tickets=?, ultima_actualizacion=?
                WHERE conversation_id=?
            """, (
                fecha, asunto, body,
                json.dumps(destinatarios, ensure_ascii=False),
                json.dumps(tickets, ensure_ascii=False),
                now, conv_id
            ))
        else:
            conn.execute("""
                INSERT INTO registros
                    (conversation_id, fecha_envio, asunto, body,
                     destinatarios, tickets, ultima_actualizacion)
                VALUES (?, ?, ?, ?, ?, ?, ?)
            """, (
                conv_id, fecha, asunto, body,
                json.dumps(destinatarios, ensure_ascii=False),
                json.dumps(tickets, ensure_ascii=False),
                now
            ))
```

---

## Máquina de estados: cerrar / reabrir

```python
def cerrar(conv_id: str, notas: str = "") -> dict:
    """Cierre manual con auditoría. Retorna {'ok': True} o {'ok': False, 'error': ...}."""
    now = datetime.now().isoformat()
    with get_conn() as conn:
        row = conn.execute(
            "SELECT id FROM registros WHERE conversation_id=?", (conv_id,)
        ).fetchone()
        if not row:
            return {"ok": False, "error": "conversation_id no encontrado"}
        conn.execute("""
            UPDATE registros
            SET estado='cerrado', cerrado_manualmente=1,
                fecha_cierre=?, notas=?, ultima_actualizacion=?
            WHERE conversation_id=?
        """, (now, notas, now, conv_id))
        # Tabla de auditoría
        conn.execute("""
            INSERT INTO eventos (conversation_id, fecha, tipo, detalle)
            VALUES (?, ?, 'cierre', ?)
        """, (conv_id, now, notas))
    return {"ok": True}


def reabrir(conv_id: str) -> dict:
    now = datetime.now().isoformat()
    with get_conn() as conn:
        row = conn.execute(
            "SELECT tiene_respuesta FROM registros WHERE conversation_id=?", (conv_id,)
        ).fetchone()
        if not row:
            return {"ok": False, "error": "conversation_id no encontrado"}
        nuevo_estado = "respondido" if row["tiene_respuesta"] else "sin_respuesta"
        conn.execute("""
            UPDATE registros
            SET estado=?, cerrado_manualmente=0, fecha_cierre=NULL,
                notas='', ultima_actualizacion=?
            WHERE conversation_id=?
        """, (nuevo_estado, now, conv_id))
    return {"ok": True}
```

---

## Consultas con deserialización de JSON

```python
def get_all() -> list[dict]:
    """Retorna todos los registros con listas JSON deserializadas."""
    with get_conn() as conn:
        rows = conn.execute(
            "SELECT * FROM registros ORDER BY fecha_envio DESC"
        ).fetchall()

    result = []
    for r in rows:
        d = dict(r)
        for field in ("destinatarios", "tickets"):
            try:
                d[field] = json.loads(d[field] or "[]")
            except Exception:
                d[field] = []
        result.append(d)
    return result


def get_detalle(conv_id: str) -> dict | None:
    """Retorna registro principal + todos sus eventos hijos."""
    with get_conn() as conn:
        notif = conn.execute(
            "SELECT * FROM registros WHERE conversation_id=?", (conv_id,)
        ).fetchone()
        if not notif:
            return None
        n = dict(notif)
        for field in ("destinatarios", "tickets"):
            try:
                n[field] = json.loads(n[field] or "[]")
            except Exception:
                n[field] = []
        events = conn.execute("""
            SELECT * FROM eventos WHERE conversation_id=?
            ORDER BY fecha DESC
        """, (conv_id,)).fetchall()
        n["eventos"] = [dict(e) for e in events]
    return n
```

---

## Notas

- `row_factory = sqlite3.Row` permite `row["campo"]` y `dict(row)` — siempre activarlo.
- Las listas almacenadas como JSON (`"[]"`) deben deserializarse al leer; usar try/except por si el campo es NULL o string corrupto.
- `conn.executescript()` no soporta parámetros bind — úsalo solo para DDL.
- Las migraciones con `PRAGMA table_info(tabla)` son seguras: verifican antes de alterar.
- Para evitar "database is locked" en OneDrive, configurar `timeout=10` en `sqlite3.connect()`.
