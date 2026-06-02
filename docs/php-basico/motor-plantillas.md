# Motor de Plantillas: Twig

Twig es el motor de plantillas más popular para PHP. Separa completamente la lógica de la presentación: las plantillas Twig solo pueden realizar operaciones de presentación, evitando por diseño que se cuele lógica de negocio en las vistas. Es el motor de plantillas por defecto en Symfony y ampliamente adoptado fuera de él.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Instalar Twig con Composer y configurarlo en un proyecto PHP.
    - Usar la sintaxis básica de Twig: variables, filtros, etiquetas y comentarios.
    - Aplicar herencia de plantillas con `{% extends %}` y `{% block %}`.
    - Incluir fragmentos reutilizables con `{% include %}` y `{% embed %}`.
    - Crear macros Twig para componentes repetibles.

---

## Presentación

<div class="slides-wrapper">
  <iframe src="https://docs.google.com/presentation/d/1BV8gxNFOB7QRezVxuLZKDqtc2kuqz3CEWKQcHXpCKes/embed?start=false&loop=false&delayms=3000" allowfullscreen></iframe>
</div>

---

## ¿Por qué Twig?

Con PHP puro en las vistas siempre existe la tentación (o el accidente) de añadir lógica de negocio. Twig lo impide por diseño: en una plantilla Twig **no puedes** ejecutar código PHP arbitrario.

| Característica | PHP puro | Twig |
|----------------|----------|------|
| Escapado automático | Manual | ✅ Por defecto |
| Herencia de plantillas | Con includes anidados | `extends` / `block` |
| Previene PHP en vistas | ❌ | ✅ |
| Sintaxis limpia | Regular | ✅ Clara y concisa |
| Caché de plantillas | ❌ | ✅ |

---

## Instalación y configuración

```bash
composer require twig/twig
```

```php title="public/index.php"
<?php
require_once __DIR__ . '/../vendor/autoload.php';

use Twig\Environment;
use Twig\Loader\FilesystemLoader;

// Crear el loader (carpeta de plantillas)
$loader = new FilesystemLoader(__DIR__ . '/../templates');

// Crear el entorno Twig
$twig = new Environment($loader, [
    'cache' => __DIR__ . '/../var/cache/twig',  // Caché en producción
    'debug' => true,                              // false en producción
]);

// Renderizar una plantilla con datos
echo $twig->render('inicio.html.twig', [
    'titulo'   => 'Bienvenido',
    'usuario'  => 'Ana',
    'productos'=> [
        ['nombre' => 'Teclado',  'precio' => 49.99],
        ['nombre' => 'Ratón',    'precio' => 29.99],
    ],
]);
```

---

## Sintaxis básica

### Variables y expresiones

```twig title="templates/ejemplo.html.twig"
{# Comentario Twig (no se renderiza en HTML) #}

{# Variables: {{ }} #}
<h1>Hola, {{ usuario }}!</h1>

{# Escapado automático — Twig escapa por defecto #}
<p>{{ nombre_html }}</p>

{# Desactivar escape para HTML confiable #}
<p>{{ contenido_html|raw }}</p>

{# Expresiones #}
<p>Total: {{ precio * cantidad }} €</p>
<p>Mayúsculas: {{ nombre|upper }}</p>
```

### Filtros comunes

```twig
{{ "hola mundo"|upper }}         {# HOLA MUNDO #}
{{ "HOLA"|lower }}               {# hola #}
{{ 1234.5|number_format(2, ',', '.') }}  {# 1.234,50 #}
{{ "  espacios  "|trim }}        {# espacios #}
{{ fecha|date("d/m/Y") }}        {# 02/06/2026 #}
{{ lista|join(", ") }}           {# a, b, c #}
{{ "texto"|truncate(50, "...") }}
```

### Etiquetas de control

```twig
{# Condicional #}
{% if usuario.esAdmin %}
    <span class="badge">Admin</span>
{% elseif usuario.esEditor %}
    <span class="badge">Editor</span>
{% else %}
    <span class="badge">Usuario</span>
{% endif %}

{# Bucle for #}
{% for producto in productos %}
    <div class="card">
        <h3>{{ producto.nombre }}</h3>
        <p>{{ producto.precio|number_format(2, ',', '.') }} €</p>
    </div>
{% else %}
    <p>No hay productos disponibles.</p>
{% endfor %}

{# Loop helper variables #}
{% for item in items %}
    {{ loop.index }}   {# 1, 2, 3... #}
    {{ loop.first }}   {# true en la primera iteración #}
    {{ loop.last }}    {# true en la última #}
{% endfor %}
```

---

## Herencia de plantillas

La herencia es la característica más potente de Twig. Define una plantilla base con bloques que las plantillas hijas pueden sobrescribir.

```twig title="templates/layout/base.html.twig"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>{% block titulo %}Mi Sitio{% endblock %} — DAW</title>
    {% block estilos %}
        <link rel="stylesheet" href="/css/main.css">
    {% endblock %}
</head>
<body>
    <header>
        <nav>
            <a href="/">Inicio</a>
            <a href="/productos">Productos</a>
        </nav>
    </header>

    <main>
        {% block contenido %}{% endblock %}
    </main>

    <footer>
        <p>&copy; {{ "now"|date("Y") }}</p>
    </footer>

    {% block scripts %}{% endblock %}
</body>
</html>
```

```twig title="templates/productos/lista.html.twig"
{% extends "layout/base.html.twig" %}

{% block titulo %}Productos{% endblock %}

{% block contenido %}
    <h1>Catálogo de Productos</h1>

    <div class="grid">
    {% for producto in productos %}
        <article class="card">
            <h2>{{ producto.nombre }}</h2>
            <p class="precio">{{ producto.precio|number_format(2, ',', '.') }} €</p>
            <a href="/producto/{{ producto.id }}">Ver más</a>
        </article>
    {% else %}
        <p>No hay productos disponibles.</p>
    {% endfor %}
    </div>
{% endblock %}
```

---

## Includes y Macros

```twig title="templates/componentes/alerta.html.twig"
<div class="alerta alerta--{{ tipo }}">
    <strong>{{ titulo }}:</strong> {{ mensaje }}
</div>
```

```twig title="templates/pagina.html.twig"
{% extends "layout/base.html.twig" %}

{% block contenido %}
    {# Incluir componente #}
    {% include "componentes/alerta.html.twig" with {
        tipo: "exito",
        titulo: "¡Éxito!",
        mensaje: "El formulario se ha enviado correctamente."
    } %}
{% endblock %}
```

```twig title="Macros — componentes reutilizables"
{% macro campo_formulario(nombre, tipo, etiqueta, valor = "", error = "") %}
    <div class="campo {% if error %}campo--error{% endif %}">
        <label for="{{ nombre }}">{{ etiqueta }}</label>
        <input type="{{ tipo }}" id="{{ nombre }}" name="{{ nombre }}"
               value="{{ valor|e }}">
        {% if error %}<span class="error">{{ error }}</span>{% endif %}
    </div>
{% endmacro %}

{# Uso #}
{% from _self import campo_formulario %}
{{ campo_formulario("email", "email", "Correo electrónico", email, errores.email) }}
```

---

## Resumen

!!! success "Puntos clave"
    - Twig escapa la salida **automáticamente**, previniendo XSS por defecto.
    - La herencia (`extends` + `block`) elimina la duplicación de layouts.
    - Los filtros (`|upper`, `|date`, `|number_format`) son la forma de transformar datos en la vista.
    - Los `include` y macros permiten componentizar la interfaz.
    - Usa la caché de Twig en producción para máximo rendimiento.

---

## Recursos complementarios

- [Documentación oficial de Twig](https://twig.symfony.com/doc/)
- [Twig en GitHub](https://github.com/twigphp/Twig)
- [Referencia de filtros Twig](https://twig.symfony.com/doc/3.x/filters/index.html)
- [Referencia de etiquetas Twig](https://twig.symfony.com/doc/3.x/tags/index.html)

---

## Ejercicios

??? example "Ejercicio 1 — Layout con herencia"
    Crea una aplicación PHP con Twig que tenga:
    - Una plantilla base `base.html.twig` con cabecera, contenido y pie.
    - Una plantilla `inicio.html.twig` que extienda la base y muestre una lista de artículos (array de PHP).
    - Una plantilla `articulo.html.twig` que extienda la base y muestre el detalle de un artículo.

    ??? success "Solución esquemática"
        ```twig title="templates/base.html.twig"
        <!DOCTYPE html>
        <html lang="es">
        <head><title>{% block titulo %}Sitio{% endblock %}</title></head>
        <body>
        <main>{% block contenido %}{% endblock %}</main>
        </body>
        </html>
        ```

        ```twig title="templates/inicio.html.twig"
        {% extends "base.html.twig" %}
        {% block titulo %}Artículos{% endblock %}
        {% block contenido %}
            <h1>Artículos</h1>
            {% for articulo in articulos %}
                <h2><a href="/articulo/{{ articulo.id }}">{{ articulo.titulo }}</a></h2>
                <p>{{ articulo.resumen }}</p>
            {% endfor %}
        {% endblock %}
        ```

        ```php title="public/index.php"
        <?php
        require_once '../vendor/autoload.php';
        $twig = new \Twig\Environment(new \Twig\Loader\FilesystemLoader('../templates'));

        $articulos = [
            ['id' => 1, 'titulo' => 'PHP 8.3',   'resumen' => 'Novedades de PHP 8.3'],
            ['id' => 2, 'titulo' => 'Twig 3',    'resumen' => 'Motor de plantillas moderno'],
        ];
        echo $twig->render('inicio.html.twig', ['articulos' => $articulos]);
        ```
