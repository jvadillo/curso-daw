# Acceso a Datos

Las aplicaciones web necesitan persistir información. Las bases de datos relacionales son la solución más común para almacenar, consultar y modificar datos de forma estructurada. En este tema aprendemos a conectar PHP con MySQL y a ejecutar consultas de forma segura.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Conectar PHP a una base de datos MySQL.
    - Ejecutar las operaciones CRUD (Create, Read, Update, Delete).
    - Entender los riesgos de la inyección SQL y cómo prevenirla.
    - Gestionar errores de conexión y consulta de forma adecuada.
    - Estructurar el código de acceso a datos en funciones o clases.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/11p43FD_jEaS3rxkLB9VlUM7EdcLHWpD0M4VR8tucl_E/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## Introducción: Bases de datos en la web

```mermaid
flowchart LR
    U["👤 Usuario"] -- "Petición HTTP" --> PHP["🐘 PHP\n(Servidor)"]
    PHP -- "SQL Query" --> DB[("🗃️ MySQL")]
    DB -- "Resultado" --> PHP
    PHP -- "HTML dinámico" --> U
```

PHP se comunica con MySQL mediante una extensión. La extensión recomendada actualmente es **PDO** (PHP Data Objects), que veremos en detalle en el siguiente tema. En este tema usamos ejemplos con `mysqli` para entender los conceptos base.

---

## Bases de datos relacionales

Una base de datos relacional organiza los datos en **tablas** (filas y columnas). Las tablas se relacionan entre sí mediante **claves foráneas**.

```sql
-- Crear base de datos y tablas de ejemplo
CREATE DATABASE IF NOT EXISTS tienda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE tienda;

CREATE TABLE categorias (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    nombre      VARCHAR(100) NOT NULL,
    creado_en   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE productos (
    id           INT AUTO_INCREMENT PRIMARY KEY,
    categoria_id INT,
    nombre       VARCHAR(200) NOT NULL,
    precio       DECIMAL(10, 2) NOT NULL,
    stock        INT DEFAULT 0,
    activo       TINYINT(1) DEFAULT 1,
    creado_en    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (categoria_id) REFERENCES categorias(id)
);

-- Datos de ejemplo
INSERT INTO categorias (nombre) VALUES ('Electrónica'), ('Ropa'), ('Libros');
INSERT INTO productos (categoria_id, nombre, precio, stock)
VALUES (1, 'Teclado mecánico', 89.99, 50),
       (1, 'Monitor 24"', 299.00, 10),
       (3, 'PHP 8 en Profundidad', 35.50, 100);
```

---

## Conexión a MySQL

### Con PDO (recomendado)

```php title="config/database.php"
<?php
function getDbConnection(): PDO
{
    $host   = $_ENV['DB_HOST'] ?? 'localhost';
    $dbname = $_ENV['DB_NAME'] ?? 'tienda';
    $user   = $_ENV['DB_USER'] ?? 'root';
    $pass   = $_ENV['DB_PASS'] ?? '';
    $dsn    = "mysql:host={$host};dbname={$dbname};charset=utf8mb4";

    try {
        $pdo = new PDO($dsn, $user, $pass, [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ]);
        return $pdo;
    } catch (PDOException $e) {
        // En producción: loguear el error, no mostrarlo
        error_log($e->getMessage());
        throw new RuntimeException('No se pudo conectar a la base de datos.');
    }
}
```

!!! danger "Credenciales en variables de entorno"
    **Nunca** pongas contraseñas directamente en el código. Usa variables de entorno (`.env` con `vlucas/phpdotenv`) o un archivo de configuración fuera del repositorio.

---

## Consultas: SELECT

```php
<?php
$pdo = getDbConnection();

// Todos los productos activos
$stmt = $pdo->query('SELECT id, nombre, precio FROM productos WHERE activo = 1 ORDER BY nombre');
$productos = $stmt->fetchAll(); // PDO::FETCH_ASSOC por defecto

foreach ($productos as $producto) {
    echo "{$producto['nombre']}: {$producto['precio']} €\n";
}

// Un solo registro por ID
function getProductoPorId(PDO $pdo, int $id): ?array
{
    $stmt = $pdo->prepare('SELECT * FROM productos WHERE id = :id AND activo = 1');
    $stmt->execute([':id' => $id]);
    $producto = $stmt->fetch();
    return $producto ?: null;  // false → null
}

$producto = getProductoPorId($pdo, 1);
if ($producto !== null) {
    echo $producto['nombre'];
}
```

---

## Operaciones CRUD

```php
<?php
// CREATE — Insertar
function crearProducto(PDO $pdo, array $datos): int
{
    $stmt = $pdo->prepare(
        'INSERT INTO productos (categoria_id, nombre, precio, stock)
         VALUES (:categoria_id, :nombre, :precio, :stock)'
    );
    $stmt->execute([
        ':categoria_id' => $datos['categoria_id'],
        ':nombre'       => $datos['nombre'],
        ':precio'       => $datos['precio'],
        ':stock'        => $datos['stock'] ?? 0,
    ]);
    return (int)$pdo->lastInsertId();
}

// UPDATE — Actualizar
function actualizarPrecio(PDO $pdo, int $id, float $nuevoPrecio): bool
{
    $stmt = $pdo->prepare('UPDATE productos SET precio = :precio WHERE id = :id');
    $stmt->execute([':precio' => $nuevoPrecio, ':id' => $id]);
    return $stmt->rowCount() > 0;
}

// DELETE — Borrado lógico (recomendado)
function desactivarProducto(PDO $pdo, int $id): bool
{
    $stmt = $pdo->prepare('UPDATE productos SET activo = 0 WHERE id = :id');
    $stmt->execute([':id' => $id]);
    return $stmt->rowCount() > 0;
}
```

---

## Seguridad: Inyección SQL

La inyección SQL es uno de los ataques más peligrosos. Ocurre cuando se concatenan datos del usuario directamente en una consulta SQL.

```php
<?php
// ❌ VULNERABLE — NUNCA hagas esto
$nombre = $_GET['nombre'];
$sql = "SELECT * FROM usuarios WHERE nombre = '$nombre'";
// Si $nombre = "' OR '1'='1", devuelve TODOS los usuarios

// ✅ SEGURO — Usa always prepared statements
$stmt = $pdo->prepare('SELECT * FROM usuarios WHERE nombre = :nombre');
$stmt->execute([':nombre' => $_GET['nombre']]);
```

!!! danger "Regla absoluta"
    **Nunca** concatenes datos externos en una consulta SQL. Usa siempre **prepared statements** con parámetros enlazados (`?` o `:nombre`).

---

## Resumen

!!! success "Puntos clave"
    - Usa **PDO** con `ERRMODE_EXCEPTION` para gestión de errores.
    - **Siempre** usa prepared statements para prevenir inyección SQL.
    - Las credenciales de la base de datos van en **variables de entorno**, nunca en el código.
    - Implementa **borrado lógico** (`activo = 0`) en lugar de borrado físico cuando los datos son valiosos.
    - En producción, loguea los errores pero **no los muestres** al usuario.

---

## Recursos complementarios

- [PDO — PHP Manual](https://www.php.net/manual/es/book.pdo.php)
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [MySQL Documentation](https://dev.mysql.com/doc/)

---

## Ejercicios

??? example "Ejercicio 1 — CRUD de categorías"
    Crea una aplicación PHP que permita listar, crear, editar y eliminar categorías en la base de datos `tienda`. Usa PDO con prepared statements para todas las operaciones.

    ??? success "Estructura de la solución"
        ```php title="categorias.php"
        <?php
        require_once 'config/database.php';

        $pdo = getDbConnection();
        $accion = $_GET['accion'] ?? 'listar';

        switch ($accion) {
            case 'crear':
                if ($_SERVER['REQUEST_METHOD'] === 'POST') {
                    $nombre = trim($_POST['nombre'] ?? '');
                    if ($nombre !== '') {
                        $stmt = $pdo->prepare('INSERT INTO categorias (nombre) VALUES (:nombre)');
                        $stmt->execute([':nombre' => $nombre]);
                        header('Location: categorias.php');
                        exit;
                    }
                }
                // Mostrar formulario...
                break;
            case 'listar':
            default:
                $categorias = $pdo->query('SELECT * FROM categorias ORDER BY nombre')->fetchAll();
                // Mostrar lista...
        }
        ```
