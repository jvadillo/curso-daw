# Almacenamiento en Cliente

Los navegadores modernos ofrecen varios mecanismos para persistir datos en el lado del cliente, sin necesidad de servidor. Cada uno tiene características y casos de uso distintos.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Explicar las diferencias entre cookies, localStorage, sessionStorage e IndexedDB.
    - Leer, escribir y eliminar datos en localStorage y sessionStorage con JavaScript.
    - Gestionar cookies con JavaScript y PHP.
    - Elegir el mecanismo de almacenamiento adecuado según el caso de uso.

---

## Visión general

| | Cookies | localStorage | sessionStorage | IndexedDB |
|--|---------|-------------|----------------|-----------|
| **Capacidad** | ~4 KB | ~5-10 MB | ~5-10 MB | Cientos de MB |
| **Persiste** | Configurable (fecha) | Indefinido | Tab/sesión | Indefinido |
| **Accesible desde** | JS + PHP | Solo JS | Solo JS | Solo JS |
| **Enviado al servidor** | Sí (automático) | No | No | No |
| **Tipo de datos** | Texto | Texto | Texto | Objetos JS |

---

## Cookies

Las cookies son pequeños fragmentos de texto que el navegador envía automáticamente al servidor en cada petición.

### Gestión desde PHP

```php title="Crear una cookie"
<?php
// setcookie(nombre, valor, opciones)
setcookie('tema', 'oscuro', [
    'expires'  => time() + 60 * 60 * 24 * 30,  // 30 días
    'path'     => '/',
    'secure'   => true,      // Solo HTTPS
    'httponly' => true,       // No accesible desde JS
    'samesite' => 'Strict',   // Protección CSRF
]);
```

```php title="Leer y eliminar cookies"
<?php
// Leer
$tema = $_COOKIE['tema'] ?? 'claro';

// Eliminar (fecha en el pasado)
setcookie('tema', '', ['expires' => time() - 1, 'path' => '/']);
```

### Gestión desde JavaScript

```javascript title="cookies.js"
// Crear
document.cookie = "idioma=es; max-age=2592000; path=/; SameSite=Strict";

// Leer (requiere parseo manual)
function getCookie(nombre) {
    const valor = `; ${document.cookie}`;
    const partes = valor.split(`; ${nombre}=`);
    if (partes.length === 2) return partes.pop().split(';').shift();
    return null;
}

console.log(getCookie('idioma')); // "es"

// Eliminar
document.cookie = "idioma=; max-age=0; path=/";
```

!!! warning "Cookies y seguridad"
    - Nunca almacenes datos sensibles (contraseñas, datos bancarios) en cookies.
    - Usa siempre `httponly: true` para cookies de sesión (impide acceso desde JS).
    - Usa `secure: true` en producción (solo HTTPS).
    - Usa `samesite: 'Strict'` o `'Lax'` para protegerte de CSRF.

---

## localStorage

`localStorage` almacena datos como pares clave-valor de forma permanente (hasta que el usuario los borre o el código los elimine).

```javascript title="localStorage básico"
// Guardar
localStorage.setItem('usuario', 'María');
localStorage.setItem('preferencias', JSON.stringify({ tema: 'oscuro', idioma: 'es' }));

// Leer
const usuario = localStorage.getItem('usuario');
const prefs = JSON.parse(localStorage.getItem('preferencias'));
console.log(prefs.tema); // "oscuro"

// Eliminar un elemento
localStorage.removeItem('usuario');

// Limpiar todo
localStorage.clear();
```

```javascript title="Ejemplo práctico: carrito persistente"
function guardarCarrito(items) {
    localStorage.setItem('carrito', JSON.stringify(items));
}

function cargarCarrito() {
    const datos = localStorage.getItem('carrito');
    return datos ? JSON.parse(datos) : [];
}

// Uso
let carrito = cargarCarrito();
carrito.push({ id: 42, nombre: 'Teclado', cantidad: 1 });
guardarCarrito(carrito);
```

---

## sessionStorage

Igual que `localStorage` pero **los datos se borran al cerrar la pestaña o el navegador**. Ideal para datos temporales de una sesión de uso.

```javascript title="sessionStorage"
// Misma API que localStorage
sessionStorage.setItem('paso_formulario', '2');
const paso = parseInt(sessionStorage.getItem('paso_formulario'));

// Guardar estado de un wizard multipaso
function guardarPasoActual(datos, paso) {
    sessionStorage.setItem(`paso_${paso}`, JSON.stringify(datos));
    sessionStorage.setItem('paso_actual', paso.toString());
}

function recuperarPaso(paso) {
    const datos = sessionStorage.getItem(`paso_${paso}`);
    return datos ? JSON.parse(datos) : null;
}
```

---

## IndexedDB

IndexedDB es una base de datos NoSQL en el navegador. Permite almacenar grandes volúmenes de datos estructurados, incluyendo archivos y blobs.

```javascript title="IndexedDB con la API wrapper idb"
// npm install idb
import { openDB } from 'idb';

async function inicializarDB() {
    return openDB('mi-app', 1, {
        upgrade(db) {
            const store = db.createObjectStore('productos', { keyPath: 'id' });
            store.createIndex('nombre', 'nombre');
        },
    });
}

async function guardarProducto(producto) {
    const db = await inicializarDB();
    await db.put('productos', producto);
}

async function obtenerProducto(id) {
    const db = await inicializarDB();
    return db.get('productos', id);
}

async function listarProductos() {
    const db = await inicializarDB();
    return db.getAll('productos');
}
```

!!! info "Cuándo usar IndexedDB"
    - Aplicaciones que necesitan funcionar **offline** (Progressive Web Apps).
    - Cacheo de grandes cantidades de datos del servidor.
    - Editores en línea que guardan borradores localmente.

---

## Comparativa de casos de uso

| Caso de uso | Mecanismo recomendado |
|-------------|----------------------|
| Preferencias de tema (oscuro/claro) | `localStorage` |
| Token de autenticación (seguro) | Cookie `httponly` |
| Estado de un formulario multipaso | `sessionStorage` |
| Carrito de compra (sin cuenta) | `localStorage` |
| Caché de datos para modo offline | `IndexedDB` |
| Identificador de sesión de usuario | Cookie `httponly + secure` |
| Filtros de búsqueda activos | `sessionStorage` |

---

## Resumen

!!! success "Puntos clave"
    - Las **cookies** se envían automáticamente al servidor; usa `httponly` y `secure`.
    - **localStorage** persiste indefinidamente y es accesible solo desde JS.
    - **sessionStorage** se borra al cerrar la pestaña; ideal para estados temporales.
    - **IndexedDB** es una BD en el navegador para grandes volúmenes de datos.
    - Nunca almacenes datos sensibles en localStorage/sessionStorage (vulnerables a XSS).

---

## Ejercicios

??? example "Ejercicio 1 — Carrito con localStorage"
    Crea una página HTML+JS con:
    - Un listado de 5 productos con botón "Añadir al carrito".
    - Un contador en la cabecera que muestre el número de artículos en el carrito.
    - El carrito debe persistir al recargar la página (usa `localStorage`).
    - Un botón "Vaciar carrito" que elimine los datos.

    ??? success "Pistas"
        ```javascript
        // Estructura del carrito en localStorage
        // clave: "carrito"
        // valor: JSON array de { id, nombre, cantidad }

        function actualizarContador() {
            const carrito = JSON.parse(localStorage.getItem('carrito') ?? '[]');
            const total = carrito.reduce((acc, item) => acc + item.cantidad, 0);
            document.getElementById('contador').textContent = total;
        }
        ```

??? example "Ejercicio 2 — Preferencias de usuario"
    Implementa un selector de tema (claro/oscuro) que:
    - Aplique la clase `tema-oscuro` al `<body>` cuando esté activo.
    - Guarde la preferencia en `localStorage`.
    - Recupere la preferencia al cargar la página (antes de que se muestre el contenido para evitar parpadeo).
