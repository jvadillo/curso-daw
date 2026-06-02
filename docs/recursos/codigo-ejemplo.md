# Código de Ejemplo

Snippets reutilizables y listos para copiar organizados por categoría.

---

## PDO

### Conexión segura

```php title="config/database.php"
<?php
function getDbConnection(): PDO
{
    static $pdo = null;
    if ($pdo !== null) return $pdo;

    $dsn = sprintf(
        'mysql:host=%s;dbname=%s;charset=utf8mb4;port=%s',
        $_ENV['DB_HOST'] ?? 'localhost',
        $_ENV['DB_NAME'] ?? 'app',
        $_ENV['DB_PORT'] ?? '3306'
    );

    $pdo = new PDO($dsn, $_ENV['DB_USER'] ?? 'root', $_ENV['DB_PASS'] ?? '', [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES   => false,
    ]);

    return $pdo;
}
```

### Operaciones CRUD básicas

```php title="CRUD con PDO"
<?php
$pdo = getDbConnection();

// CREATE
$stmt = $pdo->prepare('INSERT INTO usuarios (nombre, email) VALUES (:nombre, :email)');
$stmt->execute([':nombre' => 'María', ':email' => 'maria@ejemplo.com']);
$nuevoId = (int)$pdo->lastInsertId();

// READ
$stmt = $pdo->prepare('SELECT * FROM usuarios WHERE id = :id');
$stmt->execute([':id' => $nuevoId]);
$usuario = $stmt->fetch();

// UPDATE
$stmt = $pdo->prepare('UPDATE usuarios SET nombre = :nombre WHERE id = :id');
$stmt->execute([':nombre' => 'María López', ':id' => $nuevoId]);

// DELETE
$stmt = $pdo->prepare('DELETE FROM usuarios WHERE id = :id');
$stmt->execute([':id' => $nuevoId]);
```

### Transacciones

```php title="Transacción PDO"
<?php
$pdo = getDbConnection();

try {
    $pdo->beginTransaction();

    $stmt = $pdo->prepare('UPDATE cuentas SET saldo = saldo - :cantidad WHERE id = :origen');
    $stmt->execute([':cantidad' => 100, ':origen' => 1]);

    $stmt = $pdo->prepare('UPDATE cuentas SET saldo = saldo + :cantidad WHERE id = :destino');
    $stmt->execute([':cantidad' => 100, ':destino' => 2]);

    $pdo->commit();
} catch (Exception $e) {
    $pdo->rollBack();
    throw $e;
}
```

---

## MVC Base

### Front Controller

```php title="public/index.php"
<?php
require_once __DIR__ . '/../vendor/autoload.php';

$uri    = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$method = $_SERVER['REQUEST_METHOD'];

// Incluye tu router aquí
$router = new App\Core\Router();
$router->get('/', 'HomeController@index');
$router->dispatch($method, $uri);
```

### Controlador base

```php title="src/Core/Controller.php"
<?php
namespace App\Core;

abstract class Controller
{
    protected function render(string $view, array $data = []): void
    {
        extract($data);
        require __DIR__ . '/../../views/layout/header.php';
        require __DIR__ . "/../../views/{$view}.php";
        require __DIR__ . '/../../views/layout/footer.php';
    }

    protected function redirect(string $url): never
    {
        header("Location: {$url}");
        exit;
    }
}
```

### Repositorio base

```php title="src/Models/Repository.php"
<?php
namespace App\Models;

use PDO;

abstract class Repository
{
    public function __construct(protected PDO $pdo) {}

    abstract protected function table(): string;

    public function findAll(): array
    {
        return $this->pdo
            ->query("SELECT * FROM {$this->table()} ORDER BY id DESC")
            ->fetchAll();
    }

    public function findById(int $id): ?array
    {
        $stmt = $this->pdo->prepare("SELECT * FROM {$this->table()} WHERE id = :id");
        $stmt->execute([':id' => $id]);
        return $stmt->fetch() ?: null;
    }

    public function delete(int $id): bool
    {
        $stmt = $this->pdo->prepare("DELETE FROM {$this->table()} WHERE id = :id");
        $stmt->execute([':id' => $id]);
        return $stmt->rowCount() > 0;
    }
}
```

---

## API REST en PHP

### Endpoint JSON genérico

```php title="api/index.php"
<?php
header('Content-Type: application/json; charset=utf-8');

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
```

### CORS para desarrollo

```php title="Cabeceras CORS (solo en desarrollo)"
<?php
// ⚠️ Solo usar en desarrollo local
header('Access-Control-Allow-Origin: *');
header('Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS');
header('Access-Control-Allow-Headers: Content-Type, Authorization');

if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    http_response_code(204);
    exit;
}
```

---

## Fetch API (JavaScript)

### GET con manejo de errores

```javascript title="api-client.js"
async function apiFetch(url, options = {}) {
    const defaults = {
        headers: { 'Content-Type': 'application/json' },
    };
    const response = await fetch(url, { ...defaults, ...options });

    if (!response.ok) {
        const errorData = await response.json().catch(() => ({}));
        throw new Error(errorData.error ?? `HTTP ${response.status}`);
    }

    if (response.status === 204) return null;
    return response.json();
}

// Uso
const productos = await apiFetch('/api/productos');
const nuevo = await apiFetch('/api/productos', {
    method: 'POST',
    body: JSON.stringify({ nombre: 'Monitor', precio: 299 }),
});
await apiFetch('/api/productos/1', { method: 'DELETE' });
```

---

## Seguridad

### Protección CSRF

```php title="csrf.php — Token CSRF"
<?php
session_start();

function generarTokenCsrf(): string
{
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function validarTokenCsrf(string $token): bool
{
    return isset($_SESSION['csrf_token']) &&
           hash_equals($_SESSION['csrf_token'], $token);
}

// En el formulario
echo '<input type="hidden" name="csrf_token" value="' . generarTokenCsrf() . '">';

// Al procesar el formulario
if (!validarTokenCsrf($_POST['csrf_token'] ?? '')) {
    http_response_code(403);
    die('CSRF token inválido');
}
```

### Salida segura HTML

```php title="Escape de salida"
<?php
// Siempre usa esto antes de mostrar datos de usuario en HTML
function esc(string $valor): string
{
    return htmlspecialchars($valor, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

echo '<p>' . esc($usuario['nombre']) . '</p>';
```
