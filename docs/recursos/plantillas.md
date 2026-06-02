# Plantillas de Proyecto

Estructuras de carpetas y archivos base listas para usar como punto de partida en tus proyectos.

---

## Plantilla PHP básico (sin framework)

```
mi-proyecto/
├── public/
│   ├── index.php          ← Entrada principal
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── src/
│   ├── config.php         ← Constantes y configuración
│   └── funciones.php      ← Funciones de utilidad
├── views/
│   ├── layout/
│   │   ├── header.php
│   │   └── footer.php
│   └── home.php
├── .env                   ← Variables de entorno (NO subir a Git)
├── .env.example           ← Plantilla de variables de entorno
├── .gitignore
└── README.md
```

```php title="public/index.php"
<?php
require_once __DIR__ . '/../src/config.php';

$pagina = $_GET['p'] ?? 'home';
$paginas = ['home', 'contacto', 'productos'];

if (!in_array($pagina, $paginas, true)) {
    http_response_code(404);
    $pagina = '404';
}

require __DIR__ . '/../views/layout/header.php';
require __DIR__ . "/../views/{$pagina}.php";
require __DIR__ . '/../views/layout/footer.php';
```

---

## Plantilla PHP MVC

```
mi-app-mvc/
├── public/
│   ├── index.php          ← Front Controller
│   ├── .htaccess          ← Redirigir todo a index.php
│   └── assets/
│       ├── css/
│       └── js/
├── src/
│   ├── Core/
│   │   ├── Controller.php
│   │   └── Router.php
│   ├── Controllers/
│   │   └── HomeController.php
│   └── Models/
│       └── Repository.php
├── views/
│   ├── layout/
│   │   ├── header.php
│   │   └── footer.php
│   └── home/
│       └── index.php
├── config/
│   └── database.php
├── vendor/                ← Generado por Composer
├── .env
├── .env.example
├── .gitignore
└── composer.json
```

```apache title="public/.htaccess"
Options -Indexes
RewriteEngine On

# Permitir archivos y carpetas que existan (CSS, JS, imágenes)
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

# Redirigir todo a index.php
RewriteRule ^ index.php [QSA,L]
```

```json title="composer.json"
{
    "name": "alumno/mi-app-mvc",
    "require": {
        "php": ">=8.1",
        "vlucas/phpdotenv": "^5.5"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    }
}
```

---

## Archivos de configuración estándar

### `.env.example`

```dotenv title=".env.example"
APP_ENV=development
APP_URL=http://localhost

DB_HOST=localhost
DB_PORT=3306
DB_NAME=mi_base_datos
DB_USER=root
DB_PASS=
```

### `.gitignore`

```gitignore title=".gitignore"
/vendor/
/.env
/public/uploads/
*.log
.DS_Store
Thumbs.db
```

### `README.md`

```markdown title="README.md (plantilla)"
# Nombre del Proyecto

Descripción breve del proyecto.

## Requisitos

- PHP >= 8.1
- MySQL >= 8.0
- Composer

## Instalación

```bash
git clone https://github.com/usuario/proyecto.git
cd proyecto
composer install
cp .env.example .env
# Edita .env con tus credenciales de base de datos
```

## Ejecución en desarrollo

```bash
php -S localhost:8000 -t public/
```

## Tests

```bash
./vendor/bin/phpunit
```
```

---

## Base de datos de ejemplo

```sql title="database/schema.sql"
-- Crear la base de datos
CREATE DATABASE IF NOT EXISTS mi_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE mi_app;

-- Tabla de usuarios
CREATE TABLE usuarios (
    id         INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre     VARCHAR(100)        NOT NULL,
    email      VARCHAR(255) UNIQUE NOT NULL,
    password   VARCHAR(255)        NOT NULL,
    rol        ENUM('admin','user') NOT NULL DEFAULT 'user',
    activo     TINYINT(1)          NOT NULL DEFAULT 1,
    creado_en  DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email)
) ENGINE=InnoDB;

-- Tabla de productos
CREATE TABLE productos (
    id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre      VARCHAR(200)       NOT NULL,
    descripcion TEXT,
    precio      DECIMAL(10,2)      NOT NULL,
    stock       INT UNSIGNED       NOT NULL DEFAULT 0,
    activo      TINYINT(1)         NOT NULL DEFAULT 1,
    creado_en   DATETIME           NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_activo (activo)
) ENGINE=InnoDB;
```
