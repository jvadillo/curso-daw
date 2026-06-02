# MVC en PHP

El patrón **Modelo-Vista-Controlador** (MVC) es la arquitectura de organización de código más utilizada en el desarrollo web. Separa la aplicación en tres componentes con responsabilidades bien definidas, haciendo el código más mantenible, testeable y escalable.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Explicar el rol de cada componente del patrón MVC.
    - Implementar un router básico en PHP puro.
    - Crear controladores, modelos y vistas correctamente separados.
    - Entender el flujo de una petición HTTP a través de MVC.
    - Identificar ventajas e inconvenientes del patrón.

---

## ¿Qué es MVC?

```mermaid
flowchart LR
    User["👤 Usuario"] -- "1. Request" --> Router["🔀 Router\n/productos"]
    Router -- "2. Dispatch" --> Controller["⚙️ Controlador\nProductosController"]
    Controller -- "3. getData()" --> Model["📦 Modelo\nProducto"]
    Model -- "4. Datos" --> Controller
    Controller -- "5. render(datos)" --> View["🎨 Vista\nproductos/lista.php"]
    View -- "6. HTML" --> User
```

| Componente | Responsabilidad | Ejemplo |
|-----------|-----------------|---------|
| **Modelo** | Datos y lógica de negocio | `Producto`, `Usuario`, `PedidoRepository` |
| **Vista** | Presentación (HTML) | `views/productos/lista.php` |
| **Controlador** | Orquesta la petición; usa modelos y vistas | `ProductosController` |

---

## Estructura de carpetas

```
mi-app/
├── public/
│   └── index.php          ← Punto de entrada único (front controller)
├── src/
│   ├── Controllers/
│   │   ├── HomeController.php
│   │   └── ProductosController.php
│   ├── Models/
│   │   ├── Producto.php
│   │   └── ProductoRepository.php
│   └── Core/
│       ├── Router.php
│       └── Controller.php
├── views/
│   ├── layout/
│   │   ├── header.php
│   │   └── footer.php
│   ├── home/
│   │   └── index.php
│   └── productos/
│       ├── lista.php
│       └── detalle.php
└── composer.json
```

---

## Front Controller y Router

```php title="public/index.php — Punto de entrada único"
<?php
require_once __DIR__ . '/../vendor/autoload.php';

use App\Core\Router;

// Leer la URL limpiando la query string
$uri    = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$method = $_SERVER['REQUEST_METHOD'];

$router = new Router();

// Definir rutas
$router->get('/',               'HomeController@index');
$router->get('/productos',      'ProductosController@index');
$router->get('/productos/{id}', 'ProductosController@show');
$router->post('/productos',     'ProductosController@store');

$router->dispatch($method, $uri);
```

```php title="src/Core/Router.php"
<?php
namespace App\Core;

class Router
{
    private array $routes = [];

    public function get(string $path, string $handler): void
    {
        $this->routes[] = ['GET', $path, $handler];
    }

    public function post(string $path, string $handler): void
    {
        $this->routes[] = ['POST', $path, $handler];
    }

    public function dispatch(string $method, string $uri): void
    {
        foreach ($this->routes as [$routeMethod, $routePath, $handler]) {
            $pattern = preg_replace('/\{[^}]+\}/', '([^/]+)', $routePath);
            $pattern = '#^' . $pattern . '$#';

            if ($routeMethod === $method && preg_match($pattern, $uri, $matches)) {
                array_shift($matches);
                [$controllerName, $action] = explode('@', $handler);
                $class = "App\\Controllers\\{$controllerName}";
                $ctrl  = new $class();
                $ctrl->$action(...$matches);
                return;
            }
        }

        http_response_code(404);
        echo '<h1>404 — Página no encontrada</h1>';
    }
}
```

---

## Controlador

```php title="src/Controllers/ProductosController.php"
<?php
namespace App\Controllers;

use App\Core\Controller;
use App\Models\ProductoRepository;

class ProductosController extends Controller
{
    private ProductoRepository $repo;

    public function __construct()
    {
        $pdo = getDbConnection();
        $this->repo = new ProductoRepository($pdo);
    }

    // GET /productos
    public function index(): void
    {
        $productos = $this->repo->findAll();
        $this->render('productos/lista', ['productos' => $productos, 'titulo' => 'Productos']);
    }

    // GET /productos/{id}
    public function show(string $id): void
    {
        $producto = $this->repo->findById((int)$id);
        if ($producto === null) {
            http_response_code(404);
            $this->render('errors/404', []);
            return;
        }
        $this->render('productos/detalle', ['producto' => $producto, 'titulo' => $producto['nombre']]);
    }
}
```

```php title="src/Core/Controller.php"
<?php
namespace App\Core;

abstract class Controller
{
    protected function render(string $view, array $data = []): void
    {
        // Extraer variables para la vista
        extract($data);

        require __DIR__ . '/../../views/layout/header.php';
        require __DIR__ . "/../../views/{$view}.php";
        require __DIR__ . '/../../views/layout/footer.php';
    }
}
```

---

## Modelo

```php title="src/Models/ProductoRepository.php"
<?php
namespace App\Models;

use PDO;

class ProductoRepository
{
    public function __construct(private PDO $pdo) {}

    public function findAll(): array
    {
        return $this->pdo
            ->query('SELECT * FROM productos WHERE activo = 1 ORDER BY nombre')
            ->fetchAll();
    }

    public function findById(int $id): ?array
    {
        $stmt = $this->pdo->prepare(
            'SELECT * FROM productos WHERE id = :id AND activo = 1'
        );
        $stmt->execute([':id' => $id]);
        return $stmt->fetch() ?: null;
    }
}
```

---

## Vista

```php title="views/productos/lista.php"
<h1><?= htmlspecialchars($titulo) ?></h1>

<?php if (empty($productos)): ?>
    <p>No hay productos disponibles.</p>
<?php else: ?>
<div class="grid">
    <?php foreach ($productos as $producto): ?>
    <article>
        <h2>
            <a href="/productos/<?= $producto['id'] ?>">
                <?= htmlspecialchars($producto['nombre']) ?>
            </a>
        </h2>
        <p><?= number_format($producto['precio'], 2, ',', '.') ?> €</p>
    </article>
    <?php endforeach; ?>
</div>
<?php endif; ?>
```

---

## Flujo MVC completo

```mermaid
sequenceDiagram
    participant U as 👤 Usuario
    participant FE as index.php
    participant R as Router
    participant C as ProductosController
    participant M as ProductoRepository
    participant V as productos/lista.php

    U->>FE: GET /productos
    FE->>R: dispatch('GET', '/productos')
    R->>C: index()
    C->>M: findAll()
    M-->>C: array de productos
    C->>V: render('productos/lista', datos)
    V-->>U: HTML renderizado
```

---

## Ventajas e inconvenientes

| | Ventajas | Inconvenientes |
|--|----------|----------------|
| **Mantenimiento** | Cada capa tiene responsabilidad única | Más archivos y estructura inicial |
| **Testing** | Modelos y controladores testeables de forma aislada | Requiere conocer el patrón |
| **Equipo** | Frontend y backend pueden trabajar en paralelo | Coordinación en las interfaces |
| **Reutilización** | Modelos reutilizables desde distintos controladores | Over-engineering en proyectos muy pequeños |

---

## Recursos complementarios

- [MVC en PHP — PHP The Right Way](https://phptherightway.com/#mvc)
- [Código de plantilla base MVC](../recursos/codigo-ejemplo.md)
- [Laravel — Framework PHP MVC](https://laravel.com/docs)
- [Symfony — Framework PHP empresarial](https://symfony.com/doc/current/index.html)

---

## Ejercicios

??? example "Ejercicio 1 — Implementar CRUD completo con MVC"
    Añade al proyecto MVC base las rutas y controlador para gestionar usuarios:
    - `GET /usuarios` → listar todos
    - `GET /usuarios/{id}` → mostrar detalle
    - `POST /usuarios` → crear nuevo
    - `POST /usuarios/{id}/eliminar` → eliminar (formulario POST, no DELETE)

    Crea el `UsuarioRepository` con los métodos necesarios.

    ??? success "Pistas"
        1. Añade las rutas en `index.php`.
        2. Crea `src/Controllers/UsuariosController.php` que extienda `Controller`.
        3. Crea `src/Models/UsuarioRepository.php` con métodos `findAll()`, `findById()`, `create()`, `delete()`.
        4. Crea las vistas en `views/usuarios/`.
