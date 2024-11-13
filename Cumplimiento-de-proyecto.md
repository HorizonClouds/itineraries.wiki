# Proyecto de Aplicación Cloud Native

## Objetivos
El objetivo del proyecto es diseñar e implementar una aplicación Cloud Native basada en una arquitectura de microservicios. La temática es libre, pero debe ser validada por el profesor. Cada pareja desarrollará al menos un microservicio, y la evaluación se realizará tanto a nivel de microservicio individual como de aplicación completa.

---

## Requisitos de Microservicio Básico
Cada microservicio debe cumplir con los siguientes requisitos básicos:

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| API REST con métodos GET, POST, PUT, DELETE y códigos de estado adecuados | NO       |                   |
| Mecanismo de autenticación              | NO       |                   |
| Frontend para realizar todas las operaciones de la API | NO       |                   |
| Despliegue accesible desde la nube      | NO       |                   |
| API accesible con versionado            | NO       |                   |
| Documentación de operaciones API (petición y respuesta)        | NO       |                   |
| Persistencia con MongoDB o NoSQL        | NO       |                   |
| Validación pre-guardado en DB (ej. mongoose) | NO       |                   |
| Código fuente en GitHub usando GitHub Flow | NO       |                   |
| Integración continua con GitHub Actions (cada commit) | NO       |                   |
| Imagen Docker del proyecto              | NO       |                   |
| Pruebas (positivas y negativas) funciones backend.  | NO       |                   |
| Pruebas de integración con la base de datos | NO       |                   |

---

## Requisitos de Microservicio Avanzado
Añade uno o varios de estos requisitos avanzados al microservicio básico:

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Frontend con rutas y navegación         | NO       |                   |
| Pruebas en la interfaz de usuario       | NO       |                   |
| Patrón "Materialized View"              | NO       |                   |
| Caché o mecanismo de optimización de acceso a datos | NO       |                   |
| Consumo de API externa o almacenamiento en cloud como Amazon S3 | NO       |                   |
| Mecanismo de autenticación con JWT      | NO       |                   |
| Implementación de "Circuit Breaker"     | NO       |                   |
| Microservicio adicional con arquitectura serverless  (Functions-as-aService) | NO       |                   |
| Gestión de capacidad con throttling o feature toggles | NO       |                   |
| Extensión acordada con profesor | NO       |                   |

---

## Aplicación Basada en Microservicios Básica (GRUPAL)
Características necesarias para una aplicación basada en microservicios básica:

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Interacción completa entre microservicios integrando información a través del backend | NO       |                   |

---

## Aplicación Basada en Microservicios Avanzada (GRUPAL)
Añade uno o varios de estos requisitos a la aplicación básica:

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Frontend común integrando los frontends de cada microservicio | NO       |                   |
| Pruebas de integración automatizadas con otros microservicios | NO       |                   |
| Uso de API Gateway con funcionalidad avanzada (e.g., throttling, autenticación) | NO       | |
| Sistema de comunicación asíncrono con cola de mensajes para microservicios | NO       | |
| Mecanismo para deshacer transacciones distribuidas | NO       | |
| Extensión acordada con profesor | NO       | |

---

## Niveles de Evaluación

### Nivel hasta 5 puntos

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Microservicio básico completamente implementado | NO       |                   |
| Diseño de un customer agreement para la aplicación en su conjunto con, al menos, dos planes de precios que consideren características funcionales y extrafuncionales. Este diseño debe contemplar el uso de algún servicio externo con un plan de precios múltiple como SendGrid. | NO       |                   |
| Documento incluido en el repositorio del microservicio (o en el wiki del repositorio en Github) por cada pareja indicando: | NO       |                   |
| - El nivel de acabado al que se presentan       | NO       |                   |
| - Una descripción de la aplicación              | NO       |                   |
| - La descomposición en microservicios indicando cuál es el implementado por la pareja. | NO       |                   |
| - El customer agreement de la aplicación        | NO       |                   |
| - Una descripción del API REST del microservicio | NO       |                   |
| - Por cada uno de los requisitos del microservicio, una justificación de cómo se ha ido consiguiendo. En donde aplique, la justificación debe incluir detalles sobre el sitio del código donde se puede encontrar evidencias de esa implementación. | NO       |                   |
| - Análisis de los esfuerzos (en horas) dedicadas por cada uno. Para esto se recomienda utilizar una herramienta de time tracking como Clockify o Toggl. | NO       |                   |
| Vídeo de demostración del microservicio o aplicación funcionando. | NO       |                   |
| Presentación preparada para ser presentada en 30 minutos por cada equipo de 8/10 personas comentando: | NO       |                   |
| - Descripción de la aplicación y su customer agreement | NO       |                   |
| - Descomposición en microservicios                | NO       |                   |
| - Análisis de la capacidad (si aplica)            | NO       |                   |
| - Diseño de cada microservicio                    | NO       |                   |
| - Todos los aspectos relevantes de la aplicación y de cada microservicio | NO       |                   |
| - Demostración de la aplicación funcionando       | NO       |                   |
| - Conclusiones / Lecciones aprendidas             | NO       |                   |

### Nivel hasta 7 puntos

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Debe incluir todos los requisitos del nivel hasta 5 puntos | NO       |                   |
| Aplicación basada en microservicios básica implementada | NO       |                   |
| Extensión del documento del microservicio con un análisis de límites de capacidad del customer agreement asumiendo que esto no tiene implicaciones en el precio. | NO       |                   |
| Al menos 3 de las características del microservicio avanzado implementados | NO       |                   |

### Nivel hasta 9 puntos

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Debe incluir todos los requisitos del nivel hasta 7 puntos | NO       |                   |
| Un mínimo de 20 pruebas de componente implementadas incluyendo escenarios positivos y negativos. | NO       |                   |
| Extensión del documento del microservicio con un estudio para determinar el coste de cada plan del customer agreement de forma justificada en base al análisis de capacidad. | NO       |                   |
| Tener el API REST documentado con swagger (OpenAPI). | NO       |                   |
| Al menos 5 de las características del microservicio avanzado implementados. | NO       |                   |
| Al menos 3 de las características de la aplicación basada en microservicios avanzada implementados | NO       |                   |

### Nivel hasta 10 puntos

| Requisito                               | Cumplido | Enlace a Pruebas |
|-----------------------------------------|----------|-------------------|
| Debe incluir todos los requisitos del nivel hasta 9 puntos | NO       |                   |
| Implementar con feature toggles o un mecanismo similar los distintos niveles de funcionalidad ofrecidos a los clientes según el plan de precios elegido. | NO       |                   |
| Al menos 6 características del microservicio avanzado implementados. | NO       |                   |
| Al menos 4 características de la aplicación basada en microservicios avanzada implementados. | NO       |                   |
---

## Notas Finales
- Cada microservicio debe ser funcional, sin errores aparentes, y seguir la semántica adecuada de los verbos REST.
- La contribución de cada miembro del equipo debe ser clara y suficiente, con penalizaciones posibles en caso contrario.
- La calidad del código y la presentación son requisitos importantes, y se penalizarán los trabajos que no cumplan con los estándares mínimos.

---
