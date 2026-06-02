# PDO — PHP Data Objects

PDO (PHP Data Objects) es la extensión de PHP para el acceso a bases de datos. Proporciona una interfaz **agnóstica del motor** (MySQL, PostgreSQL, SQLite...) y es la forma recomendada de trabajar con bases de datos en PHP moderno.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Crear una conexión PDO correctamente configurada.
    - Usar prepared statements con parámetros posicionales y nombrados.
    - Obtener resultados con `fetch()`, `fetchAll()` y los modos de fetch.
    - Implementar una función `getDbConnection()` reutilizable.
    - Gestionar transacciones con PDO.

---

## ¿Qué es PDO?

PDO es una capa de abstracción que separa tu código del motor de base de datos concreto. Cambiar de MySQL a PostgreSQL, por ejemplo, solo requeriría modificar la cadena de conexión (DSN).

| Característica | `mysql_*` (obsoleto) | `mysqli` | **PDO** |
|----------------|---------------------|----------|---------|
| Soporte multi-BD | ❌ Solo MySQL | ❌ Solo MySQL | ✅ 12+ motores |
| Prepared statements | ❌ | ✅ | ✅ |
| API orientada a objetos | ❌ | ✅ | ✅ |
| Parámetros nombrados | ❌ | ❌ | ✅ |

---

## Conexión y configuración

```php title="src/Database/Connection.php"
<?php
namespace App\Database;

use PDO;
use PDOException;
use RuntimeException;

class Connection
{
    private static ?PDO $instance = null;

    public static function getInstance(): PDO
    {
        if (self::$instance === null) {
            self::$instance = self::createConnection();
        }
        return self::$instance;
    }

    private static function createConnection(): PDO
    {
        $dsn = sprintf(
            'mysql:host=%s;dbname=%s;charset=utf8mb4',
            $_ENV['DB_HOST'] ?? 'localhost',
            $_ENV['DB_NAME'] ?? 'tienda'
        );

        try {
            return new PDO($dsn, $_ENV['DB_USER'] ?? 'root', $_ENV['DB_PASS'] ?? '', [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION, // Lanza excepciones
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,       // Arrays asociativos
                PDO::ATTR_EMULATE_PREPARES   => false,                  // Prepared statements reales
                PDO::MYSQL_ATTR_FOUND_ROWS   => true,                   // rowCount() correcto en UPDATE
            ]);
        } catch (PDOException $e) {
            error_log('DB connection error: ' . $e->getMessage());
            throw new RuntimeException('Error de conexión a la base de datos.');
        }
    }
}
```

```php title="Función helper (alternativa simple)"
<?php
function getDbConnection(): PDO
{
    static $pdo = null;
    if ($pdo === null) {
        $pdo = new PDO(
            'mysql:host=localhost;dbname=tienda;charset=utf8mb4',
            'root', '',
            [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
            ]
        );
    }
    return $pdo;
}
```

---

## Prepared Statements

Los prepared statements son la protección fundamental contra inyección SQL. El motor de base de datos distingue entre el código SQL y los datos.

### Parámetros posicionales (`?`)

```php
<?php
$pdo = getDbConnection();

$stmt = $pdo->prepare(
    'SELECT * FROM productos WHERE categoria_id = ? AND precio < ? AND activo = 1'
);
$stmt->execute([1, 100.00]);
$productos = $stmt->fetchAll();
```

### Parámetros nombrados (`:nombre`)

```php
<?php
$stmt = $pdo->prepare(
    'SELECT * FROM productos
     WHERE categoria_id = :cat AND precio BETWEEN :min AND :max'
);
$stmt->execute([
    ':cat' => 1,
    ':min' => 10.00,
    ':max' => 200.00,
]);
$productos = $stmt->fetchAll();
```

!!! tip "Parámetros nombrados vs posicionales"
    Los **parámetros nombrados** (`:nombre`) son más legibles cuando hay varios parámetros. Los **posicionales** (`?`) son ligeramente más rápidos. Usa la que mejore la legibilidad de tu código.

---

## `fetch()` — Obtener una fila

```php
<?php
$pdo = getDbConnection();

// fetch() — una fila; devuelve false si no hay resultados
$stmt = $pdo->prepare('SELECT * FROM productos WHERE id = :id');
$stmt->execute([':id' => 5]);
$producto = $stmt->fetch();

if ($producto === false) {
    echo 'Producto no encontrado';
} else {
    echo $producto['nombre'];
}

// Con PDO::FETCH_OBJ — devuelve un objeto stdClass
$stmt->execute([':id' => 5]);
$producto = $stmt->fetch(PDO::FETCH_OBJ);
echo $producto->nombre;

// Con PDO::FETCH_CLASS — mapeado directo a una clase
class Producto {
    public int $id;
    public string $nombre;
    public float $precio;
}

$stmt->setFetchMode(PDO::FETCH_CLASS, Producto::class);
$stmt->execute([':id' => 5]);
$producto = $stmt->fetch(); // Instancia de Producto
echo $producto->nombre;
```

---

## `fetchAll()` — Obtener todas las filas

```php
<?php
$pdo = getDbConnection();

// FETCH_ASSOC (por defecto con nuestra config)
$productos = $pdo->query('SELECT id, nombre, precio FROM productos WHERE activo = 1')
                 ->fetchAll();

// FETCH_COLUMN — solo la primera columna
$nombres = $pdo->query('SELECT nombre FROM productos WHERE activo = 1')
               ->fetchAll(PDO::FETCH_COLUMN);
// → ['Teclado mecánico', 'Monitor 24"', ...]

// FETCH_KEY_PAIR — array [clave => valor]
$preciosPorId = $pdo->query('SELECT id, precio FROM productos')
                    ->fetchAll(PDO::FETCH_KEY_PAIR);
// → [1 => 89.99, 2 => 299.00, ...]

// FETCH_UNIQUE — array indexado por la primera columna
$productosPorId = $pdo->query('SELECT id, nombre, precio FROM productos')
                      ->fetchAll(PDO::FETCH_UNIQUE);
// → [1 => ['nombre' => 'Teclado', 'precio' => 89.99], ...]
```

---

## Transacciones

Las transacciones garantizan que un conjunto de operaciones se ejecuta completamente o no se ejecuta ninguna.

```php
<?php
$pdo = getDbConnection();

try {
    $pdo->beginTransaction();

    // Operación 1: crear pedido
    $stmt = $pdo->prepare(
        'INSERT INTO pedidos (usuario_id, total) VALUES (:uid, :total)'
    );
    $stmt->execute([':uid' => 42, ':total' => 129.98]);
    $pedidoId = (int)$pdo->lastInsertId();

    // Operación 2: reducir stock
    $stmt = $pdo->prepare(
        'UPDATE productos SET stock = stock - :cantidad WHERE id = :id AND stock >= :cantidad'
    );
    $stmt->execute([':cantidad' => 1, ':id' => 1]);

    if ($stmt->rowCount() === 0) {
        throw new RuntimeException('Stock insuficiente.');
    }

    $pdo->commit();
    echo "Pedido {$pedidoId} creado correctamente.";

} catch (Exception $e) {
    $pdo->rollBack();
    error_log($e->getMessage());
    echo 'Error al procesar el pedido.';
}
```

---

## Configuración `config.php`

```php title="config/config.php"
<?php
return [
    'db' => [
        'dsn'     => 'mysql:host=' . ($_ENV['DB_HOST'] ?? 'localhost')
                   . ';dbname=' . ($_ENV['DB_NAME'] ?? 'tienda')
                   . ';charset=utf8mb4',
        'user'    => $_ENV['DB_USER'] ?? 'root',
        'pass'    => $_ENV['DB_PASS'] ?? '',
        'options' => [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ],
    ],
];
```

---

## Resumen

!!! success "Puntos clave"
    - PDO soporta múltiples motores de base de datos con la misma API.
    - Configura siempre `ERRMODE_EXCEPTION` para gestionar errores con excepciones.
    - Usa siempre **prepared statements**; nunca concatenes valores en SQL.
    - `fetch()` devuelve una fila; `fetchAll()` devuelve todas. Devuelven `false` si no hay resultados.
    - Las **transacciones** (`beginTransaction` / `commit` / `rollBack`) garantizan atomicidad.

---

## Recursos complementarios

- [PDO — PHP Manual](https://www.php.net/manual/es/book.pdo.php)
- [PDO::prepare() — PHP Manual](https://www.php.net/manual/es/pdo.prepare.php)
- [PDO::fetch() — PHP Manual](https://www.php.net/manual/es/pdostatement.fetch.php)
- [PDO Fetch Modes — PHP Manual](https://www.php.net/manual/es/pdostatement.fetchall.php)

---

## Ejercicios

??? example "Ejercicio 1 — Repositorio de productos"
    Crea una clase `ProductoRepository` con los métodos:
    - `findAll(): array`
    - `findById(int $id): ?array`
    - `findByCategoria(int $categoriaId): array`
    - `create(array $datos): int`
    - `update(int $id, array $datos): bool`
    - `delete(int $id): bool` (borrado lógico)

    ??? success "Solución"
        ```php
        <?php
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

            public function findByCategoria(int $categoriaId): array
            {
                $stmt = $this->pdo->prepare(
                    'SELECT * FROM productos WHERE categoria_id = :cid AND activo = 1'
                );
                $stmt->execute([':cid' => $categoriaId]);
                return $stmt->fetchAll();
            }

            public function create(array $datos): int
            {
                $stmt = $this->pdo->prepare(
                    'INSERT INTO productos (categoria_id, nombre, precio, stock)
                     VALUES (:cid, :nombre, :precio, :stock)'
                );
                $stmt->execute([
                    ':cid'    => $datos['categoria_id'],
                    ':nombre' => $datos['nombre'],
                    ':precio' => $datos['precio'],
                    ':stock'  => $datos['stock'] ?? 0,
                ]);
                return (int)$this->pdo->lastInsertId();
            }

            public function update(int $id, array $datos): bool
            {
                $stmt = $this->pdo->prepare(
                    'UPDATE productos SET nombre = :nombre, precio = :precio, stock = :stock
                     WHERE id = :id'
                );
                $stmt->execute([
                    ':nombre' => $datos['nombre'],
                    ':precio' => $datos['precio'],
                    ':stock'  => $datos['stock'],
                    ':id'     => $id,
                ]);
                return $stmt->rowCount() > 0;
            }

            public function delete(int $id): bool
            {
                $stmt = $this->pdo->prepare(
                    'UPDATE productos SET activo = 0 WHERE id = :id'
                );
                $stmt->execute([':id' => $id]);
                return $stmt->rowCount() > 0;
            }
        }
        ```
