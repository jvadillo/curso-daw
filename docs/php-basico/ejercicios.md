# Ejercicios y Soluciones — PHP Básico

Repositorio de ejercicios resueltos organizados por tema. Intenta resolver cada ejercicio antes de consultar la solución.

!!! tip "Cómo usar esta página"
    Cada ejercicio incluye el enunciado y, colapsada, la solución. Haz clic en **"Solución"** solo cuando hayas intentado resolverlo por tu cuenta.

---

## Introducción a PHP

??? example "EJ-01 — Conversor de temperatura"
    Crea una función `celsius_a_fahrenheit(float $c): float` y otra `fahrenheit_a_celsius(float $f): float`. Muestra una tabla de conversión del 0 al 100 °C en saltos de 10.

    ??? success "Solución"
        ```php
        <?php
        function celsius_a_fahrenheit(float $c): float
        {
            return $c * 9 / 5 + 32;
        }

        function fahrenheit_a_celsius(float $f): float
        {
            return ($f - 32) * 5 / 9;
        }

        echo "°C\t°F\n";
        echo str_repeat('-', 15) . "\n";
        for ($c = 0; $c <= 100; $c += 10) {
            printf("%.0f\t%.1f\n", $c, celsius_a_fahrenheit($c));
        }
        ```

??? example "EJ-02 — Palíndromo"
    Crea una función `es_palindromo(string $texto): bool` que devuelva `true` si la cadena (ignorando mayúsculas, acentos y espacios) es un palíndromo.

    ??? success "Solución"
        ```php
        <?php
        function normalizar(string $texto): string
        {
            $texto = mb_strtolower($texto, 'UTF-8');
            $texto = preg_replace('/[^a-z0-9]/u', '', $texto);
            return $texto;
        }

        function es_palindromo(string $texto): bool
        {
            $normalizado = normalizar($texto);
            return $normalizado === strrev($normalizado);
        }

        $pruebas = ["Ana", "radar", "Hola mundo", "A man a plan a canal Panama"];
        foreach ($pruebas as $t) {
            $resultado = es_palindromo($t) ? "✅ palíndromo" : "❌ no palíndromo";
            echo "$t → $resultado\n";
        }
        ```

---

## Formularios

??? example "EJ-03 — Calculadora con formulario"
    Crea un formulario HTML que envíe dos números y una operación (`+`, `-`, `*`, `/`). El mismo archivo PHP procesa el formulario y muestra el resultado. Valida que los números sean válidos y que no se divida por cero.

    ??? success "Solución"
        ```php title="calculadora.php"
        <?php
        $resultado = null;
        $error = '';
        $a = $b = $op = '';

        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            $a  = $_POST['a'] ?? '';
            $b  = $_POST['b'] ?? '';
            $op = $_POST['op'] ?? '';

            if (!is_numeric($a) || !is_numeric($b)) {
                $error = 'Introduce números válidos.';
            } elseif ($op === '/' && (float)$b === 0.0) {
                $error = 'División por cero no permitida.';
            } else {
                $a = (float)$a;
                $b = (float)$b;
                $resultado = match($op) {
                    '+'     => $a + $b,
                    '-'     => $a - $b,
                    '*'     => $a * $b,
                    '/'     => $a / $b,
                    default => null,
                };
            }
        }
        ?>
        <!DOCTYPE html>
        <html lang="es"><body>
        <form method="POST">
            <input type="number" name="a" step="any"
                   value="<?= htmlspecialchars($a) ?>" required>
            <select name="op">
                <?php foreach (['+', '-', '*', '/'] as $o): ?>
                    <option <?= $op === $o ? 'selected' : '' ?>><?= $o ?></option>
                <?php endforeach; ?>
            </select>
            <input type="number" name="b" step="any"
                   value="<?= htmlspecialchars($b) ?>" required>
            <button type="submit">=</button>
        </form>
        <?php if ($error): ?>
            <p style="color:red"><?= htmlspecialchars($error) ?></p>
        <?php elseif ($resultado !== null): ?>
            <p>Resultado: <strong><?= $resultado ?></strong></p>
        <?php endif; ?>
        </body></html>
        ```

---

## Layouts y Vistas

??? example "EJ-04 — Mini portal con layout"
    Crea una aplicación con tres páginas (Inicio, Nosotros, Contacto) que compartan el mismo layout (cabecera con nav + pie de página). Cada página tiene su propio contenido. Usa `require` para el layout.

    ??? success "Estructura de la solución"
        ```
        public/
        ├── index.php      (Inicio)
        ├── nosotros.php   (Nosotros)
        └── contacto.php   (Contacto)
        views/
        ├── layout/
        │   ├── header.php
        │   └── footer.php
        └── pages/
            ├── inicio.php
            ├── nosotros.php
            └── contacto.php
        ```

        ```php title="views/layout/header.php"
        <!DOCTYPE html>
        <html lang="es">
        <head><meta charset="UTF-8"><title><?= htmlspecialchars($titulo ?? 'Sitio') ?></title></head>
        <body>
        <nav><a href="index.php">Inicio</a> | <a href="nosotros.php">Nosotros</a>
             | <a href="contacto.php">Contacto</a></nav>
        <main>
        ```

        ```php title="public/index.php"
        <?php
        $titulo = 'Inicio';
        require '../views/layout/header.php';
        require '../views/pages/inicio.php';
        require '../views/layout/footer.php';
        ```

---

## POO

??? example "EJ-05 — Carrito de la compra"
    Implementa las clases `Producto` (id, nombre, precio) y `Carrito` con métodos:
    - `agregar(Producto $p, int $cantidad = 1): void`
    - `eliminar(int $productoId): void`
    - `total(): float`
    - `items(): array`

    ??? success "Solución"
        ```php
        <?php
        class Producto
        {
            public function __construct(
                public readonly int    $id,
                public readonly string $nombre,
                public readonly float  $precio
            ) {}
        }

        class Carrito
        {
            /** @var array<int, array{producto: Producto, cantidad: int}> */
            private array $items = [];

            public function agregar(Producto $p, int $cantidad = 1): void
            {
                if (isset($this->items[$p->id])) {
                    $this->items[$p->id]['cantidad'] += $cantidad;
                } else {
                    $this->items[$p->id] = ['producto' => $p, 'cantidad' => $cantidad];
                }
            }

            public function eliminar(int $productoId): void
            {
                unset($this->items[$productoId]);
            }

            public function total(): float
            {
                return array_sum(array_map(
                    fn($item) => $item['producto']->precio * $item['cantidad'],
                    $this->items
                ));
            }

            public function items(): array
            {
                return $this->items;
            }
        }

        // Uso
        $carrito = new Carrito();
        $carrito->agregar(new Producto(1, 'Teclado', 49.99), 2);
        $carrito->agregar(new Producto(2, 'Ratón', 29.99));

        foreach ($carrito->items() as $item) {
            printf("%s x%d = %.2f €\n",
                $item['producto']->nombre,
                $item['cantidad'],
                $item['producto']->precio * $item['cantidad']
            );
        }
        printf("TOTAL: %.2f €\n", $carrito->total());
        ```

---

## Gestión de Dependencias

??? example "EJ-06 — Proyecto con vlucas/phpdotenv"
    1. Crea un proyecto con Composer.
    2. Instala `vlucas/phpdotenv`.
    3. Crea un archivo `.env` con las variables `APP_NAME`, `APP_ENV` y `DB_HOST`.
    4. Carga las variables en `index.php` y muéstralas.

    ??? success "Solución"
        ```env title=".env"
        APP_NAME="Mi Aplicación"
        APP_ENV=development
        DB_HOST=localhost
        ```

        ```php title="public/index.php"
        <?php
        require_once '../vendor/autoload.php';

        $dotenv = Dotenv\Dotenv::createImmutable(dirname(__DIR__));
        $dotenv->load();
        $dotenv->required(['APP_NAME', 'APP_ENV', 'DB_HOST']);

        echo "App: "    . htmlspecialchars($_ENV['APP_NAME']) . "\n";
        echo "Entorno: " . htmlspecialchars($_ENV['APP_ENV']) . "\n";
        echo "DB Host: " . htmlspecialchars($_ENV['DB_HOST']) . "\n";
        ```

        !!! warning "Seguridad"
            Añade `.env` a `.gitignore`. Nunca subas credenciales al repositorio.
