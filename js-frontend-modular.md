---
description: Patrón para modularizar un HTML monolítico en archivos CSS/JS separados con estado global compartido, orden de dependencias y correcciones de bugs típicos. Usar cuando un archivo HTML supera ~500 líneas mezclando estilos, lógica y estructura, o cuando se necesita debuggear una sección específica sin afectar el resto.
---

Patrón para dividir un HTML monolítico en módulos CSS/JS mantenibles.

## Estructura objetivo

```
proyecto/
├── app.html           ← solo estructura HTML + <link> y <script>
├── css/
│   └── estilos.css    ← todos los <style>
└── js/
    ├── config.js      ← variables globales y constantes (carga primero)
    ├── utils.js       ← funciones puras sin efectos (formateo, helpers)
    ├── auth.js        ← autenticación / permisos
    ├── api.js         ← fetch al backend
    ├── dashboard.js   ← renderizado de KPIs y paneles
    ├── charts.js      ← gráficos (Chart.js, etc.)
    ├── buscador.js    ← filtros y renderizado de tablas
    ├── editores.js    ← operaciones CRUD
    └── formulario.js  ← formularios de creación
```

---

## HTML resultante (solo referencias)

```html
<head>
    <!-- librerías externas primero -->
    <link  href="https://cdn.../bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.../bootstrap.bundle.min.js"></script>
    <script src="https://cdn.../chart.js"></script>

    <!-- estilos propios -->
    <link rel="stylesheet" href="css/estilos.css">
</head>
<body onload="inicializarBase()">

    <!-- solo HTML estructural, sin lógica ni estilos inline -->

    <!-- scripts propios al final del body, en orden de dependencias -->
    <script src="js/config.js"></script>
    <script src="js/utils.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script src="js/dashboard.js"></script>
    <script src="js/charts.js"></script>
    <script src="js/buscador.js"></script>
    <script src="js/editores.js"></script>
    <script src="js/formulario.js"></script>
</body>
```

**Orden obligatorio**: `config.js` siempre primero (define las variables globales
que todos los demás módulos usan). Los scripts se cargan en orden de declaración.

---

## config.js — estado global compartido

```javascript
// Constantes de configuración
const API_BASE = (
    window.location.protocol === 'file:' ||
    window.location.hostname === 'localhost'
) ? 'http://localhost:5000' : '';

// Estado mutable compartido entre módulos
let editandoIdx      = -1;
let editandoCabecera = false;
let accesoConcedido  = false;

// Instancias de gráficos (necesitan destruirse antes de recrearse)
let chartInstance       = null;
let chartStatusInstance = null;

// Datos en memoria
let dbGlobal = [];

// Esquema de columnas
const HEADERS = ["Col1", "Col2", ...];
```

---

## Bug típico: funciones que pasan datos sin envolver en {r, i}

Cuando se filtra `dbGlobal` para pasar a una función de renderizado que necesita
el índice original de cada fila, siempre envolver con `.map((r, i) => ({ r, i }))`:

```javascript
// ❌ INCORRECTO — renderizarVista recibe arrays crudos, item.r es undefined
const filtrado = dbGlobal.filter(r => r[0].includes(txt));
renderizarVista(filtrado, null, null);

// ✅ CORRECTO — cada item tiene {r: fila, i: índice_original}
const filtrado = dbGlobal
    .map((r, i) => ({ r, i }))
    .filter(item => (item.r[0] || "").toLowerCase().includes(txt));
renderizarVista(filtrado, null, null);
```

Esto es crítico cuando se usan los índices para editar/eliminar filas por posición.

---

## Bug típico: código duplicado con variables distintas

Al refactorizar HTML inline, es común que queden bloques duplicados con nombres
de variable distintos pero la misma lógica. Ejemplo del patrón incorrecto:

```javascript
// ❌ Duplicado — dos if/map para lo mismo
const top3Ejecutados = lista.slice(0, 3);
const topEjecutados  = lista.slice(0, 3);  // variable duplicada

if(top3Ejecutados.length > 0) {
    contenedor.innerHTML = top3Ejecutados.map(p => {   // ← abre map sin cerrar bien
if(topEjecutados.length > 0) {                         // ← segundo if anidado por error
    contenedor.innerHTML = topEjecutados.map(p => {
```

```javascript
// ✅ Correcto
const topEjecutados = lista.slice(0, 3);
if (topEjecutados.length > 0) {
    contenedor.innerHTML = topEjecutados.map(p => `...`).join('');
}
```

---

## Bug típico: referencias a elementos HTML inexistentes

Al mover lógica de un HTML monolítico, puede quedar código que referencia IDs
que existen en la versión original pero no en la nueva:

```javascript
// ❌ Lanza TypeError silencioso si #area-notas no existe
document.getElementById('area-notas').innerHTML = "";

// ✅ Verificar antes de acceder
const el = document.getElementById('area-notas');
if (el) el.innerHTML = "";
```

---

## Patrón de renderizado con reconstrucción lazy

Cuando una función de renderizado puede ser llamada con o sin datos pre-filtrados:

```javascript
function renderizarVista(filtrado, filtroVal, filtroTipo) {
    // Si no se entrega filtrado, reconstruirlo desde el estado actual de controles
    if (!filtrado) {
        const txt      = document.getElementById('txtBusqueda').value.toLowerCase().trim();
        const selProy  = document.getElementById('selProy').value;

        if (filtroVal && filtroTipo) {
            filtrado = dbGlobal.map((r, i) => ({ r, i }))
                .filter(item => (filtroTipo === 'proy' ? item.r[0] : item.r[3]) === filtroVal);
        } else if (selProy) {
            filtrado = dbGlobal.map((r, i) => ({ r, i })).filter(item => item.r[0] === selProy);
        } else {
            filtrado = [];
        }
    }
    // ... resto del renderizado
}
```

---

## Destruir gráficos Chart.js antes de recrear

```javascript
let chartInstance = null;  // declarar en config.js

function actualizarGrafico(datos) {
    const ctx = document.getElementById('miCanvas');
    if (!ctx) return;

    // SIEMPRE destruir la instancia anterior antes de crear una nueva
    if (chartInstance) chartInstance.destroy();

    chartInstance = new Chart(ctx, { ... });
}
```

Si no se destruye, Chart.js lanza errores de canvas reutilizado y los tooltips
se vuelven erráticos.

---

## Verificar que el servidor sirve subcarpetas

Si el servidor usa Flask con `send_from_directory(BASE_DIR, path)`, los archivos
en `css/estilos.css` y `js/config.js` se sirven correctamente sin cambios.

Si usa Python `http.server`, también funciona nativamente.

Validar en consola del navegador que no haya errores 404 para ningún `.js` o `.css`.
