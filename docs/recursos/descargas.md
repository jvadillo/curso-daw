# Descargas

Materiales descargables del curso: esquemas SQL, plantillas de proyecto y documentos de referencia.

---

## Esquemas de base de datos

### Schema básico (usuarios + productos)

El esquema SQL para empezar tus proyectos. Incluye las tablas `usuarios`, `productos` con índices correctos y charset `utf8mb4`.

Ver código completo en [Plantillas → Base de datos de ejemplo](plantillas.md).

---

## Plantillas de proyecto

### Plantilla PHP básico

Estructura de carpetas y archivos mínimos para un proyecto PHP sin framework:

- `public/index.php` — entrada principal con enrutamiento básico
- `views/layout/` — cabecera y pie de página reutilizables
- `.env.example` — variables de entorno de ejemplo
- `.gitignore` — configurado para PHP

Ver código completo en [Plantillas → Plantilla PHP básico](plantillas.md#plantilla-php-basico-sin-framework).

### Plantilla PHP MVC

Estructura completa para un proyecto MVC con Composer:

- Router básico
- Controlador base con método `render()`
- Repositorio base con `findAll()`, `findById()`, `delete()`
- `.htaccess` para redirigir al front controller

Ver código completo en [Plantillas → Plantilla PHP MVC](plantillas.md#plantilla-php-mvc).

---

## Documentos de referencia

### Checklist de seguridad Back-End

Lista de verificación antes de poner una aplicación en producción.

Ver en [Recursos Back-End → Checklist de seguridad](../backend-avanzado/recursos.md#checklist-de-seguridad-back-end).

### Comparativa de mecanismos de almacenamiento cliente

Tabla resumen de Cookies vs localStorage vs sessionStorage vs IndexedDB.

Ver en [Almacenamiento en Cliente](../full-stack/almacenamiento-cliente.md#vision-general).

---

## Materiales del curso

!!! info "Presentaciones"
    Las presentaciones de cada tema están embebidas directamente en las páginas correspondientes. Puedes acceder a ellas en modo pantalla completa haciendo clic en el icono de expansión de cada presentación.

!!! tip "Repositorio de ejercicios"
    Todos los ejercicios con sus soluciones están disponibles en el módulo [PHP Básico → Ejercicios y Soluciones](../php-basico/ejercicios.md).
