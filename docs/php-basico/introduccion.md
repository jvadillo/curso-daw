# Introducción a PHP

PHP *(Hypertext Preprocessor)* es un lenguaje de programación del lado del servidor diseñado para el desarrollo web. A diferencia de HTML, que es estático, PHP genera contenido dinámico: puede leer bases de datos, procesar formularios, gestionar sesiones y mucho más.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Explicar qué es PHP y en qué se diferencia de HTML.
    - Escribir scripts PHP básicos con variables, operadores y estructuras de control.
    - Entender el ciclo petición-respuesta HTTP y el rol de PHP en él.
    - Usar funciones propias y de la biblioteca estándar de PHP.
    - Mezclar PHP con HTML para generar páginas dinámicas.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1Id_uNY1tUa1tl2Etstag6ogYru5erPWLYmGn7FgtQsk/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## ¿Qué es PHP?

PHP es un lenguaje **interpretado** que se ejecuta en el servidor. Cuando un usuario solicita una página `.php`, el servidor ejecuta el script y envía al navegador el HTML resultante. El cliente **nunca ve el código PHP**, solo el resultado.

```mermaid
sequenceDiagram
    participant Cliente as 🌐 Navegador
    participant Servidor as 🖥️ Servidor PHP
    participant BD as 🗃️ Base de datos

    Cliente->>Servidor: GET /index.php
    Servidor->>BD: SELECT ...
    BD-->>Servidor: Datos
    Servidor-->>Cliente: HTML generado
```

### Características principales

- **Embebible en HTML**: el código PHP se escribe entre las etiquetas `<?php` y `?>`.
- **Tipado dinámico**: no necesitas declarar el tipo de las variables.
- **Multiplataforma**: funciona en Linux, Windows y macOS.
- **Amplio ecosistema**: frameworks como Laravel, Symfony o CodeIgniter.

---

## Primer programa PHP

El script más sencillo posible:

```php title="hola.php"
<?php
echo "¡Hola, mundo!";
```

Mezclado con HTML:

```php title="saludo.php"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi primera página PHP</title>
</head>
<body>
    <h1><?php echo "¡Hola, " . htmlspecialchars("Mundo") . "!"; ?></h1>
    <p>La fecha de hoy es: <?php echo date("d/m/Y"); ?></p>
</body>
</html>
```

!!! warning "Nunca omitas `htmlspecialchars()`"
    Cuando muestres datos que provienen del usuario, usa siempre `htmlspecialchars()` o `htmlentities()` para prevenir ataques **XSS (Cross-Site Scripting)**.

---

## Conceptos básicos

### Variables y tipos

```php
<?php
// Variables: comienzan siempre con $
$nombre = "Ana";          // string
$edad   = 25;             // int
$precio = 9.99;           // float
$activo = true;           // bool
$nulo   = null;           // null

// Verificar tipo
var_dump($edad);           // int(25)
echo gettype($precio);     // double
```

### Operadores

```php
<?php
// Aritméticos
$suma    = 10 + 3;   // 13
$modulo  = 10 % 3;   // 1
$potencia = 2 ** 8;  // 256

// Comparación
var_dump(5 == "5");   // true  (solo valor)
var_dump(5 === "5");  // false (valor Y tipo)

// String
$saludo = "Hola" . " " . "mundo";  // concatenación
$rep    = str_repeat("ab", 3);     // "ababab"
```

### Estructuras de control

```php
<?php
$nota = 75;

if ($nota >= 90) {
    echo "Sobresaliente";
} elseif ($nota >= 70) {
    echo "Notable";
} elseif ($nota >= 50) {
    echo "Aprobado";
} else {
    echo "Suspenso";
}

// match (PHP 8.0+)
$estado = match(true) {
    $nota >= 90 => "Sobresaliente",
    $nota >= 70 => "Notable",
    $nota >= 50 => "Aprobado",
    default     => "Suspenso",
};
```

### Bucles

```php
<?php
// for
for ($i = 1; $i <= 5; $i++) {
    echo "$i ";  // 1 2 3 4 5
}

// foreach (arrays)
$frutas = ["manzana", "pera", "naranja"];
foreach ($frutas as $indice => $fruta) {
    echo "$indice: $fruta\n";
}

// while
$contador = 0;
while ($contador < 3) {
    echo $contador++;
}
```

### Funciones

```php
<?php
// Definición básica
function saludar(string $nombre, string $prefijo = "Hola"): string
{
    return "$prefijo, $nombre!";
}

echo saludar("María");           // Hola, María!
echo saludar("Carlos", "Buenos días");  // Buenos días, Carlos!

// Funciones anónimas (closures)
$doble = fn(int $n): int => $n * 2;
echo $doble(5);  // 10
```

### Arrays

```php
<?php
// Array indexado
$colores = ["rojo", "verde", "azul"];
echo $colores[0];        // rojo
echo count($colores);    // 3

// Array asociativo
$persona = [
    "nombre" => "Laura",
    "edad"   => 30,
    "ciudad" => "Madrid",
];
echo $persona["nombre"]; // Laura

// Array multidimensional
$alumnos = [
    ["nombre" => "Ana",   "nota" => 8.5],
    ["nombre" => "Pedro", "nota" => 7.0],
];

foreach ($alumnos as $alumno) {
    echo "{$alumno['nombre']}: {$alumno['nota']}\n";
}
```

---

## Resumen

!!! success "Puntos clave"
    - PHP se ejecuta **en el servidor** y genera HTML dinámico.
    - Las variables comienzan con `$` y su tipo es **dinámico**.
    - Usa `===` para comparaciones estrictas (valor **y** tipo).
    - Tipifica los parámetros y el retorno de tus funciones (PHP 7.0+).
    - Escapa siempre la salida con `htmlspecialchars()` para prevenir XSS.

---

## Recursos complementarios

- [Variables en PHP](https://www.php.net/manual/es/language.variables.php)
- [Tipos de datos](https://www.php.net/manual/es/language.types.php)
- [Funciones de strings](https://www.php.net/manual/es/ref.strings.php)
- [Funciones de arrays](https://www.php.net/manual/es/ref.array.php)

---

## Ejercicios

??? example "Ejercicio 1 — Calculadora básica"
    Crea un script PHP que reciba dos números y una operación (`suma`, `resta`, `multiplicacion`, `division`) como variables y muestre el resultado.

    ??? success "Solución"
        ```php
        <?php
        $a = 10;
        $b = 3;
        $operacion = "division";

        $resultado = match($operacion) {
            "suma"          => $a + $b,
            "resta"         => $a - $b,
            "multiplicacion"=> $a * $b,
            "division"      => $b !== 0 ? $a / $b : "Error: división por cero",
            default         => "Operación desconocida",
        };

        echo "Resultado: $resultado";
        ```

??? example "Ejercicio 2 — FizzBuzz"
    Muestra los números del 1 al 50. Para múltiplos de 3 escribe "Fizz", para múltiplos de 5 escribe "Buzz" y para múltiplos de ambos "FizzBuzz".

    ??? success "Solución"
        ```php
        <?php
        for ($i = 1; $i <= 50; $i++) {
            if ($i % 15 === 0)     echo "FizzBuzz\n";
            elseif ($i % 3 === 0)  echo "Fizz\n";
            elseif ($i % 5 === 0)  echo "Buzz\n";
            else                   echo "$i\n";
        }
        ```

??? example "Ejercicio 3 — Tabla de multiplicar"
    Genera la tabla de multiplicar del 1 al 10 usando arrays asociativos y muéstrala como lista HTML.

    ??? success "Solución"
        ```php
        <!DOCTYPE html>
        <html lang="es">
        <body>
        <?php for ($tabla = 1; $tabla <= 10; $tabla++): ?>
            <h3>Tabla del <?= $tabla ?></h3>
            <ul>
            <?php for ($i = 1; $i <= 10; $i++): ?>
                <li><?= $tabla ?> × <?= $i ?> = <?= $tabla * $i ?></li>
            <?php endfor; ?>
            </ul>
        <?php endfor; ?>
        </body>
        </html>
        ```
