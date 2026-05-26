# Claude Skills — Patrones de código reutilizables

Colección de patrones consolidados para proyectos Python/Flask/JS de análisis de datos en ENEL Chile.
Cada skill es un archivo `.md` con ejemplos de código listos para usar, convenciones y tabla de errores frecuentes.

---

## Índice por categoría

### 📊 Datos y Excel
| Skill | Descripción |
|---|---|
| [excel-pkl-cache](excel-pkl-cache.md) | Caché `.pkl` para Excel grandes — invalidación automática por `mtime` |
| [excel-pandas-output](excel-pandas-output.md) | Exportar DataFrames a Excel con múltiples hojas (openpyxl) |
| [excel-as-database](excel-as-database.md) | Usar `.xlsx` como base de datos persistente con pandas |
| [pandas-json-safe-export](pandas-json-safe-export.md) | Exportar pandas a JSON seguro: NaN/NaT/numpy types, reintentos OneDrive |
| [pandas-upsert-excel-repo](pandas-upsert-excel-repo.md) | Repositorio histórico Excel con upsert por clave primaria |
| [pandas-lookback-date-range](pandas-lookback-date-range.md) | Rangos de fechas dinámicos: lookback (`"7d"`, `"1m"`) y absoluto |

### 🌐 Web / Flask / API
| Skill | Descripción |
|---|---|
| [flask-spa-rest](flask-spa-rest.md) | Flask como backend SPA+REST: GET/POST/DELETE, descarga archivos, persistencia JSON |
| [flask-static-dashboard](flask-static-dashboard.md) | Flask sirviendo dashboard HTML estático con CORS y apertura automática en browser |
| [python-http-rest-local](python-http-rest-local.md) | Servidor HTTP local REST sin Flask — solo stdlib (`http.server`) |

### 📈 Visualización
| Skill | Descripción |
|---|---|
| [chartjs-python-flask](chartjs-python-flask.md) | Chart.js en Flask: serialización Python→JS, lifecycle en modales, tooltips, `maintainAspectRatio` |
| [chartjs-python-html-report](chartjs-python-html-report.md) | Chart.js en HTML exportado autónomo: callbacks, barras por estado, tablas colapsables |
| [matplotlib-base64-html](matplotlib-base64-html.md) | Gráficas matplotlib embebidas en HTML/correo como base64 |
| [plotly-interactive-html](plotly-interactive-html.md) | Plotly interactivo exportado a HTML offline: hover, anotaciones, hitos temporales |

### 🖥️ Frontend / HTML dinámico
| Skill | Descripción |
|---|---|
| [bootstrap5-dynamic-ui](bootstrap5-dynamic-ui.md) | Bootstrap 5 + JS: tooltips seguros, Map para onclick, `<details>`, spinner, toasts |
| [html-report-python](html-report-python.md) | Reportes HTML ejecutivos compatibles con Outlook: inline CSS, semáforos, alertas |
| [js-frontend-modular](js-frontend-modular.md) | Modularizar HTML monolítico en CSS/JS separados con estado global compartido |
| [python-transposed-metrics-table](python-transposed-metrics-table.md) | Tablas HTML transpuestas (filas=métricas, columnas=meses) con highlight de peor período |

### 🗄️ Base de datos
| Skill | Descripción |
|---|---|
| [mysql-sqlalchemy](mysql-sqlalchemy.md) | Conexión MySQL con SQLAlchemy + PyMySQL: engine, queries parametrizadas, listas IN |
| [sqlite-crud-migrations](sqlite-crud-migrations.md) | SQLite con stdlib: DDL, migraciones automáticas, `row_factory`, máquina de estados |

### 🐍 Python general
| Skill | Descripción |
|---|---|
| [argparse-ide-fallback](argparse-ide-fallback.md) | Scripts dual-mode: CLI con argparse + fallback para Spyder/Jupyter con valores hardcodeados |
| [configparser-ini-config](configparser-ini-config.md) | Credenciales y configuración en `.ini` con `configparser` |
| [dataclass-pipeline-parser](dataclass-pipeline-parser.md) | Parsear texto no estructurado con `@dataclass` como contenedores tipados |
| [regex-text-pipeline-es](regex-text-pipeline-es.md) | Regex para texto en español: acentos, meses, segmentación por secciones, lookahead |

### 🪟 Integración Windows / Office
| Skill | Descripción |
|---|---|
| [outlook-win32com](outlook-win32com.md) | Enviar correos y borradores en Outlook desde Python con `win32com` |
| [tkinter-launcher](tkinter-launcher.md) | Launcher GUI Tkinter para scripts CLI con consola de salida en tiempo real |

### 🚀 DevOps / Git
| Skill | Descripción |
|---|---|
| [github-push-windows](github-push-windows.md) | Subir proyectos a GitHub desde Windows sin admin: GCM, `.gitignore`, primer push, flujo diario |

---

## Cómo usar una skill

Claude Code carga automáticamente las skills disponibles desde `~/.claude/skills/`.
Al comenzar una tarea, Claude selecciona la skill relevante según la descripción del frontmatter.

También se pueden invocar explícitamente mencionando el nombre en el prompt:
> *"Crea un gráfico Chart.js con los datos mensuales"* → activa `chartjs-python-flask`

---

## Convención de formato

Cada skill tiene:
- **Frontmatter** con `description:` (una línea — criterio de selección automática)
- **Principio clave** — la regla más importante del patrón
- **Snippets listos para copiar** con contexto mínimo
- **Tabla de errores frecuentes** al final
