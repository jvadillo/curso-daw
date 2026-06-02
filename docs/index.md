---
hide:
  - toc
---

# Desarrollo Web con PHP

<div class="home-hero" markdown>

## Bienvenido al curso

Un itinerario completo para aprender **desarrollo web con PHP**, desde los conceptos básicos del lenguaje hasta arquitecturas Full Stack, pasando por el acceso a bases de datos, la organización del código y el consumo de APIs.

<p class="subtitle">Formación orientada al módulo de Desarrollo de Aplicaciones Web (DAW)</p>

</div>

---

## ¿Qué aprenderás?

Este curso cubre las competencias necesarias para desarrollar aplicaciones web con PHP en el servidor, entender las arquitecturas modernas y trabajar con bases de datos relacionales de forma segura y eficiente.

!!! objetivo "Competencias del curso"
    - Programar en PHP tanto de forma procedural como orientada a objetos.
    - Gestionar el estado de las aplicaciones web con cookies y sesiones.
    - Acceder a bases de datos relacionales de forma segura con PDO.
    - Aplicar el patrón MVC para organizar proyectos PHP.
    - Desarrollar y consumir APIs REST.
    - Documentar y planificar proyectos de software.

---

## Itinerario formativo

```mermaid
flowchart LR
    A["🏠 Inicio"] --> B["🐘 PHP Básico"]
    B --> B1["Introducción"]
    B --> B2["Formularios"]
    B --> B3["Layouts & Vistas"]
    B --> B4["POO"]
    B --> B5["Dependencias"]
    B --> B6["Plantillas"]
    B --> C["⚙️ Back-End Avanzado"]
    C --> C1["Cookies & Sesiones"]
    C --> C2["Acceso a Datos"]
    C --> C3["PDO"]
    C --> D["🌐 Full Stack"]
    D --> D1["Ciclo de Vida"]
    D --> D2["Arquitecturas Web"]
    D --> D3["MVC en PHP"]
    D --> D4["APIs & Webservices"]
```

---

## Módulos del curso

<div class="module-grid" markdown>

<a class="module-card" href="php-basico/" markdown>
<div class="icon">🐘</div>
<h3>PHP Básico</h3>
<p>Fundamentos del lenguaje, formularios, organización de vistas y POO.</p>
</a>

<a class="module-card" href="backend-avanzado/" markdown>
<div class="icon">⚙️</div>
<h3>Back-End Avanzado</h3>
<p>Cookies, sesiones, acceso a bases de datos y PDO con prepared statements.</p>
</a>

<a class="module-card" href="full-stack/" markdown>
<div class="icon">🌐</div>
<h3>Full Stack</h3>
<p>Arquitecturas web, patrón MVC, almacenamiento en cliente y APIs REST.</p>
</a>

<a class="module-card" href="recursos/" markdown>
<div class="icon">📚</div>
<h3>Recursos</h3>
<p>Código de ejemplo, plantillas, referencias y material descargable.</p>
</a>

</div>

---

## Recomendaciones de uso

!!! tip "Cómo sacar el máximo partido"
    1. **Sigue el orden** del itinerario la primera vez que recorres el curso.
    2. **Lee las explicaciones** antes de ver la presentación de diapositivas.
    3. **Escribe el código** de los ejemplos en lugar de copiarlo directamente.
    4. **Resuelve los ejercicios** antes de consultar las soluciones.
    5. **Usa el buscador** (++ctrl+k++) para encontrar cualquier concepto rápidamente.

!!! note "Sobre las presentaciones"
    Cada tema incluye una presentación de Google Slides embebida que actúa como **hilo conductor** de los contenidos. El texto de la página amplía y complementa lo visto en las diapositivas.

---

## Estructura de cada página

Todas las páginas de contenido siguen este esquema:

| # | Sección | Descripción |
|---|---------|-------------|
| 1 | Introducción | Contexto y motivación del tema |
| 2 | Objetivos | Qué aprenderás al finalizar |
| 3 | Presentación | Google Slides embebida |
| 4 | Teoría ampliada | Explicaciones detalladas en Markdown |
| 5 | Ejemplos de código | Fragmentos funcionales comentados |
| 6 | Notas y advertencias | Admonitions con buenas prácticas |
| 7 | Recursos complementarios | Documentación oficial y enlaces útiles |
| 8 | Ejercicios | Propuestas con soluciones colapsables |

* [`zensical new`][new] - Create a new project
* [`zensical serve`][serve] - Start local web server
* [`zensical build`][build] - Build your site

  [new]: https://zensical.org/docs/usage/new/
  [serve]: https://zensical.org/docs/usage/preview/
  [build]: https://zensical.org/docs/usage/build/

## Examples

### Admonitions

> Go to [documentation](https://zensical.org/docs/authoring/admonitions/)

!!! note

    This is a **note** admonition. Use it to provide helpful information.

!!! warning

    This is a **warning** admonition. Be careful!

### Details

> Go to [documentation](https://zensical.org/docs/authoring/admonitions/#collapsible-blocks)

??? info "Click to expand for more info"

    This content is hidden until you click to expand it.
    Great for FAQs or long explanations.

## Code Blocks

> Go to [documentation](https://zensical.org/docs/authoring/code-blocks/)

``` python hl_lines="2" title="Code blocks"
def greet(name):
    print(f"Hello, {name}!") # (1)!

greet("Python")
```

1.  > Go to [documentation](https://zensical.org/docs/authoring/code-blocks/#code-annotations)

    Code annotations allow to attach notes to lines of code.

Code can also be highlighted inline: `#!python print("Hello, Python!")`.

## Content tabs

> Go to [documentation](https://zensical.org/docs/authoring/content-tabs/)

=== "Python"

    ``` python
    print("Hello from Python!")
    ```

=== "Rust"

    ``` rs
    println!("Hello from Rust!");
    ```

## Diagrams

> Go to [documentation](https://zensical.org/docs/authoring/diagrams/)

``` mermaid
graph LR
  A[Start] --> B{Error?};
  B -->|Yes| C[Hmm...];
  C --> D[Debug];
  D --> B;
  B ---->|No| E[Yay!];
```

## Footnotes

> Go to [documentation](https://zensical.org/docs/authoring/footnotes/)

Here's a sentence with a footnote.[^1]

Hover it, to see a tooltip.

[^1]: This is the footnote.


## Formatting

> Go to [documentation](https://zensical.org/docs/authoring/formatting/)

- ==This was marked (highlight)==
- ^^This was inserted (underline)^^
- ~~This was deleted (strikethrough)~~
- H~2~O
- A^T^A
- ++ctrl+alt+del++

## Icons, Emojis

> Go to [documentation](https://zensical.org/docs/authoring/icons-emojis/)

* :sparkles: `:sparkles:`
* :rocket: `:rocket:`
* :tada: `:tada:`
* :memo: `:memo:`
* :eyes: `:eyes:`

## Maths

> Go to [documentation](https://zensical.org/docs/authoring/math/)

$$
\cos x=\sum_{k=0}^{\infty}\frac{(-1)^k}{(2k)!}x^{2k}
$$

!!! warning "Needs configuration"
    Note that MathJax is included via a `script` tag on this page and is not
    configured in the generated default configuration to avoid including it
    in a pages that do not need it. See the documentation for details on how
    to configure it on all your pages if they are more Maths-heavy than these
    simple starter pages.

<script id="MathJax-script" src="https://unpkg.com/mathjax@3/es5/tex-mml-chtml.js"></script>
<script>
  window.MathJax = {
    tex: {
      inlineMath: [["\\(", "\\)"]],
      displayMath: [["\\[", "\\]"]],
      processEscapes: true,
      processEnvironments: true
    },
    options: {
      ignoreHtmlClass: ".*|",
      processHtmlClass: "arithmatex"
    }
  };

  document$.subscribe(() => {
    MathJax.startup.output.clearCache()
    MathJax.typesetClear()
    MathJax.texReset()
    MathJax.typesetPromise()
  })
</script>

## Task Lists

> Go to [documentation](https://zensical.org/docs/authoring/lists/#using-task-lists)

* [x] Install Zensical
* [x] Configure `zensical.toml`
* [x] Write amazing documentation
* [ ] Deploy anywhere

## Tooltips

> Go to [documentation](https://zensical.org/docs/authoring/tooltips/)

[Hover me][example]

  [example]: https://example.com "I'm a tooltip!"
