---
description: Patrón para crear launchers GUI en Tkinter que ejecutan scripts Python como subprocesos con consola de salida en tiempo real. Usar cuando el usuario necesite una interfaz de doble clic para scripts CLI, un launcher con formulario de parámetros, o quiera mostrar el stdout/stderr de un proceso en una ventana.
---

Patrón de launcher Tkinter para scripts Python con formulario de parámetros y consola de salida en tiempo real.

## Estructura base

```
lanzar.py      ← launcher GUI (doble clic)
lanzar.bat     ← wrapper para doble clic en Windows
src/script.py  ← script principal que acepta argumentos CLI
```

`lanzar.bat`:
```bat
@echo off
cd /d "%~dp0"
python lanzar.py
```

---

## Clase App (patrón completo)

```python
import os, sys, subprocess, threading
import tkinter as tk
from tkinter import ttk, messagebox
from datetime import datetime

ROOT_DIR   = os.path.dirname(os.path.abspath(__file__))
SCRIPT     = os.path.join(ROOT_DIR, "src", "mi_script.py")
PYTHON_EXE = sys.executable   # mismo Python que corre el launcher

class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Mi Herramienta — Launcher")
        self.resizable(False, False)
        self._proceso = None
        self._build_ui()
        self._center()

    def _build_ui(self):
        # Banner corporativo
        banner = tk.Frame(self, bg="#B0794B", pady=12)
        banner.pack(fill="x")
        tk.Label(banner, text="NOMBRE HERRAMIENTA",
                 font=("Segoe UI", 14, "bold"),
                 fg="white", bg="#B0794B").pack()

        # Formulario con campos
        form = tk.Frame(self, padx=28, pady=18)
        form.pack(fill="x")
        # ... agregar campos aquí ...

        # Botones
        btn_frame = tk.Frame(self, padx=28)
        btn_frame.pack(fill="x", pady=(0, 14))
        self.btn_run = tk.Button(btn_frame, text="  Ejecutar  ",
                                  command=self._ejecutar)
        self.btn_run.pack(side="left")
        self.btn_stop = tk.Button(btn_frame, text="  Detener  ",
                                   command=self._detener, state="disabled")
        self.btn_stop.pack(side="left", padx=(10, 0))

        # Consola de salida
        console = tk.Frame(self, padx=2, pady=2)
        console.pack(fill="both", expand=True, padx=14, pady=(0, 14))
        self.txt_out = tk.Text(console, font=("Consolas", 9),
                                bg="#1E1E1E", fg="#D4D4D4",
                                height=18, state="disabled", wrap="word")
        sb = ttk.Scrollbar(console, command=self.txt_out.yview)
        self.txt_out.configure(yscrollcommand=sb.set)
        sb.pack(side="right", fill="y")
        self.txt_out.pack(fill="both", expand=True)
        # Tags de color
        self.txt_out.tag_config("ok",    foreground="#4EC9B0")
        self.txt_out.tag_config("warn",  foreground="#DCDCAA")
        self.txt_out.tag_config("error", foreground="#F44747")
        self.txt_out.tag_config("info",  foreground="#9CDCFE")
        self.txt_out.tag_config("dim",   foreground="#888888")

    def _log(self, texto: str, tag: str = ""):
        self.txt_out.config(state="normal")
        self.txt_out.insert("end", texto, tag)
        self.txt_out.see("end")
        self.txt_out.config(state="disabled")

    def _log_line(self, linea: str):
        """Detecta tipo de línea y aplica tag de color."""
        linea = linea.rstrip("\n")
        if not linea:
            return
        tag = ""
        l = linea.lower()
        if any(k in l for k in ("error", "traceback", "exception")):
            tag = "error"
        elif any(k in l for k in ("warn", "advertencia")):
            tag = "warn"
        elif any(k in l for k in ("ok", "listo", "generado", "info")):
            tag = "ok"
        self._log(linea + "\n", tag)

    def _ejecutar(self):
        cmd = self._construir_cmd()   # implementar según el formulario
        if cmd is None:
            return
        self.txt_out.config(state="normal")
        self.txt_out.delete("1.0", "end")
        self.txt_out.config(state="disabled")
        self._log(f"$ {' '.join(cmd)}\n\n", "dim")
        self.btn_run.config(state="disabled")
        self.btn_stop.config(state="normal")
        threading.Thread(target=self._correr, args=(cmd,), daemon=True).start()

    def _correr(self, cmd: list[str]):
        try:
            self._proceso = subprocess.Popen(
                cmd,
                cwd=os.path.join(ROOT_DIR, "src"),
                stdout=subprocess.PIPE,
                stderr=subprocess.STDOUT,
                text=True, encoding="utf-8", errors="replace",
            )
            for linea in self._proceso.stdout:
                self.after(0, self._log_line, linea)   # ← thread-safe via after()
            self._proceso.wait()
            exito = self._proceso.returncode == 0
            self.after(0, self._finalizado, exito)
        except Exception as exc:
            self.after(0, self._log, f"\nERROR: {exc}\n", "error")
            self.after(0, self._finalizado, False)

    def _finalizado(self, exito: bool):
        ts = datetime.now().strftime("%H:%M:%S")
        if exito:
            self._log(f"\n[{ts}] Completado correctamente.\n", "ok")
        else:
            self._log(f"\n[{ts}] El proceso terminó con errores.\n", "error")
        self.btn_run.config(state="normal")
        self.btn_stop.config(state="disabled")
        self._proceso = None

    def _detener(self):
        if self._proceso and self._proceso.poll() is None:
            self._proceso.terminate()
            self._log("\n[!] Proceso detenido por el usuario.\n", "warn")
        self.btn_stop.config(state="disabled")
        self.btn_run.config(state="normal")

    def _center(self):
        self.update_idletasks()
        w, h = self.winfo_width(), self.winfo_height()
        sw, sh = self.winfo_screenwidth(), self.winfo_screenheight()
        self.geometry(f"+{(sw-w)//2}+{(sh-h)//2}")

if __name__ == "__main__":
    App().mainloop()
```

---

## Helpers para campos con placeholder

```python
def _placeholder(entry: tk.Entry, texto: str):
    entry.insert(0, texto)
    entry.config(fg="#999999")
    entry.bind("<FocusIn>",  lambda e: (entry.delete(0, "end"), entry.config(fg="#2B1D0E")) if entry.get() == texto else None)
    entry.bind("<FocusOut>", lambda e: (entry.insert(0, texto), entry.config(fg="#999999")) if not entry.get() else None)

def _get_entry(entry: tk.Entry, placeholder: str) -> str:
    val = entry.get().strip()
    return "" if val == placeholder else val
```

---

## Consideraciones clave

- **`self.after(0, fn, arg)`** es el único modo seguro de actualizar la UI desde un hilo secundario.
- Usar `daemon=True` en el hilo para que no bloquee el cierre de la ventana.
- `stderr=subprocess.STDOUT` captura tanto stdout como stderr en el mismo stream.
- El `cwd` del subproceso debe apuntar al directorio donde el script resuelve sus imports relativos.

---

## Paleta corporativa Enel (reutilizar)

```python
COLOR_NARANJA = "#B0794B"
COLOR_OSCURO  = "#2B1D0E"
COLOR_FONDO   = "#F5F0EB"
COLOR_BLANCO  = "#FFFFFF"
COLOR_TEXTO   = "#2B1D0E"
COLOR_EXITO   = "#2E7D32"
COLOR_ERROR   = "#C62828"
```
