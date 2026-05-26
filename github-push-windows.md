---
description: Guía paso a paso para subir un proyecto a GitHub desde Windows sin permisos de administrador: configuración inicial de git, autenticación con Git Credential Manager, creación de repo, .gitignore para proyectos Python/Flask, primer push y flujo de commits posteriores.
---

Flujo consolidado para publicar proyectos en GitHub desde Windows corporativo (sin permisos de admin, sin GitHub CLI).

## Prerequisitos

- **Git para Windows** instalado (incluye Git Credential Manager automáticamente)
- Cuenta GitHub activa en el browser

Verificar:
```powershell
git --version          # debe mostrar versión
git credential-manager --version   # debe mostrar versión (viene con Git)
```

> **Sin permisos de admin:** GitHub CLI (`gh`) requiere instalador MSI con admin. Usar Git Credential Manager en su lugar — autentica vía browser sin instalar nada extra.

---

## Paso 1 — Configurar identidad (solo una vez por máquina)

```powershell
git config --global user.name  "tu-usuario-github"
git config --global user.email "tu@email.com"
```

Verificar:
```powershell
git config --global user.name
git config --global user.email
```

---

## Paso 2 — Crear el repositorio en GitHub

1. Abrir **https://github.com/new** en el browser
2. Completar:
   - **Repository name:** `nombre-del-proyecto`
   - **Visibility:** Private (recomendado para código interno)
   - **NO** marcar "Add a README", "Add .gitignore" ni "Choose a license" — se crean localmente
3. Click **Create repository**
4. Copiar la URL: `https://github.com/usuario/nombre-del-proyecto.git`

---

## Paso 3 — Crear `.gitignore`

Crear en la raíz del proyecto antes de `git init`. Plantilla para proyectos Python/Flask:

```gitignore
# Datos sensibles / operacionales
data/*.csv
data/*.xlsx
data/cache/
resultados/
outputs/

# Archivos de configuración local con credenciales
.env
config_local.py

# Python
__pycache__/
*.py[cod]
*.pyo
.eggs/
dist/
build/
*.egg-info/
.venv/
venv/
env/

# Claude Code
.claude/

# IDE / OS
.vscode/
.idea/
Thumbs.db
.DS_Store
desktop.ini

# Logs / temporales
*.log
*.tmp
*.bak
```

> **Regla:** Los datos reales (Excel, CSV de producción) nunca van a GitHub aunque el repo sea privado. Subir solo código y configuración sin credenciales.

---

## Paso 4 — Crear `requirements.txt`

```powershell
# Obtener dependencias del entorno actual
pip freeze | Select-String "flask|pandas|numpy|openpyxl"
```

Crear `requirements.txt` manualmente con las dependencias relevantes:
```
Flask==3.1.1
pandas==2.3.1
numpy==2.3.1
openpyxl==3.1.5
```

---

## Paso 5 — Inicializar git y primer push

```powershell
# Ir al directorio del proyecto
cd "C:\ruta\al\proyecto"

# Inicializar repo local
git init

# Agregar todos los archivos (respetando .gitignore)
git add .

# Verificar qué se va a subir ANTES de commitear
git status --short

# Commit inicial
git commit -m "Initial commit: descripción breve del proyecto"

# Conectar con GitHub y subir
git remote add origin https://github.com/usuario/nombre-repo.git
git branch -M main
git push -u origin main
```

Al ejecutar `git push` por primera vez, **Git Credential Manager abre el browser automáticamente** para autenticarse con GitHub. Autorizar y volver al terminal.

---

## Flujo de commits posteriores

```powershell
# Ver qué cambió
git status

# Agregar todos los cambios
git add .

# O agregar archivos específicos
git add app.py traspaso/vcc.py

# Commitear con mensaje descriptivo
git commit -m "Feat: agregar módulo VCC con Enfoque A y B"

# Subir
git push
```

---

## Mensajes de commit — convención recomendada

| Prefijo | Cuándo usarlo |
|---|---|
| `Feat:` | Nueva funcionalidad |
| `Fix:` | Corrección de bug |
| `Refactor:` | Reestructura sin cambio de comportamiento |
| `Docs:` | Solo documentación |
| `Style:` | Cambios de UI/CSS sin lógica |
| `Data:` | Actualización de mappings.json u otros configs de datos |

---

## Verificar qué archivos se ignoraron

```powershell
# Ver archivos ignorados por .gitignore
git status --ignored

# Ver si un archivo específico está siendo ignorado y por qué
git check-ignore -v data/aguas_abajo.csv
```

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `git push` pide usuario/contraseña en terminal | GCM no está activo | Verificar `git credential-manager --version`; si falta, reinstalar Git para Windows |
| `remote origin already exists` | Ya hay un remote configurado | `git remote set-url origin https://...nueva-url.git` |
| Archivo sensible subido por error | Faltó en `.gitignore` antes del commit | Ver sección "Quitar archivo ya subido" abajo |
| `LF will be replaced by CRLF` (warnings) | Normal en Windows | No es error; git normaliza saltos de línea automáticamente |
| `error: src refspec main does not match any` | Nunca se hizo commit | Hacer `git add .` + `git commit` antes del push |

---

## Quitar un archivo ya subido por error

```powershell
# Quitar del tracking sin borrar el archivo local
git rm --cached ruta/al/archivo.xlsx

# Agregar al .gitignore para que no vuelva
echo "ruta/al/archivo.xlsx" >> .gitignore

# Commitear la eliminación
git add .gitignore
git commit -m "Fix: quitar archivo sensible del repo"
git push
```

> El archivo sigue en el historial de git. Si contiene datos muy sensibles, hay que reescribir el historial con `git filter-repo` (más avanzado).

---

## Ver historial de commits

```powershell
# Historial resumido
git log --oneline

# Últimos 5 commits
git log --oneline -5

# Ver qué cambió en el último commit
git show --stat HEAD
```
