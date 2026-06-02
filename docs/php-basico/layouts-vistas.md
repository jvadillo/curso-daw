# Layouts y Vistas

A medida que una aplicación PHP crece, mezclar lógica PHP con HTML en el mismo archivo se convierte en un problema de mantenimiento. La separación de responsabilidades es el principio que nos guía para estructurar el código de forma limpia y escalable.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Identificar el problema de mezclar lógica PHP con presentación HTML.
    - Aplicar el principio de separación de responsabilidades en PHP.
    - Crear layouts reutilizables con `include` y `require`.
    - Organizar un proyecto PHP en carpetas con una estructura coherente.
    - Pasar datos desde el controlador a las vistas de forma segura.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1J19byS4JDTXv_Rm_oPYPMUYKVXVndzMEv3DroW1C7AU/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## El problema de mezclar HTML y PHP

Este es el antipatrón más común en PHP "espagueti":

```php title="❌ Mal — todo mezclado"
<?php
// Lógica de negocio mezclada con HTML
$pdo = new PDO('mysql:host=localhost;dbname=tienda', 'root', '');
$stmt = $pdo->query('SELECT * FROM productos');
$productos = $stmt->fetchAll(PDO::FETCH_ASSOC);
?>
<!DOCTYPE html>
<html>
<body>
<h1>Productos</h1>
<?php foreach ($productos as $p): ?>
<div>
    <h2><?= $p['nombre'] ?></h2>
    <p><?= number_format($p['precio'], 2) ?> €</p>
</div>
<?php endforeach; ?>
</body>
</html>
```

El problema: lógica de acceso a datos, lógica de negocio y presentación están **entrelazadas**. Cualquier cambio afecta a todo.

---

## Separación de responsabilidades

La solución es dividir el código en capas:

```mermaid
flowchart TD
    A["index.php\n(punto de entrada)"] --> B["Lógica PHP\n(obtener datos, validar)"]
    B --> C["Vista\ndocs/views/lista.php\n(solo presentación)"]
    A --> D["Layout\ndocs/views/layout.php\n(cabecera + pie)"]
    D --> C
```

---

## Layouts con `include` / `require`

### Estructura de carpetas

```
proyecto/
├── index.php
├── controllers/
│   └── productos.php
└── views/
    ├── layout/
    │   ├── header.php
    │   └── footer.php
    └── productos/
        └── lista.php
```

### El layout

```php title="views/layout/header.php"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title><?= htmlspecialchars($titulo ?? 'Mi Aplicación') ?></title>
    <link rel="stylesheet" href="/css/estilos.css">
</head>
<body>
<header>
    <nav>
        <a href="/">Inicio</a>
        <a href="/productos">Productos</a>
    </nav>
</header>
<main>
```

```php title="views/layout/footer.php"
</main>
<footer>
    <p>&copy; <?= date('Y') ?> Mi Aplicación</p>
</footer>
</body>
</html>
```

### La vista

```php title="views/productos/lista.php"
<h1><?= htmlspecialchars($titulo) ?></h1>

<?php if (empty($productos)): ?>
    <p>No hay productos disponibles.</p>
<?php else: ?>
    <div class="grid">
    <?php foreach ($productos as $producto): ?>
        <article class="card">
            <h2><?= htmlspecialchars($producto['nombre']) ?></h2>
            <p><?= number_format($producto['precio'], 2) ?> €</p>
        </article>
    <?php endforeach; ?>
    </div>
<?php endif; ?>
```

### El controlador

```php title="index.php"
<?php
// 1. Lógica: obtener datos
$titulo = "Catálogo de productos";
$productos = [
    ['nombre' => 'Teclado',  'precio' => 49.99],
    ['nombre' => 'Ratón',    'precio' => 29.99],
    ['nombre' => 'Monitor',  'precio' => 299.00],
];

// 2. Presentación: cargar layout + vista
require 'views/layout/header.php';
require 'views/productos/lista.php';
require 'views/layout/footer.php';
```

---

## Organización de carpetas recomendada

```
mi-proyecto/
├── public/              # Raíz pública del servidor web
│   ├── index.php        # Punto de entrada único
│   └── assets/
│       ├── css/
│       ├── js/
│       └── img/
├── src/                 # Código PHP (no accesible directamente)
│   ├── controllers/
│   └── models/
└── views/               # Plantillas HTML/PHP
    ├── layout/
    └── pages/
```

!!! tip "Raíz pública"
    Solo la carpeta `public/` debe ser accesible desde el servidor web. El resto del código PHP (modelos, controladores) debe estar **fuera** de la raíz pública.

---

## `require` vs `include`

| | `include` | `require` |
|-|-----------|-----------|
| Si el archivo no existe | Warning + continúa | **Error fatal** + detiene |
| Uso recomendado | Partes opcionales | Partes críticas (layouts, config) |

Usa siempre `require` o `require_once` para layouts y archivos de configuración.

---

## Resumen

!!! success "Puntos clave"
    - Separa la **lógica** de la **presentación**: los archivos de vista solo deben contener HTML con pequeñas expresiones PHP.
    - Usa `require` para incluir cabeceras, pies de página y layouts.
    - Pasa los datos a la vista como **variables** preparadas en el controlador.
    - Organiza el proyecto en carpetas: `public/`, `src/`, `views/`.
    - Escapa toda variable al mostrarla con `htmlspecialchars()`.

---

## Recursos complementarios

- [include — PHP Manual](https://www.php.net/manual/es/function.include.php)
- [require — PHP Manual](https://www.php.net/manual/es/function.require.php)
- [PHP The Right Way — Templating](https://phptherightway.com/#templating)

---

## Ejercicios

??? example "Ejercicio 1 — Refactorizar página monolítica"
    Toma el siguiente código "espagueti" y refactorízalo separando la lógica en un controlador y la presentación en una vista, con un layout común de cabecera y pie:

    ```php
    <?php
    $usuarios = [
        ['nombre' => 'Ana', 'rol' => 'Admin'],
        ['nombre' => 'Luis', 'rol' => 'Editor'],
    ];
    echo '<html><body><h1>Usuarios</h1>';
    foreach ($usuarios as $u) {
        echo '<p>' . $u['nombre'] . ' - ' . $u['rol'] . '</p>';
    }
    echo '</body></html>';
    ```

    ??? success "Solución"
        ```php title="index.php"
        <?php
        $titulo   = 'Lista de Usuarios';
        $usuarios = [
            ['nombre' => 'Ana',  'rol' => 'Admin'],
            ['nombre' => 'Luis', 'rol' => 'Editor'],
        ];
        require 'views/layout/header.php';
        require 'views/usuarios/lista.php';
        require 'views/layout/footer.php';
        ```

        ```php title="views/usuarios/lista.php"
        <h1><?= htmlspecialchars($titulo) ?></h1>
        <ul>
        <?php foreach ($usuarios as $usuario): ?>
            <li>
                <?= htmlspecialchars($usuario['nombre']) ?> —
                <em><?= htmlspecialchars($usuario['rol']) ?></em>
            </li>
        <?php endforeach; ?>
        </ul>
        ```
