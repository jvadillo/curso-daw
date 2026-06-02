# Ciclo de Vida del Software

El ciclo de vida del software define las fases que atraviesa un proyecto desde que surge la necesidad hasta que se retira el sistema. Entender estas fases es fundamental para planificar, ejecutar y mantener proyectos de calidad.

---

## Objetivos de aprendizaje

!!! objetivo "Al finalizar este tema serás capaz de"
    - Identificar y describir las fases del ciclo de vida del software.
    - Distinguir entre los modelos de desarrollo más comunes (cascada, iterativo, ágil).
    - Aplicar metodologías ágiles básicas en proyectos reales.
    - Planificar un proyecto web pequeño siguiendo el ciclo de vida.

---

## Fases del ciclo de vida

```mermaid
flowchart LR
    A["📋 Análisis\nde Requisitos"] --> B["🎨 Diseño"]
    B --> C["💻 Desarrollo"]
    C --> D["🧪 Testing"]
    D --> E["🚀 Despliegue"]
    E --> F["🔧 Mantenimiento"]
    F -.-> A
```

---

## Análisis

El análisis consiste en entender **qué** debe hacer el sistema. La salida de esta fase son los **requisitos**.

### Tipos de requisitos

- **Funcionales**: qué hace el sistema (registrar usuarios, procesar pedidos...).
- **No funcionales**: cómo lo hace (rendimiento, seguridad, usabilidad...).

### Técnicas de captura de requisitos

```
- Entrevistas con los stakeholders
- Observación del proceso actual
- Análisis de documentos existentes
- Talleres y brainstorming
- Historias de usuario (ver módulo Documentación)
```

---

## Diseño

En el diseño definimos **cómo** el sistema cumplirá los requisitos:

- **Diseño arquitectónico**: capas, módulos, tecnologías.
- **Diseño de base de datos**: modelo entidad-relación.
- **Diseño de interfaz**: wireframes, prototipos.
- **Diseño detallado**: clases, métodos, APIs internas.

---

## Desarrollo

La fase de implementación convierte el diseño en código funcional.

!!! tip "Buenas prácticas durante el desarrollo"
    - Usa **control de versiones** (Git) desde el primer día.
    - Escribe **código limpio**: nombres descriptivos, funciones pequeñas.
    - Aplica **principios SOLID** y patrones de diseño adecuados.
    - Escribe **pruebas unitarias** junto con el código (TDD si es posible).
    - Documenta las decisiones importantes.

---

## Testing

Las pruebas garantizan que el software cumple los requisitos y no tiene errores críticos.

| Tipo | Descripción | Herramienta PHP |
|------|-------------|-----------------|
| Unitario | Prueba funciones/clases aisladas | PHPUnit |
| Integración | Prueba la interacción entre módulos | PHPUnit |
| Funcional | Prueba el sistema desde la perspectiva del usuario | Selenium, Cypress |
| Rendimiento | Carga, estrés, escalabilidad | Apache JMeter |

```php title="Ejemplo de test unitario con PHPUnit"
<?php
use PHPUnit\Framework\TestCase;

class CalculadoraTest extends TestCase
{
    public function test_suma_dos_numeros(): void
    {
        $calc = new Calculadora();
        $this->assertEquals(5, $calc->sumar(2, 3));
    }

    public function test_division_por_cero_lanza_excepcion(): void
    {
        $this->expectException(DivisionByZeroError::class);
        $calc = new Calculadora();
        $calc->dividir(10, 0);
    }
}
```

---

## Despliegue

El despliegue pone el software en producción.

```mermaid
flowchart LR
    Dev["💻 Dev\n(local)"] --> CI["🔄 CI/CD\n(GitHub Actions)"]
    CI --> |Tests OK| Staging["🧪 Staging\n(preproducción)"]
    Staging --> |Aprobado| Prod["🚀 Producción"]
```

!!! info "CI/CD"
    **CI** (Integración Continua): cada push ejecuta los tests automáticamente.
    **CD** (Entrega Continua): si los tests pasan, el despliegue a producción es automático o semi-automático.

---

## Mantenimiento

El mantenimiento es la fase más larga. Incluye:

- **Correctivo**: corregir errores descubiertos en producción.
- **Adaptativo**: ajustar el software a cambios del entorno (nuevas versiones de PHP, cambios en APIs externas).
- **Perfectivo**: mejorar el rendimiento o añadir nuevas funcionalidades.
- **Preventivo**: refactorizar para reducir la deuda técnica.

---

## Modelos de ciclo de vida

| Modelo | Características | Cuándo usarlo |
|--------|-----------------|---------------|
| **Cascada** | Fases secuenciales, sin vuelta atrás | Requisitos muy estables y bien definidos |
| **Iterativo** | Ciclos cortos, entrega incremental | Requisitos parcialmente conocidos |
| **Scrum** | Sprints de 2-4 semanas, daily standup | Proyectos ágiles con equipos pequeños |
| **Kanban** | Flujo continuo, sin sprints | Mantenimiento, soporte, equipos variables |

---

## Resumen

!!! success "Puntos clave"
    - El ciclo de vida estructura el desarrollo en fases: análisis → diseño → desarrollo → testing → despliegue → mantenimiento.
    - Los **requisitos** son la base de todo proyecto; cambiarlos tarde es caro.
    - Las **metodologías ágiles** (Scrum, Kanban) permiten adaptarse a cambios durante el proyecto.
    - El **mantenimiento** ocupa el mayor porcentaje del ciclo de vida total de un sistema.
    - **CI/CD** automatiza la integración y el despliegue, reduciendo errores humanos.
