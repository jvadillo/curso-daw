# Cookies y Sesiones

HTTP es un protocolo **sin estado**: cada petición es independiente y el servidor no recuerda nada de peticiones anteriores. Las cookies y las sesiones son los mecanismos que usamos para añadir estado a las aplicaciones web.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Explicar el problema del estado en HTTP y las soluciones disponibles.
    - Crear, leer y eliminar cookies en PHP.
    - Iniciar y gestionar sesiones de usuario con `$_SESSION`.
    - Implementar un sistema básico de autenticación con sesiones.
    - Aplicar buenas prácticas de seguridad en cookies y sesiones.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1AbkiBXvcPBx1r9Rbz3Unrn7epiggXjQMFlVpiYxS5jM/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## Introducción: HTTP y el estado

Cada petición HTTP es completamente independiente. Sin mecanismos adicionales, el servidor no sabe si la petición actual viene del mismo usuario que la anterior.

```mermaid
sequenceDiagram
    participant C as 🌐 Navegador
    participant S as 🖥️ Servidor

    C->>S: GET /productos (sin cookie)
    S-->>C: 200 OK (sin memoria del usuario)
    C->>S: GET /carrito (sin cookie)
    S-->>C: 200 OK (¿quién eres?)
    Note over S: El servidor no sabe que es el mismo usuario
```

**Soluciones:**

- **Cookies**: datos almacenados en el **navegador**, enviados automáticamente en cada petición.
- **Sesiones**: datos almacenados en el **servidor**; el navegador solo guarda un ID de sesión.

---

## Cookies

### Crear una cookie

```php
<?php
// setcookie(nombre, valor, opciones)
setcookie(
    'preferencia_idioma',
    'es',
    [
        'expires'  => time() + (86400 * 30),  // 30 días
        'path'     => '/',
        'domain'   => '',
        'secure'   => true,   // Solo HTTPS
        'httponly' => true,   // No accesible desde JavaScript
        'samesite' => 'Lax',  // Protección CSRF
    ]
);
```

!!! warning "`setcookie()` antes de cualquier salida HTML"
    Las cookies se envían como cabeceras HTTP. `setcookie()` debe llamarse **antes** de cualquier `echo`, `print` o HTML.

### Leer y eliminar cookies

```php
<?php
// Leer
$idioma = $_COOKIE['preferencia_idioma'] ?? 'es';  // Valor por defecto si no existe

// Verificar existencia
if (isset($_COOKIE['usuario_id'])) {
    $userId = (int)$_COOKIE['usuario_id'];
}

// Eliminar cookie (expirar en el pasado)
setcookie('preferencia_idioma', '', [
    'expires'  => time() - 3600,
    'path'     => '/',
    'secure'   => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

!!! danger "Nunca confíes ciegamente en los datos de una cookie"
    El usuario puede modificar las cookies en su navegador. **Valida y sanea** siempre los datos que leas de `$_COOKIE`.

---

## Sesiones

Las sesiones almacenan datos en el servidor. El navegador solo guarda un ID de sesión (normalmente en una cookie llamada `PHPSESSID`).

### Ciclo de vida de una sesión

```mermaid
sequenceDiagram
    participant C as 🌐 Navegador
    participant S as 🖥️ Servidor

    C->>S: GET /login (sin sesión)
    S-->>C: 200 OK + Set-Cookie: PHPSESSID=abc123
    Note over S: Crea archivo de sesión en servidor

    C->>S: POST /login (PHPSESSID=abc123)
    S->>S: Carga sesión abc123
    S->>S: $_SESSION['usuario_id'] = 42
    S-->>C: 302 Redirect /dashboard

    C->>S: GET /dashboard (PHPSESSID=abc123)
    S->>S: Carga sesión → usuario_id = 42
    S-->>C: 200 OK (página personalizada)
```

### Usar sesiones en PHP

```php
<?php
// Siempre llamar session_start() antes de acceder a $_SESSION
session_start();

// Guardar datos
$_SESSION['usuario_id']   = 42;
$_SESSION['usuario_nombre'] = 'Ana García';
$_SESSION['rol']          = 'editor';

// Leer datos
$nombre = $_SESSION['usuario_nombre'] ?? 'Invitado';

// Eliminar una variable de sesión
unset($_SESSION['carrito_temporal']);

// Destruir toda la sesión (logout)
session_start();
$_SESSION = [];
session_destroy();
```

---

## Autenticación con sesiones

```php title="login.php"
<?php
session_start();

// Redirigir si ya está autenticado
if (isset($_SESSION['usuario_id'])) {
    header('Location: /dashboard.php');
    exit;
}

$error = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email    = trim($_POST['email'] ?? '');
    $password = $_POST['password'] ?? '';

    // En producción: consultar la base de datos
    // Aquí usamos un usuario de ejemplo
    $usuariosBD = [
        ['id' => 1, 'email' => 'admin@ejemplo.com', 'hash' => password_hash('secreto', PASSWORD_DEFAULT), 'rol' => 'admin'],
    ];

    $usuarioEncontrado = null;
    foreach ($usuariosBD as $u) {
        if ($u['email'] === $email && password_verify($password, $u['hash'])) {
            $usuarioEncontrado = $u;
            break;
        }
    }

    if ($usuarioEncontrado) {
        // Regenerar ID de sesión para prevenir session fixation
        session_regenerate_id(true);
        $_SESSION['usuario_id'] = $usuarioEncontrado['id'];
        $_SESSION['usuario_email'] = $usuarioEncontrado['email'];
        $_SESSION['rol'] = $usuarioEncontrado['rol'];
        header('Location: /dashboard.php');
        exit;
    } else {
        $error = 'Credenciales incorrectas.';
    }
}
?>
```

```php title="auth_check.php — helper para proteger páginas"
<?php
function requireAuth(): void
{
    session_start();
    if (!isset($_SESSION['usuario_id'])) {
        header('Location: /login.php');
        exit;
    }
}

function requireRole(string $rol): void
{
    requireAuth();
    if (($_SESSION['rol'] ?? '') !== $rol) {
        http_response_code(403);
        die('Acceso no autorizado.');
    }
}
```

```php title="dashboard.php"
<?php
require_once 'auth_check.php';
requireAuth();

session_start();
echo "Bienvenido, " . htmlspecialchars($_SESSION['usuario_email']);
```

---

## Buenas prácticas

!!! tip "Configuración recomendada para sesiones"
    ```php
    <?php
    ini_set('session.cookie_httponly', 1);
    ini_set('session.cookie_secure', 1);     // Solo HTTPS
    ini_set('session.cookie_samesite', 'Lax');
    ini_set('session.use_strict_mode', 1);   // Rechazar IDs externos
    ini_set('session.gc_maxlifetime', 1800); // 30 min de inactividad
    session_start();
    ```

!!! warning "Session fixation"
    Siempre llama `session_regenerate_id(true)` después de que un usuario se autentique correctamente. Esto genera un nuevo ID de sesión, invalidando el anterior y previniendo el ataque de fijación de sesión.

!!! danger "Nunca almacenes contraseñas en texto plano"
    Usa siempre `password_hash($password, PASSWORD_DEFAULT)` para guardar contraseñas y `password_verify($input, $hash)` para verificarlas.

---

## Resumen

!!! success "Puntos clave"
    - **Cookies**: datos en el cliente, límite ~4KB, persisten entre sesiones. Úsalas con `httponly`, `secure` y `samesite`.
    - **Sesiones**: datos en el servidor, más seguras para información sensible. El cliente solo guarda el ID.
    - Siempre `session_start()` **antes** de cualquier salida.
    - Regenera el ID de sesión tras el login (`session_regenerate_id(true)`).
    - Usa `password_hash()` / `password_verify()` para contraseñas.

---

## Recursos complementarios

- [Sesiones en PHP — Manual](https://www.php.net/manual/es/book.session.php)
- [setcookie() — PHP Manual](https://www.php.net/manual/es/function.setcookie.php)
- [password_hash() — PHP Manual](https://www.php.net/manual/es/function.password-hash.php)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

## Ejercicios

??? example "Ejercicio 1 — Contador de visitas con cookie"
    Crea una página que lleve la cuenta de cuántas veces ha visitado el usuario la página usando una cookie. Muestra el número de visitas y un botón para resetear el contador.

    ??? success "Solución"
        ```php title="visitas.php"
        <?php
        $visitas = (int)($_COOKIE['visitas'] ?? 0);

        if (isset($_GET['reset'])) {
            setcookie('visitas', '0', ['expires' => time() + 86400 * 365, 'path' => '/', 'httponly' => true, 'samesite' => 'Lax']);
            $visitas = 0;
        } else {
            $visitas++;
            setcookie('visitas', (string)$visitas, ['expires' => time() + 86400 * 365, 'path' => '/', 'httponly' => true, 'samesite' => 'Lax']);
        }
        ?>
        <p>Has visitado esta página <strong><?= $visitas ?></strong> veces.</p>
        <a href="?reset=1">Resetear contador</a>
        ```

??? example "Ejercicio 2 — Sistema de login/logout"
    Implementa un sistema de login con sesiones: formulario de login, verificación de credenciales (hardcoded), página protegida y logout.

    ??? success "Estructura de la solución"
        - `login.php` — Formulario + validación
        - `dashboard.php` — Página protegida (verifica sesión)
        - `logout.php` — Destruye la sesión y redirige

        Ver el código completo en la sección de teoría anterior.
