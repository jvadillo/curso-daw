# APIs y Webservices

Las APIs (Application Programming Interfaces) permiten que aplicaciones distintas se comuniquen entre sí. En el desarrollo web moderno, las APIs REST son el estándar para exponer funcionalidad del servidor y consumirla desde el cliente (navegador, móvil, otra aplicación).

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Explicar qué es una API REST y sus principios fundamentales.
    - Crear endpoints JSON con PHP.
    - Consumir una API REST desde JavaScript con `fetch()`.
    - Manejar errores y estados de carga en peticiones asíncronas.
    - Diseñar URLs RESTful coherentes.

---

## ¿Qué es una API REST?

**REST** (Representational State Transfer) es un estilo arquitectónico para diseñar APIs HTTP basado en estos principios:

1. **Sin estado**: cada petición contiene toda la información necesaria; el servidor no guarda contexto entre peticiones.
2. **Recursos**: todo se modela como un recurso con una URL.
3. **Verbos HTTP**: `GET` (leer), `POST` (crear), `PUT`/`PATCH` (actualizar), `DELETE` (eliminar).
4. **Representaciones**: los recursos se sirven en JSON (principalmente).

### Diseño de URLs RESTful

| Operación | URL | Verbo HTTP |
|-----------|-----|-----------|
| Listar productos | `/api/productos` | GET |
| Obtener producto | `/api/productos/42` | GET |
| Crear producto | `/api/productos` | POST |
| Actualizar producto | `/api/productos/42` | PUT / PATCH |
| Eliminar producto | `/api/productos/42` | DELETE |

```mermaid
sequenceDiagram
    participant C as 🌐 Cliente (JS)
    participant A as ⚙️ API PHP
    participant DB as 🗃️ MySQL

    C->>A: GET /api/productos?pagina=2
    A->>DB: SELECT * FROM productos LIMIT 10 OFFSET 10
    DB-->>A: 10 registros
    A-->>C: 200 OK + JSON {datos: [...], meta: {...}}

    C->>A: POST /api/productos (body JSON)
    A->>A: Validar datos
    A->>DB: INSERT INTO productos...
    DB-->>A: id = 43
    A-->>C: 201 Created + JSON {id: 43, ...}
```

---

## Crear una API en PHP

```php title="api/productos.php — Endpoint simple"
<?php
header('Content-Type: application/json; charset=utf-8');
header('Access-Control-Allow-Origin: *');  // Solo en desarrollo
header('Access-Control-Allow-Methods: GET, POST, PUT, DELETE');
header('Access-Control-Allow-Headers: Content-Type, Authorization');

require_once __DIR__ . '/../config/database.php';

$pdo    = getDbConnection();
$method = $_SERVER['REQUEST_METHOD'];

function jsonResponse(mixed $data, int $status = 200): never
{
    http_response_code($status);
    echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR);
    exit;
}

function jsonError(string $mensaje, int $status = 400): never
{
    jsonResponse(['error' => $mensaje], $status);
}

// Parsear el body para POST/PUT
$body = [];
if (in_array($method, ['POST', 'PUT', 'PATCH'])) {
    $body = json_decode(file_get_contents('php://input'), true) ?? [];
}

switch ($method) {
    case 'GET':
        $stmt = $pdo->query('SELECT id, nombre, precio, stock FROM productos WHERE activo = 1');
        jsonResponse(['datos' => $stmt->fetchAll()]);

    case 'POST':
        $nombre = trim($body['nombre'] ?? '');
        $precio = filter_var($body['precio'] ?? null, FILTER_VALIDATE_FLOAT);

        if ($nombre === '' || $precio === false || $precio <= 0) {
            jsonError('nombre y precio (positivo) son obligatorios', 422);
        }

        $stmt = $pdo->prepare(
            'INSERT INTO productos (nombre, precio, activo) VALUES (:nombre, :precio, 1)'
        );
        $stmt->execute([':nombre' => $nombre, ':precio' => $precio]);
        $id = (int)$pdo->lastInsertId();

        jsonResponse(['id' => $id, 'nombre' => $nombre, 'precio' => $precio], 201);

    default:
        jsonError('Método no permitido', 405);
}
```

---

## Consumir la API con Fetch API (JavaScript)

```javascript title="GET — Obtener recursos"
async function obtenerProductos() {
    try {
        const response = await fetch('/api/productos');

        if (!response.ok) {
            throw new Error(`Error ${response.status}: ${response.statusText}`);
        }

        const data = await response.json();
        return data.datos;
    } catch (error) {
        console.error('Error al obtener productos:', error);
        throw error;
    }
}
```

```javascript title="POST — Crear un recurso"
async function crearProducto(nombre, precio) {
    const response = await fetch('/api/productos', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ nombre, precio }),
    });

    if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.error ?? 'Error desconocido');
    }

    return response.json(); // { id, nombre, precio }
}
```

```javascript title="PUT — Actualizar un recurso"
async function actualizarProducto(id, datos) {
    const response = await fetch(`/api/productos/${id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(datos),
    });

    if (!response.ok) throw new Error(`Error ${response.status}`);
    return response.json();
}
```

```javascript title="DELETE — Eliminar un recurso"
async function eliminarProducto(id) {
    const response = await fetch(`/api/productos/${id}`, {
        method: 'DELETE',
    });

    if (!response.ok) throw new Error(`Error ${response.status}`);
    return response.status === 204; // No Content
}
```

---

## Ejemplo completo: lista de productos dinámica

```html title="index.html"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Productos</title>
</head>
<body>
<h1>Catálogo de productos</h1>
<div id="estado"></div>
<ul id="lista-productos"></ul>

<h2>Añadir producto</h2>
<form id="form-producto">
    <input type="text" id="nombre" placeholder="Nombre" required>
    <input type="number" id="precio" placeholder="Precio" step="0.01" min="0" required>
    <button type="submit">Añadir</button>
</form>

<script>
const lista = document.getElementById('lista-productos');
const estado = document.getElementById('estado');

function mostrarError(msg) {
    estado.textContent = '❌ ' + msg;
    estado.style.color = 'red';
}

function mostrarExito(msg) {
    estado.textContent = '✅ ' + msg;
    estado.style.color = 'green';
}

async function cargarProductos() {
    try {
        const productos = await obtenerProductos();
        lista.innerHTML = productos.map(p => `
            <li>
                <strong>${escapeHtml(p.nombre)}</strong> — ${p.precio} €
                <button onclick="borrar(${p.id})">Eliminar</button>
            </li>
        `).join('');
    } catch {
        mostrarError('No se pudo cargar la lista.');
    }
}

async function borrar(id) {
    if (!confirm('¿Eliminar producto?')) return;
    try {
        await eliminarProducto(id);
        mostrarExito('Producto eliminado.');
        cargarProductos();
    } catch (e) {
        mostrarError(e.message);
    }
}

document.getElementById('form-producto').addEventListener('submit', async (e) => {
    e.preventDefault();
    const nombre = document.getElementById('nombre').value;
    const precio = parseFloat(document.getElementById('precio').value);
    try {
        await crearProducto(nombre, precio);
        mostrarExito('Producto creado.');
        e.target.reset();
        cargarProductos();
    } catch (e) {
        mostrarError(e.message);
    }
});

function escapeHtml(text) {
    const div = document.createElement('div');
    div.appendChild(document.createTextNode(text));
    return div.innerHTML;
}

cargarProductos();
</script>
</body>
</html>
```

---

## Códigos de estado HTTP

| Código | Significado | Cuándo usarlo |
|--------|-------------|---------------|
| 200 | OK | GET exitoso |
| 201 | Created | POST exitoso (recurso creado) |
| 204 | No Content | DELETE exitoso |
| 400 | Bad Request | Error de validación |
| 401 | Unauthorized | No autenticado |
| 403 | Forbidden | Autenticado pero sin permisos |
| 404 | Not Found | Recurso no existe |
| 422 | Unprocessable Entity | Datos válidos pero no procesables |
| 500 | Internal Server Error | Error del servidor |

---

## Resumen

!!! success "Puntos clave"
    - Una **API REST** usa URLs como recursos y verbos HTTP para las operaciones.
    - PHP sirve JSON con `Content-Type: application/json` y `json_encode()`.
    - **`fetch()`** en JS es asíncrono; usa `async/await` para código legible.
    - Valida **siempre** los datos recibidos en el servidor, independientemente del cliente.
    - Usa los **códigos de estado HTTP** correctos para indicar el resultado.

---

## Ejercicios

??? example "Ejercicio 1 — API de tareas (Todo List)"
    Crea una API REST PHP para gestionar tareas:
    - `GET /api/tareas` — devuelve todas las tareas.
    - `POST /api/tareas` — crea una nueva tarea (`{ titulo, completada: false }`).
    - `PATCH /api/tareas/{id}` — actualiza el estado `completada`.
    - `DELETE /api/tareas/{id}` — elimina una tarea.

    Crea también la interfaz HTML+JS que consuma la API.

    ??? success "Estructura de datos"
        ```json
        {
          "id": 1,
          "titulo": "Aprender PHP",
          "completada": false,
          "creadaEn": "2024-03-15 10:30:00"
        }
        ```
