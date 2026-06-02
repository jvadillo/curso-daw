# Programación Orientada a Objetos en PHP

La Programación Orientada a Objetos (POO) es un paradigma que organiza el código en torno a **objetos**: entidades que encapsulan datos (propiedades) y comportamiento (métodos). PHP soporta POO desde la versión 5 y la ha mejorado significativamente en las versiones 7 y 8.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Definir clases y crear objetos en PHP.
    - Aplicar encapsulación con modificadores de acceso (`public`, `protected`, `private`).
    - Implementar herencia entre clases.
    - Usar interfaces y clases abstractas para definir contratos.
    - Aplicar polimorfismo para escribir código más flexible y reutilizable.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1TBpq0bqGed3FSSkZFF2H7qHvLc36pZKozBqCqItKbI8/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## Clases y Objetos

Una **clase** es una plantilla; un **objeto** es una instancia de esa plantilla.

```php
<?php
class Producto
{
    // Propiedades
    public string $nombre;
    public float  $precio;
    private int   $stock;

    // Constructor
    public function __construct(string $nombre, float $precio, int $stock = 0)
    {
        $this->nombre = $nombre;
        $this->precio = $precio;
        $this->stock  = $stock;
    }

    // Métodos
    public function getStock(): int
    {
        return $this->stock;
    }

    public function anadirStock(int $cantidad): void
    {
        if ($cantidad > 0) {
            $this->stock += $cantidad;
        }
    }

    public function __toString(): string
    {
        return "{$this->nombre} ({$this->precio} €)";
    }
}

// Crear objetos
$teclado = new Producto('Teclado mecánico', 89.99, 10);
$raton   = new Producto('Ratón inalámbrico', 34.99);

echo $teclado;              // Teclado mecánico (89.99 €)
echo $teclado->getStock();  // 10
$teclado->anadirStock(5);
echo $teclado->getStock();  // 15
```

---

## Encapsulación

La encapsulación protege el estado interno de un objeto y expone solo lo necesario.

| Modificador | Accesible desde |
|-------------|-----------------|
| `public` | Cualquier lugar |
| `protected` | La clase y sus subclases |
| `private` | Solo la propia clase |

```php
<?php
class CuentaBancaria
{
    private float $saldo;

    public function __construct(float $saldoInicial = 0.0)
    {
        if ($saldoInicial < 0) {
            throw new InvalidArgumentException('El saldo inicial no puede ser negativo.');
        }
        $this->saldo = $saldoInicial;
    }

    public function getSaldo(): float
    {
        return $this->saldo;
    }

    public function ingresar(float $cantidad): void
    {
        if ($cantidad <= 0) throw new InvalidArgumentException('La cantidad debe ser positiva.');
        $this->saldo += $cantidad;
    }

    public function retirar(float $cantidad): void
    {
        if ($cantidad <= 0) throw new InvalidArgumentException('La cantidad debe ser positiva.');
        if ($cantidad > $this->saldo) throw new RuntimeException('Saldo insuficiente.');
        $this->saldo -= $cantidad;
    }
}

$cuenta = new CuentaBancaria(100.0);
$cuenta->ingresar(50.0);
$cuenta->retirar(30.0);
echo $cuenta->getSaldo(); // 120.0
// $cuenta->saldo = 1000; // ❌ Error: propiedad privada
```

---

## Herencia

Una subclase **hereda** las propiedades y métodos de su clase padre y puede añadir o sobrescribir comportamiento.

```php
<?php
class Animal
{
    public function __construct(protected string $nombre) {}

    public function getNombre(): string
    {
        return $this->nombre;
    }

    public function hablar(): string
    {
        return '...';
    }
}

class Perro extends Animal
{
    public function hablar(): string  // Sobrescribir
    {
        return '¡Guau!';
    }

    public function buscarPalo(): string
    {
        return "{$this->nombre} busca el palo.";
    }
}

class Gato extends Animal
{
    public function hablar(): string
    {
        return '¡Miau!';
    }
}

$perro = new Perro('Rex');
$gato  = new Gato('Whiskers');

echo $perro->hablar();    // ¡Guau!
echo $gato->hablar();     // ¡Miau!
echo $perro->buscarPalo(); // Rex busca el palo.
```

---

## Polimorfismo

El polimorfismo permite tratar objetos de distintas clases de forma **uniforme** a través de una interfaz común.

```php
<?php
interface Figura
{
    public function area(): float;
    public function perimetro(): float;
}

class Circulo implements Figura
{
    public function __construct(private float $radio) {}

    public function area(): float
    {
        return M_PI * $this->radio ** 2;
    }

    public function perimetro(): float
    {
        return 2 * M_PI * $this->radio;
    }
}

class Rectangulo implements Figura
{
    public function __construct(
        private float $ancho,
        private float $alto
    ) {}

    public function area(): float
    {
        return $this->ancho * $this->alto;
    }

    public function perimetro(): float
    {
        return 2 * ($this->ancho + $this->alto);
    }
}

// Tratamos todas las figuras de forma uniforme
$figuras = [
    new Circulo(5),
    new Rectangulo(4, 6),
    new Circulo(3),
];

foreach ($figuras as $figura) {
    printf("Área: %.2f | Perímetro: %.2f\n",
        $figura->area(),
        $figura->perimetro()
    );
}
```

---

## Clases abstractas

Una clase abstracta define una estructura base pero **no puede instanciarse**. Obliga a las subclases a implementar ciertos métodos.

```php
<?php
abstract class Vehiculo
{
    public function __construct(
        protected string $marca,
        protected string $modelo
    ) {}

    // Método abstracto: cada subclase DEBE implementarlo
    abstract public function tipoMotor(): string;

    // Método concreto: compartido por todas las subclases
    public function descripcion(): string
    {
        return "{$this->marca} {$this->modelo} — Motor: {$this->tipoMotor()}";
    }
}

class Coche extends Vehiculo
{
    public function tipoMotor(): string { return 'Gasolina'; }
}

class BicicletaElectrica extends Vehiculo
{
    public function tipoMotor(): string { return 'Eléctrico'; }
}

$coche   = new Coche('Toyota', 'Corolla');
$bici    = new BicicletaElectrica('Trek', 'FX+');

echo $coche->descripcion();  // Toyota Corolla — Motor: Gasolina
echo $bici->descripcion();   // Trek FX+ — Motor: Eléctrico

// $v = new Vehiculo('x', 'y'); // ❌ Error: clase abstracta
```

---

## Resumen

!!! success "Puntos clave"
    - Las **clases** son plantillas; los **objetos** son instancias con estado propio.
    - La **encapsulación** protege el estado interno con `private` y `protected`.
    - La **herencia** reutiliza código y permite especialización con `extends`.
    - Las **interfaces** definen contratos (`implements`); sin implementación.
    - Las **clases abstractas** combinan métodos abstractos y concretos.
    - El **polimorfismo** permite escribir código genérico que funciona con múltiples tipos.

---

## Recursos complementarios

- [Clases y Objetos — PHP Manual](https://www.php.net/manual/es/language.oop5.php)
- [Interfaces — PHP Manual](https://www.php.net/manual/es/language.oop5.interfaces.php)
- [Clases abstractas — PHP Manual](https://www.php.net/manual/es/language.oop5.abstract.php)
- [PHP The Right Way — OOP](https://phptherightway.com/#object_oriented_programming)

---

## Ejercicios

??? example "Ejercicio 1 — Sistema de empleados"
    Crea una jerarquía de clases para una empresa: clase base `Empleado` (nombre, salario) y subclases `Desarrollador` (lenguaje principal) y `Manager` (equipo a cargo). Implementa el método `descripcion()` con polimorfismo.

    ??? success "Solución"
        ```php
        <?php
        abstract class Empleado
        {
            public function __construct(
                protected string $nombre,
                protected float  $salario
            ) {}

            abstract public function rol(): string;

            public function descripcion(): string
            {
                return "{$this->nombre} [{$this->rol()}] — {$this->salario} €/mes";
            }
        }

        class Desarrollador extends Empleado
        {
            public function __construct(
                string $nombre,
                float $salario,
                private string $lenguaje
            ) {
                parent::__construct($nombre, $salario);
            }

            public function rol(): string
            {
                return "Dev {$this->lenguaje}";
            }
        }

        class Manager extends Empleado
        {
            public function __construct(
                string $nombre,
                float $salario,
                private int $tamanoEquipo
            ) {
                parent::__construct($nombre, $salario);
            }

            public function rol(): string
            {
                return "Manager ({$this->tamanoEquipo} personas)";
            }
        }

        $equipo = [
            new Desarrollador('Ana García', 3200, 'PHP'),
            new Desarrollador('Carlos Ruiz', 3500, 'JavaScript'),
            new Manager('Laura Pérez', 4800, 8),
        ];

        foreach ($equipo as $empleado) {
            echo $empleado->descripcion() . "\n";
        }
        ```
