# Recursos Back-End

Centralización de documentación, guías y código de referencia para el desarrollo Back-End con PHP.

---

## Guías de referencia

### Configuración PDO recomendada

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
        PDO::MYSQL_ATTR_FOUND_ROWS   => true,
    ]);

    return $pdo;
}
```

### Checklist de seguridad Back-End

!!! danger "Antes de poner en producción"
    - [ ] Credenciales en variables de entorno (`.env`) — nunca en el código
    - [ ] Todos los accesos a BD usan **prepared statements**
    - [ ] Toda salida HTML usa `htmlspecialchars()`
    - [ ] Formularios POST protegidos con **token CSRF**
    - [ ] Sesiones con `httponly`, `secure`, `samesite`
    - [ ] `session_regenerate_id(true)` tras el login
    - [ ] Contraseñas con `password_hash()` / `password_verify()`
    - [ ] Errores de BD logueados, **no mostrados** al usuario
    - [ ] Acceso a archivos PHP limitado (solo `public/` expuesto al servidor)

---

## Snippets útiles

### Paginación con PDO

```php
<?php
function obtenerProductosPaginados(PDO $pdo, int $pagina = 1, int $porPagina = 10): array
{
    $offset = ($pagina - 1) * $porPagina;

    $stmt = $pdo->prepare(
        'SELECT * FROM productos WHERE activo = 1
         ORDER BY nombre LIMIT :limit OFFSET :offset'
    );
    // bindValue necesario para LIMIT/OFFSET (enteros)
    $stmt->bindValue(':limit',  $porPagina, PDO::PARAM_INT);
    $stmt->bindValue(':offset', $offset,    PDO::PARAM_INT);
    $stmt->execute();

    $total = (int)$pdo->query('SELECT COUNT(*) FROM productos WHERE activo = 1')->fetchColumn();

    return [
        'items'       => $stmt->fetchAll(),
        'total'       => $total,
        'pagina'      => $pagina,
        'por_pagina'  => $porPagina,
        'total_paginas' => (int)ceil($total / $porPagina),
    ];
}
```

### Búsqueda con LIKE

```php
<?php
function buscarProductos(PDO $pdo, string $termino): array
{
    $stmt = $pdo->prepare(
        'SELECT * FROM productos
         WHERE activo = 1 AND (nombre LIKE :t OR descripcion LIKE :t)
         ORDER BY nombre'
    );
    // Escapar los caracteres especiales de LIKE
    $terminoEscapado = '%' . str_replace(['%', '_'], ['\\%', '\\_'], $termino) . '%';
    $stmt->execute([':t' => $terminoEscapado]);
    return $stmt->fetchAll();
}
```

---

## Documentación externa

| Recurso | Descripción |
|---------|-------------|
| [PDO — PHP Manual](https://www.php.net/manual/es/book.pdo.php) | Documentación oficial completa |
| [MySQL 8.0 Reference](https://dev.mysql.com/doc/refman/8.0/en/) | Manual de referencia MySQL |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Las 10 vulnerabilidades web más críticas |
| [PHP The Right Way](https://phptherightway.com/) | Guía de mejores prácticas PHP |
| [Packagist](https://packagist.org/) | Repositorio de paquetes PHP |
