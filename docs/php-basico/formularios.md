# Formularios en PHP

Los formularios HTML son el mecanismo principal para que los usuarios envíen datos al servidor. PHP recibe esos datos a través de las superglobales `$_GET` y `$_POST`. Gestionar formularios de forma segura es una de las habilidades más importantes en el desarrollo web.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Distinguir entre los métodos HTTP GET y POST y cuándo usar cada uno.
    - Acceder a los datos enviados por un formulario desde PHP.
    - Validar y sanear la entrada del usuario en el servidor.
    - Aplicar buenas prácticas de seguridad: XSS, CSRF y validación.
    - Mostrar mensajes de error sin perder los datos introducidos por el usuario.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1Pcf9Q2YLgG8rK-gNe_8eAy3t0fQm0HJnvZPLc4-DADg/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## Introducción

Un formulario HTML envía datos al servidor cuando el usuario lo envía. PHP captura esos datos en dos superglobales:

- **`$_GET`**: datos enviados en la URL (visibles, cacheables, limitados en tamaño).
- **`$_POST`**: datos enviados en el cuerpo de la petición (no visibles en la URL, más seguros para datos sensibles).

---

## GET

GET añade los datos del formulario a la URL como *query string*: `?nombre=Ana&edad=25`.

```html title="buscar.html"
<form method="GET" action="resultados.php">
    <label for="q">Buscar:</label>
    <input type="text" id="q" name="q">
    <button type="submit">Buscar</button>
</form>
```

```php title="resultados.php"
<?php
// Verificar que el parámetro existe antes de usarlo
$query = isset($_GET['q']) ? trim($_GET['q']) : '';

if ($query === '') {
    echo '<p>Introduce un término de búsqueda.</p>';
} else {
    // Escapar para mostrar en HTML
    $queryEscapado = htmlspecialchars($query, ENT_QUOTES, 'UTF-8');
    echo "<p>Resultados para: <strong>$queryEscapado</strong></p>";
}
```

!!! info "Cuándo usar GET"
    - Búsquedas (la URL puede guardarse o compartirse).
    - Filtros y paginación.
    - Cualquier acción **idempotente** (no modifica datos).

---

## POST

POST envía los datos en el cuerpo de la petición HTTP, invisible en la URL.

```html title="registro.html"
<form method="POST" action="procesar.php">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="password">Contraseña:</label>
    <input type="password" id="password" name="password" required>

    <button type="submit">Registrarse</button>
</form>
```

```php title="procesar.php"
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nombre   = trim($_POST['nombre'] ?? '');
    $email    = trim($_POST['email'] ?? '');
    $password = $_POST['password'] ?? '';

    // Procesamiento...
    echo "Datos recibidos de " . htmlspecialchars($nombre, ENT_QUOTES, 'UTF-8');
}
```

---

## Validación

La validación **siempre** debe hacerse en el servidor. La validación de cliente (HTML5 / JavaScript) es solo una mejora de experiencia de usuario, nunca una garantía de seguridad.

```php title="validar.php"
<?php
$errores = [];
$nombre  = trim($_POST['nombre'] ?? '');
$email   = trim($_POST['email'] ?? '');
$edad    = $_POST['edad'] ?? '';

// Validaciones
if (empty($nombre)) {
    $errores[] = 'El nombre es obligatorio.';
} elseif (strlen($nombre) < 2 || strlen($nombre) > 100) {
    $errores[] = 'El nombre debe tener entre 2 y 100 caracteres.';
}

if (empty($email)) {
    $errores[] = 'El email es obligatorio.';
} elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $errores[] = 'El email no tiene un formato válido.';
}

if (!is_numeric($edad) || (int)$edad < 0 || (int)$edad > 120) {
    $errores[] = 'La edad debe ser un número entre 0 y 120.';
}

if (empty($errores)) {
    // Procesar datos válidos
    echo 'Formulario válido';
} else {
    foreach ($errores as $error) {
        echo '<p class="error">' . htmlspecialchars($error) . '</p>';
    }
}
```

### Funciones de validación y saneamiento

| Función | Descripción |
|---------|-------------|
| `filter_var($val, FILTER_VALIDATE_EMAIL)` | Valida formato de email |
| `filter_var($val, FILTER_VALIDATE_INT)` | Valida entero |
| `filter_var($val, FILTER_VALIDATE_URL)` | Valida URL |
| `filter_var($val, FILTER_SANITIZE_SPECIAL_CHARS)` | Sanea caracteres especiales |
| `trim()` | Elimina espacios en los extremos |
| `strip_tags()` | Elimina etiquetas HTML |
| `intval()` / `floatval()` | Convierte a número |

---

## Buenas prácticas

!!! danger "Regla de oro: nunca confíes en la entrada del usuario"
    Cualquier dato que venga del exterior (formularios, URLs, cookies, cabeceras HTTP) debe considerarse **potencialmente malicioso** hasta que se valide y sanee.

!!! warning "Prevención de XSS"
    Escapa **siempre** la salida hacia HTML:
    ```php
    echo htmlspecialchars($valor, ENT_QUOTES, 'UTF-8');
    ```

!!! tip "Token CSRF"
    Para formularios POST que modifican datos, incluye un token CSRF:
    ```php
    // Al generar el formulario
    session_start();
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));

    // En el formulario HTML
    echo '<input type="hidden" name="csrf_token" value="' 
         . $_SESSION['csrf_token'] . '">';

    // Al procesar el formulario
    if (!hash_equals($_SESSION['csrf_token'], $_POST['csrf_token'] ?? '')) {
        die('Token CSRF inválido.');
    }
    ```

---

## Resumen

!!! success "Puntos clave"
    - **GET** para operaciones de lectura/búsqueda; **POST** para modificaciones.
    - Valida **siempre en el servidor**, incluso si ya validas en el cliente.
    - Escapa toda salida con `htmlspecialchars()` para prevenir XSS.
    - Protege los formularios POST con tokens CSRF.
    - Usa `filter_var()` con las constantes `FILTER_VALIDATE_*` para validaciones comunes.

---

## Recursos complementarios

- [Superglobal `$_GET`](https://www.php.net/manual/es/reserved.variables.get.php)
- [Superglobal `$_POST`](https://www.php.net/manual/es/reserved.variables.post.php)
- [filter_var — PHP Manual](https://www.php.net/manual/es/function.filter-var.php)
- [OWASP — Cross-Site Scripting](https://owasp.org/www-community/attacks/xss/)
- [OWASP — CSRF](https://owasp.org/www-community/attacks/csrf)

---

## Ejercicios

??? example "Ejercicio 1 — Formulario de contacto con validación"
    Crea un formulario con los campos: nombre (obligatorio, mín. 3 chars), email (obligatorio, formato válido) y mensaje (obligatorio, mín. 20 chars). Si hay errores, muéstralos y conserva los valores ya introducidos. Si es válido, muestra un mensaje de éxito.

    ??? success "Solución"
        ```php title="contacto.php"
        <?php
        $errores = [];
        $nombre  = '';
        $email   = '';
        $mensaje = '';

        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            $nombre  = trim($_POST['nombre'] ?? '');
            $email   = trim($_POST['email'] ?? '');
            $mensaje = trim($_POST['mensaje'] ?? '');

            if (strlen($nombre) < 3)
                $errores['nombre'] = 'El nombre debe tener al menos 3 caracteres.';

            if (!filter_var($email, FILTER_VALIDATE_EMAIL))
                $errores['email'] = 'Email no válido.';

            if (strlen($mensaje) < 20)
                $errores['mensaje'] = 'El mensaje debe tener al menos 20 caracteres.';

            if (empty($errores)) {
                echo '<p>¡Mensaje enviado correctamente!</p>';
                exit;
            }
        }
        ?>
        <!DOCTYPE html>
        <html lang="es">
        <body>
        <form method="POST">
            <div>
                <label>Nombre:
                    <input type="text" name="nombre" value="<?= htmlspecialchars($nombre) ?>">
                </label>
                <?php if (isset($errores['nombre'])): ?>
                    <span class="error"><?= htmlspecialchars($errores['nombre']) ?></span>
                <?php endif; ?>
            </div>
            <div>
                <label>Email:
                    <input type="email" name="email" value="<?= htmlspecialchars($email) ?>">
                </label>
                <?php if (isset($errores['email'])): ?>
                    <span class="error"><?= htmlspecialchars($errores['email']) ?></span>
                <?php endif; ?>
            </div>
            <div>
                <label>Mensaje:
                    <textarea name="mensaje"><?= htmlspecialchars($mensaje) ?></textarea>
                </label>
                <?php if (isset($errores['mensaje'])): ?>
                    <span class="error"><?= htmlspecialchars($errores['mensaje']) ?></span>
                <?php endif; ?>
            </div>
            <button type="submit">Enviar</button>
        </form>
        </body>
        </html>
        ```
