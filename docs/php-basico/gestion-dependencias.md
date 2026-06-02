# Gestión de Dependencias con Composer

Composer es el gestor de dependencias estándar de PHP. Permite declarar las bibliotecas de terceros que necesita tu proyecto, descargarlas automáticamente e integrarlas mediante el autoloading PSR-4, evitando la necesidad de escribir `require` manualmente para cada clase.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Instalar y usar Composer en proyectos PHP.
    - Declarar dependencias en `composer.json`.
    - Instalar, actualizar y eliminar paquetes.
    - Configurar el autoloading PSR-4 para tus propias clases.
    - Entender la diferencia entre dependencias de producción y desarrollo.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/138ktLIlOkBdHrA6o3im4-kJ6GV51FhJG_PkXs1Yy5K8/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## ¿Qué es Composer?

Composer resuelve el problema del "dependency hell": gestiona versiones compatibles entre paquetes y sus dependencias transitivas. Funciona con [Packagist](https://packagist.org/), el repositorio central de paquetes PHP.

```mermaid
flowchart LR
    A["composer.json\n(tus dependencias)"] --> B["Composer"]
    B --> C["Packagist\n(repositorio)"]
    C --> B
    B --> D["vendor/\n(paquetes instalados)"]
    B --> E["composer.lock\n(versiones exactas)"]
    D --> F["vendor/autoload.php\n(autoloading)"]
```

---

## Instalación

Descarga el instalador desde [getcomposer.org](https://getcomposer.org/download/) o instala globalmente:

```bash
# Linux / macOS
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer

# Windows: descargar Composer-Setup.exe
# Verificar instalación:
composer --version
```

---

## Inicializar un proyecto

```bash
# Crear composer.json interactivamente
composer init

# O crear el archivo mínimo manualmente:
```

```json title="composer.json"
{
    "name": "mi-empresa/mi-proyecto",
    "description": "Aplicación web con PHP",
    "type": "project",
    "require": {
        "php": ">=8.1"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

---

## Instalar paquetes

```bash
# Instalar un paquete (dependencia de producción)
composer require vlucas/phpdotenv

# Instalar dependencia solo para desarrollo
composer require --dev phpunit/phpunit

# Instalar todas las dependencias declaradas en composer.json
composer install

# Actualizar a versiones compatibles más recientes
composer update

# Ver paquetes instalados
composer show
```

---

## Autoloading PSR-4

Con PSR-4, Composer mapea namespaces a directorios. Si configuras `"App\\" => "src/"`, la clase `App\Models\Usuario` debe estar en `src/Models/Usuario.php`.

```json title="composer.json (autoload)"
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

```bash
# Regenerar el autoloader después de cambiar composer.json
composer dump-autoload
```

```php title="src/Models/Usuario.php"
<?php
namespace App\Models;

class Usuario
{
    public function __construct(
        private string $nombre,
        private string $email
    ) {}

    public function getNombre(): string { return $this->nombre; }
    public function getEmail(): string  { return $this->email; }
}
```

```php title="public/index.php"
<?php
// Un solo require en el punto de entrada: ¡no más require manuales!
require_once __DIR__ . '/../vendor/autoload.php';

use App\Models\Usuario;

$usuario = new Usuario('Ana García', 'ana@ejemplo.com');
echo $usuario->getNombre(); // Ana García
```

---

## Dependencias de producción vs desarrollo

```json title="composer.json completo"
{
    "require": {
        "php": ">=8.1",
        "vlucas/phpdotenv": "^5.5",
        "ramsey/uuid": "^4.7"
    },
    "require-dev": {
        "phpunit/phpunit": "^11.0",
        "fakerphp/faker": "^1.23"
    }
}
```

```bash
# Instalar SIN dependencias de desarrollo (producción)
composer install --no-dev --optimize-autoloader
```

---

## Versioning semántico

Composer usa [semver](https://semver.org/): `MAJOR.MINOR.PATCH`

| Constraint | Significado |
|------------|-------------|
| `^1.2.3` | `>=1.2.3 <2.0.0` (recomendado) |
| `~1.2.3` | `>=1.2.3 <1.3.0` |
| `1.2.*`  | `>=1.2.0 <1.3.0` |
| `>=1.2.0` | Cualquier versión `>=1.2.0` |

!!! tip "Usa `^` en la mayoría de los casos"
    El operador caret `^` permite actualizaciones de versiones menores y parches, que según semver no deben romper la compatibilidad.

!!! warning "Sube `composer.lock` al repositorio"
    El archivo `composer.lock` fija las versiones exactas de todas las dependencias. Súbelo a Git para garantizar que todos los desarrolladores (y el servidor de producción) usen exactamente las mismas versiones. **Nunca lo elimines ni lo ignores en `.gitignore`**.

---

## Resumen

!!! success "Puntos clave"
    - Composer gestiona dependencias PHP a través de `composer.json`.
    - `composer install` descarga los paquetes; `composer update` los actualiza.
    - El autoloading PSR-4 elimina los `require` manuales en toda la aplicación.
    - Separa dependencias de producción (`require`) de las de desarrollo (`require-dev`).
    - `composer.lock` garantiza instalaciones reproducibles.

---

## Recursos complementarios

- [Documentación oficial de Composer](https://getcomposer.org/doc/)
- [Packagist — repositorio de paquetes](https://packagist.org/)
- [PSR-4 Autoloading Standard](https://www.php-fig.org/psr/psr-4/)
- [Semantic Versioning](https://semver.org/)

---

## Ejercicios

??? example "Ejercicio 1 — Proyecto con Composer y clases propias"
    1. Crea un proyecto PHP con `composer init`.
    2. Configura el autoloading PSR-4 para el namespace `MiApp\\` apuntando a `src/`.
    3. Crea la clase `MiApp\Utils\Formateador` con un método estático `moneda(float $valor): string` que devuelva el valor formateado como `"1.234,56 €"`.
    4. Úsala desde `public/index.php` sin ningún `require` manual (salvo el autoloader).

    ??? success "Solución"
        ```json title="composer.json"
        {
            "name": "mi-app/proyecto",
            "autoload": {
                "psr-4": { "MiApp\\": "src/" }
            }
        }
        ```

        ```php title="src/Utils/Formateador.php"
        <?php
        namespace MiApp\Utils;

        class Formateador
        {
            public static function moneda(float $valor): string
            {
                return number_format($valor, 2, ',', '.') . ' €';
            }
        }
        ```

        ```php title="public/index.php"
        <?php
        require_once __DIR__ . '/../vendor/autoload.php';

        use MiApp\Utils\Formateador;

        echo Formateador::moneda(1234.5678); // 1.234,57 €
        ```
