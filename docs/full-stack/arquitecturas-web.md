# Arquitecturas Web

La arquitectura de una aplicación web define cómo se organizan y comunican sus componentes. Elegir la arquitectura correcta tiene un impacto directo en la escalabilidad, el mantenimiento y el rendimiento del sistema.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Describir el modelo cliente-servidor y sus variantes.
    - Distinguir entre arquitecturas monolíticas, por capas, SPA y microservicios.
    - Evaluar los pros y contras de cada arquitectura para un caso concreto.
    - Identificar qué arquitectura usa una aplicación web existente.

---

## Cliente-Servidor

El modelo cliente-servidor es la base de toda la web. El cliente (navegador) solicita recursos al servidor que los sirve.

```mermaid
flowchart LR
    C["🌐 Cliente\n(Navegador)"] -- "HTTP Request" --> S["🖥️ Servidor\nWeb/PHP"]
    S -- "HTTP Response\n(HTML, JSON...)" --> C
    S <--> DB[("🗃️ Base de datos")]
```

**Responsabilidades:**

| Cliente | Servidor |
|---------|---------|
| Presentación (HTML, CSS, JS) | Lógica de negocio |
| Interacción del usuario | Acceso a datos |
| Validación de UI | Autenticación/Autorización |
| Cacheo de recursos | Seguridad |

---

## Arquitectura de Tres Capas

Separa la aplicación en tres capas lógicas (y opcionalmente físicas):

```mermaid
flowchart TB
    P["🎨 Capa de Presentación\n(HTML, CSS, JavaScript)"]
    L["⚙️ Capa de Lógica de Negocio\n(PHP, controladores, servicios)"]
    D["🗃️ Capa de Datos\n(MySQL, PDO, repositorios)"]

    P <--> L
    L <--> D
```

Esta separación permite:
- Cambiar la base de datos sin tocar la presentación.
- Modificar la interfaz sin alterar la lógica.
- Reutilizar la lógica desde diferentes interfaces (web, API, CLI).

---

## Arquitectura Monolítica

Toda la aplicación (presentación, lógica y datos) en **un único despliegue**.

```
mi-app/
├── public/index.php
├── src/
│   ├── Controllers/
│   ├── Models/
│   └── Services/
└── views/
```

**Ventajas:**
- Simple de desarrollar y depurar.
- Fácil de desplegar.
- Sin latencia de red entre componentes.

**Inconvenientes:**
- Difícil de escalar horizontalmente partes específicas.
- Un fallo puede tumbar toda la aplicación.
- El equipo necesita coordinación estricta en proyectos grandes.

!!! info "Cuándo usar monolito"
    Para proyectos pequeños y medianos, startups en fase inicial, o cuando el equipo es pequeño. La mayoría de las aplicaciones PHP exitosas son monolitos bien estructurados.

---

## Single Page Application (SPA)

En una SPA, el servidor solo sirve una página HTML inicial y una API JSON. El JavaScript del cliente gestiona la navegación y el renderizado.

```mermaid
sequenceDiagram
    participant C as 🌐 Navegador (React/Vue)
    participant API as ⚙️ API PHP/REST
    participant DB as 🗃️ Base de datos

    C->>API: GET /index.html (primera carga)
    API-->>C: index.html + bundle.js

    C->>API: GET /api/productos (XHR/fetch)
    API->>DB: SELECT...
    DB-->>API: Datos
    API-->>C: JSON

    Note over C: Renderiza sin recargar página
```

**Ventajas:** Experiencia de usuario fluida (sin recargas), fácil desarrollo mobile.
**Inconvenientes:** SEO más complejo, mayor tiempo de carga inicial, requiere JavaScript habilitado.

---

## Microservicios

La aplicación se divide en **servicios independientes**, cada uno con su propia base de datos y responsabilidad.

```mermaid
flowchart LR
    GW["🔀 API Gateway"] --> US["👤 Servicio\nUsuarios :3001"]
    GW --> PS["🛍️ Servicio\nProductos :3002"]
    GW --> OS["📦 Servicio\nPedidos :3003"]
    GW --> NS["📧 Servicio\nNotificaciones :3004"]

    US --- DBU[("🗃️ BD Usuarios")]
    PS --- DBP[("🗃️ BD Productos")]
    OS --- DBO[("🗃️ BD Pedidos")]
```

**Ventajas:** Escalabilidad independiente, despliegues aislados, tecnologías diversas.
**Inconvenientes:** Complejidad operacional alta, latencia de red, dificultad de debugging distribuido.

!!! warning "No empieces con microservicios"
    Los microservicios añaden complejidad. Empieza con un monolito bien estructurado y extrae servicios solo cuando tengas problemas reales de escala o desarrollo en equipo grande.

---

## Comparativa

| | Monolito | SPA + API | Microservicios |
|---|---------|-----------|----------------|
| Complejidad inicial | Baja | Media | Alta |
| Escalabilidad | Limitada | Media | Alta |
| Despliegue | Simple | Moderado | Complejo |
| Ideal para | Apps pequeñas/medianas | Apps con cliente rico | Sistemas a gran escala |
| Equipo | 1-5 personas | 2-10 personas | 10+ personas |

---

## Resumen

!!! success "Puntos clave"
    - El modelo **cliente-servidor** es la base de la web; el cliente pide, el servidor responde.
    - La arquitectura de **tres capas** separa presentación, lógica y datos.
    - El **monolito** es la arquitectura más simple y adecuada para la mayoría de proyectos PHP.
    - Las **SPA** ofrecen mejor UX pero añaden complejidad en SEO y estado.
    - Los **microservicios** escalan bien pero son complejos de operar; no son la solución por defecto.

---

## Recursos complementarios

- [Patterns of Enterprise Application Architecture — Fowler](https://martinfowler.com/eaaCatalog/)
- [Microservices — Martin Fowler](https://martinfowler.com/articles/microservices.html)
- [The Twelve-Factor App](https://12factor.net/es/)
