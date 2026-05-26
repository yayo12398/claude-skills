---
description: Patrones para UI dinámica con Bootstrap 5 + JavaScript vanilla: tooltips seguros (container body), onclick seguro con objetos grandes via Map, secciones colapsables <details>, spinner global, toasts, tablas con doble encabezado y sub-filas, manejo de errores persistente. Usar cuando se construya una SPA Bootstrap 5 con datos generados dinámicamente en JS.
---

Patrones consolidados de Bootstrap 5 + JS vanilla usados en proyectos SPA de ENEL Chile.

## Tooltips Bootstrap — siempre `container: "body"`

```javascript
function initTooltips(container) {
  (container || document).querySelectorAll('[data-bs-toggle="tooltip"]').forEach(el => {
    bootstrap.Tooltip.getOrCreateInstance(el, {
      trigger:   "hover focus",
      container: "body",    // ← OBLIGATORIO para que no quede tapado
      placement: "top",
    });
  });
}
```

Llamar después de cada render dinámico que inserte tooltips:
```javascript
const div = document.getElementById("mi-contenedor");
div.innerHTML = renderizarTabla(datos);
initTooltips(div);
```

**Por qué:** Sin `container: "body"`, Bootstrap monta el tooltip dentro del contexto de apilamiento del elemento padre (ej: `<th>` de tabla). Si ese padre tiene `z-index` o `overflow`, el tooltip queda tapado. Con `container: "body"` se ancla siempre al tope del DOM.

**HTML del elemento:**
```html
<span data-bs-toggle="tooltip"
      data-bs-title="Explicación del campo"
      style="cursor:help">ⓘ</span>
```

---

## Tooltips CSS-only en HTML exportado (sin Bootstrap)

Para HTML auto-contenidos descargables, usar `::after` con apertura **hacia abajo** (`top: 125%`).

```css
.tip { position: relative; cursor: help; border-bottom: 1px dotted #888; }
.tip::after {
  content: attr(data-tip);
  position: absolute;
  top: 125%;            /* ← hacia abajo; NO usar bottom:125% (queda tapado en <thead>) */
  left: 50%;
  transform: translateX(-50%);
  background: #333; color: #fff;
  padding: 7px 11px; border-radius: 5px;
  font-size: 12px; line-height: 1.5; white-space: normal;
  width: 300px; text-align: left;
  opacity: 0; pointer-events: none; transition: opacity .18s; z-index: 9999;
}
.tip:hover::after { opacity: 1; }
/* Elevar la celda al hacer hover para que ::after no quede tapado por filas adyacentes */
th { position: relative; }
th:has(.tip:hover) { z-index: 100; }
```

```html
<span class="tip" data-tip="Corriente máxima bajo condiciones normales de operación">CN (A)</span>
```

---

## Onclick seguro con objetos grandes — patrón `Map`

**Problema:** `onclick="fn(${JSON.stringify(obj)})"` rompe si el objeto contiene `'`, `<`, `>`, `&` o es muy grande.

**Solución:** Guardar objetos en un `Map` global y pasar solo claves ligeras al `onclick`.

```javascript
// 1. Declarar el Map global
const _miMapa = new Map();   // clave "entidad__idx" → objeto completo

// 2. Al renderizar la lista, poblar el mapa
function renderLista(items) {
  _miMapa.clear();
  items.forEach(item => {
    _miMapa.set(`${item.nombre}__${item.idx}`, item);
  });
  // Generar HTML con onclick ligero
  return items.map(item => `
    <button onclick="miAccion('${item.nombre}', ${item.idx})">
      ${item.nombre}
    </button>
  `).join("");
}

// 3. En la función, recuperar el objeto del mapa
function miAccion(nombre, idx) {
  const item = _miMapa.get(`${nombre}__${idx}`);
  if (!item) { alert("Elemento no encontrado. Recarga la lista."); return; }
  // usar item...
}
```

**Cuándo usarlo:** Siempre que un `onclick` deba acceder a un objeto con más de 3-4 campos, strings con caracteres especiales, o estructuras anidadas.

---

## Secciones colapsables `<details>` — patrón Python (reportes HTML)

```python
def _bloque_plegable(titulo: str, contenido_html: str, abierto: bool = False) -> str:
    open_attr = " open" if abierto else ""
    return (
        f'<details class="bloque"{open_attr}>'
        f'<summary>{titulo}</summary>'
        f'<div class="bloque-body">{contenido_html}</div>'
        f'</details>'
    )
```

CSS recomendado:
```css
.bloque { border: 1px solid #dee2e6; border-radius: 6px; margin-bottom: 16px; }
.bloque > summary {
  padding: 10px 14px; cursor: pointer; font-weight: 600;
  background: #f8f9fa; border-radius: 6px; user-select: none;
}
.bloque[open] > summary { border-bottom: 1px solid #dee2e6; border-radius: 6px 6px 0 0; }
.bloque-body { padding: 14px; }
```

**Regla:** Tablas densas → plegable (cerrado por defecto). Gráficos → NO plegable (el canvas necesita estar visible al inicializarse Chart.js).

---

## Spinner global

```javascript
function spinner(on, msg = "") {
  const el = document.getElementById("spinner-overlay");
  const lbl = document.getElementById("spinner-label");
  if (el) el.classList.toggle("d-none", !on);
  if (lbl && msg) lbl.textContent = msg;
}

// Uso
spinner(true, "Calculando...");
try {
  await fetch("/api/simular", { method: "POST", body: JSON.stringify(payload) });
} finally {
  spinner(false);
}
```

HTML del overlay:
```html
<div id="spinner-overlay" class="d-none position-fixed top-0 start-0 w-100 h-100
     d-flex align-items-center justify-content-center"
     style="background:rgba(0,0,0,.35); z-index:9999;">
  <div class="text-center text-white">
    <div class="spinner-border mb-2" role="status"></div>
    <div id="spinner-label" class="fw-semibold fs-6">Cargando...</div>
  </div>
</div>
```

---

## Toast de confirmación

```javascript
function mostrarToast(msg, tipo = "success") {
  const toastEl = document.getElementById("mi-toast");
  const body    = document.getElementById("mi-toast-body");
  body.textContent = msg;
  toastEl.className = `toast align-items-center text-bg-${tipo} border-0`;
  bootstrap.Toast.getOrCreateInstance(toastEl, { delay: 3000 }).show();
}
```

```html
<div id="mi-toast" class="toast position-fixed bottom-0 end-0 m-3" role="alert">
  <div class="d-flex">
    <div id="mi-toast-body" class="toast-body"></div>
    <button type="button" class="btn-close btn-close-white me-2 m-auto"
            data-bs-dismiss="toast"></button>
  </div>
</div>
```

---

## Error persistente (no toast)

Para errores de proceso que el usuario debe leer antes de seguir:

```javascript
function mostrarError(msg) {
  const el = document.getElementById("panel-error");
  el.textContent = msg;
  el.classList.remove("d-none");
}
function ocultarError() {
  document.getElementById("panel-error").classList.add("d-none");
}
```

```html
<div id="panel-error" class="alert alert-danger d-none" role="alert"></div>
```

---

## Tabla con doble encabezado (rowspan / colspan)

```javascript
function tablaDobleHeader(datos) {
  return `
  <table class="table table-sm table-bordered">
    <thead>
      <tr>
        <th rowspan="2">Equipo</th>
        <th colspan="3" class="text-center">Enfoque A</th>
        <th colspan="3" class="text-center">Enfoque B</th>
        <th rowspan="2">Estado</th>
      </tr>
      <tr>
        <th>I base</th><th>I total</th><th>FU%</th>
        <th>I base</th><th>I total</th><th>FU%</th>
      </tr>
    </thead>
    <tbody>
      ${datos.map(fila => `
        <tr>
          <td>${fila.nombre}</td>
          <td class="text-end">${fila.a_base.toFixed(1)}</td>
          <td class="text-end">${fila.a_total.toFixed(1)}</td>
          <td class="text-end">${fila.a_pct.toFixed(1)}%</td>
          <td class="text-end">${fila.b_base.toFixed(1)}</td>
          <td class="text-end">${fila.b_total.toFixed(1)}</td>
          <td class="text-end">${fila.b_pct.toFixed(1)}%</td>
          <td class="text-center">${badgeEstado(fila.estado)}</td>
        </tr>
      `).join("")}
    </tbody>
  </table>`;
}
```

---

## stopPropagation en botones dentro de paneles plegables

Si hay un div con `onclick` para toggle y botones individuales dentro:

```javascript
// CORRECTO: stopPropagation en cada botón, no en el contenedor
function renderPanel(item) {
  return `
  <div onclick="togglePanel(${item.id})" style="cursor:pointer">
    <span style="pointer-events:none">▶ ${item.nombre}</span>  <!-- no captura clicks -->
    <button onclick="event.stopPropagation(); editar(${item.id})">Editar</button>
    <button onclick="event.stopPropagation(); eliminar(${item.id})">Eliminar</button>
  </div>`;
}
```

**Por qué:** Si el chevron/icono está dentro de un div con `stopPropagation`, los clicks sobre él no llegan al div padre → el panel no se puede re-abrir.
