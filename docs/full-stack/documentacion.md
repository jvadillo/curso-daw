# Documentación de Proyectos de Software

Una buena documentación es la diferencia entre un proyecto mantenible y uno que solo entiende quien lo escribió. En este tema aprendemos a documentar requisitos, el diseño y el código de forma profesional.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Redactar historias de usuario siguiendo el formato estándar.
    - Identificar actores y escribir casos de uso.
    - Crear diagramas de clases y secuencia básicos con Mermaid.
    - Documentar una API REST.
    - Organizar la documentación técnica de un proyecto.

---

## Requisitos

Los requisitos describen qué debe hacer el sistema. Se dividen en:

**Requisitos funcionales** — comportamiento del sistema:
> "El sistema debe permitir que un usuario registrado añada productos a su carrito."

**Requisitos no funcionales** — calidades del sistema:
> "La página de inicio debe cargar en menos de 2 segundos con 100 usuarios concurrentes."

!!! tip "Características de un buen requisito (SMART)"
    - **S**pecific — concreto y sin ambigüedades.
    - **M**easurable — se puede verificar si se cumple.
    - **A**chievable — técnicamente realizable.
    - **R**elevant — aporta valor al proyecto.
    - **T**ime-bound — tiene un plazo o criterio de completitud.

---

## Historias de Usuario

Las historias de usuario capturan requisitos desde la perspectiva del usuario final.

**Formato:**
> Como **\[rol\]**, quiero **\[funcionalidad\]** para **\[beneficio\]**.

### Ejemplos

| ID | Historia | Criterios de Aceptación |
|----|----------|------------------------|
| HU-01 | Como **cliente**, quiero **registrarme con email y contraseña** para **acceder a mis pedidos**. | - El email debe ser único. - La contraseña debe tener mínimo 8 caracteres. - Se envía email de confirmación. |
| HU-02 | Como **cliente**, quiero **añadir productos al carrito** para **comprarlos después**. | - Se puede añadir la misma referencia varias veces. - El carrito persiste entre sesiones. |
| HU-03 | Como **admin**, quiero **ver el listado de pedidos** para **gestionar el inventario**. | - Se puede filtrar por estado y fecha. - Se puede exportar a CSV. |

### Estimación con puntos de historia

```
Fibonacci: 1, 2, 3, 5, 8, 13, 21...
- 1 pt: tarea trivial (30 min)
- 3 pt: tarea media (2-4 horas)
- 8 pt: tarea compleja (2-3 días)
- 13 pt: épica (dividir en sub-historias)
```

---

## Casos de Uso

Los casos de uso describen la interacción entre actores y el sistema.

```mermaid
flowchart TD
    Cliente(["👤 Cliente"])
    Admin(["👔 Administrador"])
    Sistema["⬛ Sistema Tienda"]

    Cliente --> R["Registrarse"]
    Cliente --> L["Iniciar sesión"]
    Cliente --> B["Buscar productos"]
    Cliente --> C["Gestionar carrito"]
    Cliente --> P["Realizar pedido"]
    Admin --> GP["Gestionar productos"]
    Admin --> GU["Gestionar usuarios"]
    Admin --> VP["Ver pedidos"]
    P --> |include| L
```

### Plantilla de caso de uso

```
CU-03: Realizar Pedido
─────────────────────────────────
Actor principal: Cliente
Precondiciones: Cliente autenticado, carrito no vacío
Flujo principal:
  1. Cliente pulsa "Confirmar pedido"
  2. Sistema muestra resumen (productos, total, dirección)
  3. Cliente confirma
  4. Sistema procesa el pago
  5. Sistema reduce el stock
  6. Sistema envía email de confirmación
  7. Sistema muestra pantalla de éxito
Flujos alternativos:
  4a. Pago rechazado → Sistema informa al cliente
  5a. Stock insuficiente → Sistema cancela el pedido y avisa
Postcondiciones: Pedido registrado, stock actualizado
```

---

## Documentación Técnica

### Diagrama de clases (Mermaid)

```mermaid
classDiagram
    class Usuario {
        +int id
        +string email
        +string passwordHash
        +string rol
        +DateTime creadoEn
        +verificarPassword(string) bool
    }
    class Pedido {
        +int id
        +int usuarioId
        +float total
        +string estado
        +DateTime creadoEn
        +calcularTotal() float
    }
    class LineaPedido {
        +int id
        +int pedidoId
        +int productoId
        +int cantidad
        +float precioUnitario
    }
    class Producto {
        +int id
        +string nombre
        +float precio
        +int stock
    }

    Usuario "1" --> "*" Pedido : realiza
    Pedido "1" --> "*" LineaPedido : contiene
    LineaPedido "*" --> "1" Producto : referencia
```

### Documentar una API REST

````markdown
## GET /api/productos

Devuelve la lista de productos activos.

**Parámetros query:**
| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| pagina | int | No | Número de página (default: 1) |
| por_pagina | int | No | Resultados por página (default: 10, max: 100) |
| categoria | int | No | Filtrar por ID de categoría |

**Respuesta 200 OK:**
```json
{
  "datos": [
    { "id": 1, "nombre": "Teclado mecánico", "precio": 89.99 }
  ],
  "meta": {
    "total": 42,
    "pagina": 1,
    "por_pagina": 10
  }
}
```
````

---

## Buenas prácticas

!!! tip "Documenta mientras desarrollas"
    La documentación escrita después de terminar el proyecto siempre está incompleta. Documenta las decisiones de diseño **en el momento** en que las tomas.

!!! note "README.md mínimo"
    Todo proyecto debe incluir un `README.md` con:
    - Descripción del proyecto
    - Requisitos previos
    - Instrucciones de instalación
    - Cómo ejecutar en desarrollo
    - Cómo ejecutar los tests
    - Variables de entorno necesarias

---

## Recursos complementarios

- [Historias de usuario — Atlassian](https://www.atlassian.com/es/agile/project-management/user-stories)
- [Mermaid — Diagramas en Markdown](https://mermaid.js.org/)
- [OpenAPI Specification](https://swagger.io/specification/)
- [Keep a Changelog](https://keepachangelog.com/es-ES/)
