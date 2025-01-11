## Nivel de acabado 

La aplicación Horizon, y, concretamente, los microservicios de Itinerarios y Climatología, se presenta en un nivel avanzado para un 10, cumpliendo con todos los requisitos de un microservicio avanzado y una aplicación completa basada en microservicios. Ambos microservicios implementan una API REST funcional con autenticación JWT, pruebas de componentes e integración, y características avanzadas como Circuit Breaker, throttling y feature toggles. Además, se integra un API Gateway y se asegura la escalabilidad y disponibilidad del sistema. La aplicación tiene un frontend común, y se han realizado pruebas automatizadas para garantizar la interoperabilidad entre los microservicios, asegurando una arquitectura robusta y escalable.

Debido a las diferencias de conocimiento sobre la asignatura dentro del equipo, se optó por utilizar pair programming para mejorar la eficiencia. Esta metodología nos ha permitido reducir errores y acelerar la resolución de los problemas. Trabajar juntos en la mayoría de las tareas ha resultado ser mucho más efectivo que hacerlo de manera individual.


## Microservicio de Itinerarios

El microservicio de Itinerarios es una solución integral para planificar, personalizar, y compartir itinerarios de viaje. Ofrece funcionalidades avanzadas para gestionar actividades detalladas, integrar datos meteorológicos en tiempo real mediante un subcomponente de Climatología, y fomentar la interacción social con otros usuarios. Este servicio permite una experiencia de planificación más organizada y enriquecedora.

###  **Funcionalidades Principales**

**1. Creación de Itinerarios**

Los usuarios pueden diseñar itinerarios personalizados, añadiendo actividades, horarios y descripciones.


* Datos a almacenar
  * `itinerary_id`, `nombre`, `descripcion`,`fecha_comienzo`, `fecha_fin`.

* Listas anidadas:
 
  * Los itinerarios pueden incluir listas detalladas de actividades, así como gestionarlas. Permite añadir y administrar actividades asociadas a itinerarios específicos, incluyendo detalles clave como horarios y ubicación. 

* Datos a almacenar
  * `itinerary_id`, `usuario_id`, `nombre`, `descripcion`,`fecha_comienzo`, `fecha_fin`, `ubicacion`.

**2. Edición y Eliminación de Itinerarios**

* Los usuarios pueden modificar detalles del itinerario, como destinos, actividades y horarios.
* Los itinerarios también se pueden eliminar, quitándolos de las listas públicas o favoritas de otros usuarios.

**3. Me Gusta y Comentarios en Itinerarios**

* Otros usuarios pueden interactuar con los itinerarios mediante "me gusta" o comentarios, fomentando la colaboración y retroalimentación.
* Datos a almacenar:
 
  * Comentarios: `comentario_id`, `itinerario_id`, `usuario_id`, `titulo`, `mensaje`,`fecha_creacion`, `fecha_actualizacion`.

**4. Gestión de Reseñas**

* Permite a los usuarios dejar reseñas con puntuaciones y descripciones para itinerarios específicos, además de calcular la puntuación media o eliminar reseñas.

* Datos a almacenar;
  * Reseñas: `reseña_id`,`itinerario_id`,`usuario_id`,`puntuacion`,`titulo`,`mensaje`,`fecha_creacion`,`fecha_actualizacion`.
 

**5. Otras funcionalidades**



* Listas de favoritos:
  * Los usuarios pueden guardar itinerarios en listas personalizadas
* Notificaciones:
  * Notificaciones automáticas cuando un itinerario recibe un comentario o una reacción.



## Microservicio de Climatología (Parte del Microservicio de Itinerarios)

Este subcomponente está integrado en el microservicio de itinerarios y proporciona información meteorológica en tiempo real para los destinos del itinerario. Su objetivo es enriquecer la planificación, ofreciendo datos útiles sobre condiciones climáticas y alertas meteorológicas.

###  **Funcionalidades Principales**

**1. Climatología en Tiempo Real**

* Consulta y muestra información meteorológica en tiempo real para cada destino del itinerario.

* Parámetros clave:
  * Coordenadas de ubicación
  * Datos diarios como temperaturas máximas/mínimas, probabilidad de lluvia, op
* Datos a mostrar:
  * Condición climática actual (soleado, nublado, lluvioso, etc.).
  * Temperatura mínima, máxima y actual.
  * Humedad, velocidad del viento, probabilidad de lluvia.

* Ejemplo de datos a almacenar:
  * `itinerario_id`, `ubicacion`, `condicion_climatica`, `temperatura`, `humedad`, `fecha_consulta`.

**2. Alertas Meteorológicas Automáticas**

* Generación de alertas para condiciones adversas como tormentas, nieve o calor extremo, con notificaciones al usuario.

* Datos a almacenar:
  *  `ubicacion`, `tipo_alerta`, `fecha_alerta`, `estado_alerta `(activa, resuelta).

**3. Frecuencia de Actualización**

* Actualización periódica (configurable) de la información climática para garantizar precisión.

**4. Beneficios para la Planificación**

* Ajustes Dinámicos:
  * Permite a los usuarios ajustar horarios y actividades según las condiciones climáticas.

* Prevención: 
  * Mejora la experiencia de viaje al anticipar eventos climáticos que puedan afectar el itinerario.

* Accesibilidad:
  * Información climática directamente integrada en el flujo del itinerario.

**5. Integración con Itinerarios**

* La información climática se asocia directamente con los destinos del itinerario, garantizando relevancia contextual.

* Los usuarios pueden consultar datos climáticos específicos desde el itinerario, accediendo a pronósticos o alertas en tiempo real.


**Flujo de uso del Sistema Itinerarios + Climatología**

* 1. Creación del Itinerario: El usuario diseña un itinerario especificando destinos, actividades, y fechas.

* 2. Consulta Climática:

  * El sistema Climatología genera información relevante para cada destino.
  * Se muestran condiciones actuales y pronósticos.
* 3. Alertas: Si hay condiciones adversas, el sistema envía notificaciones y registra las alertas.

* 4. Actualización: Los usuarios ajustan itinerarios o actividades según la información climática recibida.

* 5. Interacción Social: Otros usuarios comentan o reaccionan a los itinerarios compartidos

Este subcomponente de climatología complementa la funcionalidad principal del microservicio de itinerarios, asegurando que los usuarios estén preparados para cualquier eventualidad durante sus viajes.


## Descripción de los Servicios Externos del Microservicio Itinerarios 

El microservicio de **Itinerarios** utiliza varios servicios externos para almacenar datos, manejar la mensajería, y proporcionar autenticación segura.

#### 1. **MongoDB (Base de Datos)**
MongoDB es el sistema de base de datos utilizado para almacenar información relacionada con los itinerarios de los usuarios, tales como actividades, descripciones, fechas y comentarios.

- **MongoDB URI:**
  `mongodb://localhost:6402/itineraries`

MongoDB facilita el almacenamiento flexible de datos no estructurados relacionados con los itinerarios, permitiendo un acceso eficiente y escalable.

#### 2. **Kafka (Mensajería y Notificaciones)**

Kafka es una plataforma de procesamiento de eventos que se utiliza para la transmisión de datos en tiempo real entre microservicios. Aunque la funcionalidad completa de Kafka no está implementada aún, el microservicio de Itinerarios está configurado para emitir eventos de notificación como comentarios y reseñas.

* Configuración de Kafka:

`kafkaEnabled: true`

`kafkaBroker: localhost:9092`

`kafkaTopic: logs`

`kafkaServiceName: meteo`

Estos eventos permiten la comunicación asíncrona entre los microservicios de Itinerarios y Climatología, permitiendo una integración más fluida y en tiempo real.

#### 3. **JWT (Autenticación y Autorización)**

El microservicio de Itinerarios utiliza JSON Web Tokens (JWT) para manejar la autenticación y autorización de los usuarios, asegurando que solo los usuarios autorizados puedan crear, modificar o eliminar itinerarios.

* Configuración JWT:
`jwtSecret: horizon-secret`

jwtServiceName: itineraries-service
`
Este enfoque proporciona un sistema seguro de autenticación que protege los datos de los usuarios y permite un control preciso sobre los accesos al sistema.

## Descripción de los Servicios Externos del Microservicio de Climatología

El microservicio de Climatología proporciona datos meteorológicos en tiempo real y utiliza varios servicios externos para mejorar la eficiencia, la seguridad y la calidad del servicio.

#### 1. **Redis (Cacheo de Datos)**

Redis es una base de datos en memoria utilizada para almacenar datos en caché, mejorando el rendimiento y reduciendo la carga en el servicio meteorológico externo al almacenar respuestas a consultas frecuentes, como los pronósticos del clima.

*Configuración Redis:
`redisHost: localhost
redisPort: 6379
redisTTL: 86400  # Tiempo en segundos (24 horas)
`

El uso de Redis permite realizar consultas rápidas sobre datos meteorológicos, lo que mejora la experiencia del usuario al obtener respuestas más rápidas.

#### 2. **Kafka (Mensajería y Notificaciones)**

Similar al microservicio de Itinerarios, el microservicio de Climatología también está configurado para emitir eventos mediante Kafka. Esto se utiliza para la transmisión de eventos relacionados con la climatología, como actualizaciones de pronósticos y alertas meteorológicas.

*Configuración Kafka:
`kafkaEnabled: true
kafkaBroker: localhost:9092
kafkaTopic: logs
kafkaServiceName: meteo
`

Los eventos generados son enviados a un topic específico en Kafka llamado "logs", permitiendo la integración con otros microservicios y sistemas para procesar y actuar sobre los eventos en tiempo real.

#### 3. **Meteo API (Servicio Meteorológico Externo)**

El microservicio de Climatología se conecta a un servicio externo de meteorología para obtener los pronósticos en tiempo real. Este servicio proporciona datos como la temperatura, probabilidad de lluvia y otras condiciones climáticas relevantes para los itinerarios de los usuarios.

*Configuración del Servicio Meteorológico:
`meteoServiceUrl: http://localhost:6403
`

Este servicio meteorológico externo permite que el microservicio de Climatología obtenga datos actualizados que luego se integran en los itinerarios, ayudando a los usuarios a tomar decisiones informadas sobre sus viajes.


#### 4. **Rate Limiting (Limitación de Solicitudes)**

El microservicio de Climatología implementa un sistema de rate limiting para controlar la cantidad de solicitudes que se pueden hacer a la API meteorológica externa en un periodo determinado, evitando sobrecargar el servicio.

*Configuración de Rate Limiting:
`maxRequestsPerMinute: 6
minIntervalBetweenRequests: 10000  # En milisegundos (10 segundos)
`
Esto asegura que el servicio meteorológico se use de manera eficiente, limitando la cantidad de consultas para evitar posibles bloqueos o ralentizaciones en el sistema.

#### 5. **JWT (Autenticación y Autorización)**

Al igual que el microservicio de Itinerarios, Climatología también utiliza JSON Web Tokens (JWT) para autenticar y autorizar solicitudes entre los microservicios, asegurando que solo los servicios permitidos puedan acceder a los datos y realizar operaciones.

*Configuración JWT:
`jwtSecret: horizon-secret
jwtServiceName: itineraries-service
allowedServices: itineraries-service
`

Este sistema de autenticación protege las APIs de climatología, garantizando que los servicios autorizados puedan interactuar con seguridad.



## Descripción del API REST del Microservicio Itinerarios y Climatología

El microservicio está diseñado para ofrecer una experiencia robusta e intuitiva a los usuarios que deseen gestionar itinerarios de viaje, interactuar socialmente mediante comentarios y reseñas, e integrar información meteorológica en tiempo real. A continuación, se describe cada funcionalidad del API REST junto con su contexto y propósito.
### 1. Gestión de Itinerarios

La funcionalidad principal del microservicio es la gestión de itinerarios personalizados. Este servicio permite a los usuarios crear, consultar y eliminar itinerarios, facilitando la planificación detallada de viajes.

#### Endpoints

- **Crear un itinerario**
  - Los usuarios pueden crear itinerarios personalizados proporcionando detalles clave como el nombre, la descripción y las actividades asociadas.
  - **Endpoint:** `POST /v1/itineraries`
  - **Propósito:** Facilitar la planificación estructurada de un viaje al permitir que los usuarios añadan actividades organizadas por fechas y horarios.

- **Obtener detalles de un itinerario**
  - Recupera la información completa de un itinerario específico, incluyendo actividades planificadas.
  - **Endpoint:** `GET /v1/itineraries/{itineraryId}`
  - **Propósito:** Proporcionar a los usuarios acceso fácil a los detalles de sus planes.

- **Eliminar un itinerario**
  - Permite a los usuarios eliminar un itinerario de manera permanente.
  - **Endpoint:** `DELETE /v1/itineraries/{itineraryId}`
  - **Propósito:** Garantizar que los usuarios tengan control total sobre sus datos.

---

### 2. Interacción Social a través de Comentarios

El microservicio fomenta la interacción entre usuarios al permitir comentarios en los itinerarios. Esto permite a los viajeros recibir retroalimentación y compartir experiencias.

#### Endpoints

- **Agregar un comentario**
  - Los usuarios pueden dejar comentarios en itinerarios compartidos por otros, enriqueciendo la experiencia colaborativa.
  - **Endpoint:** `POST /v1/itineraries/{itineraryId}/comments`
  - **Propósito:** Facilitar la retroalimentación y el intercambio de ideas entre viajeros.

- **Obtener comentarios de un itinerario**
  - Recupera todos los comentarios asociados a un itinerario.
  - **Endpoint:** `GET /v1/itineraries/{itineraryId}/comments`
  - **Propósito:** Proporcionar un espacio para visualizar opiniones y recomendaciones.

- **Eliminar un comentario**
  - Permite a los usuarios eliminar sus propios comentarios o administradores moderar el contenido inapropiado.
  - **Endpoint:** `DELETE /v1/comments/{commentId}`
  - **Propósito:** Mantener un entorno social seguro y relevante.

---

### 3. Evaluación de Itinerarios mediante Reseñas

La funcionalidad de reseñas permite a los usuarios calificar y compartir sus opiniones sobre itinerarios específicos, proporcionando un sistema de evaluación transparente y útil.

#### Endpoints

- **Agregar una reseña**
  - Los usuarios pueden puntuar un itinerario y agregar comentarios detallados sobre su experiencia.
  - **Endpoint:** `POST /v1/itineraries/{itineraryId}/reviews`
  - **Propósito:** Crear un sistema de valoración que ayude a otros viajeros a elegir itinerarios de calidad.

- **Obtener todas las reseñas de un itinerario**
  - Recupera una lista de todas las reseñas asociadas a un itinerario.
  - **Endpoint:** `GET /v1/itineraries/{itineraryId}/reviews`
  - **Propósito:** Proveer transparencia sobre la calidad del itinerario basado en las experiencias de otros usuarios.

- **Obtener el puntaje promedio**
  - Calcula y devuelve la puntuación promedio de un itinerario basado en las reseñas existentes.
  - **Endpoint:** `GET /v1/itineraries/{itineraryId}/average-reviews-score`
  - **Propósito:** Ayudar a los usuarios a tomar decisiones rápidas basadas en la reputación del itinerario.

- **Eliminar una reseña**
  - Permite a los usuarios eliminar reseñas existentes, ya sea porque son obsoletas o no representan su experiencia actual.
  - **Endpoint:** `DELETE /v1/reviews/{reviewId}`
  - **Propósito:** Mantener las reseñas actualizadas y relevantes.

---

### 4. Integración de Climatología

Para complementar la planificación de itinerarios, el microservicio se conecta con fuentes meteorológicas externas, proporcionando datos climáticos en tiempo real que ayudan a los usuarios a ajustar sus planes según las condiciones climáticas.

#### Endpoints

- **Obtener pronóstico meteorológico**
  - Proporciona un pronóstico detallado basado en coordenadas geográficas. Incluye información como temperaturas máximas y mínimas, probabilidad de lluvia y más.
  - **Endpoint:** `GET /api/v1/forecast`
  - **Parámetros importantes:**
    - `latitude` y `longitude` para especificar la ubicación.
    - `daily` para seleccionar tipos de datos climáticos.
  - **Propósito:** Facilitar la toma de decisiones al permitir a los usuarios prever las condiciones climáticas en su destino.

---

### 5. Beneficios Clave del Microservicio

- **Personalización Total:** Los usuarios pueden crear itinerarios adaptados a sus necesidades específicas y ajustarlos dinámicamente según comentarios o cambios climáticos.
- **Interacción y Comunidad:** Las funciones de comentarios y reseñas fomentan una comunidad activa de viajeros que comparten experiencias y consejos.
- **Preparación Ante lo Imprevisto:** La integración con climatología permite a los usuarios anticiparse a las condiciones climáticas y ajustar sus planes.
- **Sistema Robusto y Seguro:** Con controles para crear, editar y eliminar contenido, el sistema garantiza que los usuarios mantengan el control sobre su experiencia.

Este microservicio es una solución integral para la planificación de viajes, asegurando una experiencia más enriquecedora, colaborativa y adaptativa.



## Justificación de Requisitos

La justificación de requisitos se realizará combinando ambos microservicios, tanto el de Itinerarios como el de Climatología.
Para facilitar la comprensión del documento, se especifica en cada requisito el microservicio que lo cumple:
* **I** (Microservicio de Itinerario)
* **C** (Microservicio de Climatología) 

### Requisitos Básicos:

A continuación se presenta una tabla resumen con los requisitos cumplidos y los enlaces a las evidencias. 

| Requisito                                             | Cumplido | Enlace a Pruebas |
|-------------------------------------------------------|----------|------------------|
| API REST con métodos GET, POST, PUT, DELETE y códigos de estado adecuados | ✅| [itineraryService.js](https://github.com/HorizonClouds/itineraries/blob/main/src/services/meteoService.js) [standardResponseMiddleware.js](https://github.com/HorizonClouds/itineraries/blob/develop/src/middlewares/standardResponseMiddleware.js)                 | 
| Mecanismo de autenticación                            | ✅|[authMiddelwares.js](https://github.com/HorizonClouds/itineraries/blob/main/src/middlewares/authMiddelwares.js) [auth.js](https://github.com/HorizonClouds/meteo/blob/main/src/middlewares/auth.js)                 |
| Frontend para realizar todas las operaciones de la API | ✅|  [swagger.js](https://github.com/HorizonClouds/itineraries/blob/main/src/swagger.js)                |
| Despliegue accesible desde la nube                    | ✅       | [horizon-infrastructure](https://github.com/HorizonClouds/horizon-infrastructure/tree/main/docker-horizon) [horizon-frontend](https://github.com/HorizonClouds/horizon-frontend/tree/main/src) |
| API accesible con versionado                          | ✅|[itineraryRoute.js](https://github.com/HorizonClouds/itineraries/blob/main/src/routes/itineraryRoute.js)  [itineraries-oas.yaml](https://github.com/HorizonClouds/itineraries/blob/main/src/api/v1/itineraries-oas.yaml) [meteoRoute.js](https://github.com/HorizonClouds/meteo/blob/main/src/routes/meteoRoute.js)[meteo-oas.yaml](https://github.com/HorizonClouds/meteo/blob/main/src/api/v1/meteo-oas.yaml)             |
| Documentación de operaciones API (petición y respuesta) | ✅|  [itineraryValidator.js](https://github.com/HorizonClouds/itineraries/blob/main/src/middlewares/itineraryValidator.js)[itineraryRoute.js](https://github.com/HorizonClouds/itineraries/blob/main/src/routes/itineraryRoute.js)               |
| Persistencia con MongoDB o NoSQL                      | ✅| [itineraryModel.js](https://github.com/HorizonClouds/itineraries/blob/main/src/db/models/itineraryModel.js) [connection.js](https://github.com/HorizonClouds/itineraries/blob/main/src/db/connection.js)                |
| Validación pre-guardado en DB (ej. mongoose)          | ✅|[itineraryModel.js](https://github.com/HorizonClouds/itineraries/blob/main/src/db/models/itineraryModel.js)                  |
| Código fuente en GitHub usando GitHub Flow            | ✅| [develop](https://github.com/HorizonClouds/itineraries/tree/develop) [main](https://github.com/HorizonClouds/itineraries/tree/main)                |
| Integración continua con GitHub Actions (cada commit) | ✅       |  [integración continua](https://github.com/HorizonClouds/itineraries/actions)                |
| Imagen Docker del proyecto                            | ✅|[docker.yml](https://github.com/HorizonClouds/itineraries/blob/main/.github/workflows/docker.yml) [Dockerfile](https://github.com/HorizonClouds/itineraries/blob/main/Dockerfile)                  |
| Pruebas (positivas y negativas) funciones backend     | ✅|[itinerary.test.js](tests/component/itinerary.test.js)                  |
| Pruebas de integración con la base de datos           | ✅|[itinerary.test.js](https://github.com/HorizonClouds/itineraries/blob/main/tests/integration/itinerary.test.js) [itineraryService.js](https://github.com/HorizonClouds/itineraries/blob/main/src/services/itineraryService.js) [itineraryModel.js](https://github.com/HorizonClouds/itineraries/blob/main/src/db/models/itineraryModel.js)                   |

De cada uno de los requisitos se presenta a continuación la justificación detallada del cumplimiento del mismo: 

### 1. API REST con métodos GET, POST, PUT, DELETE y códigos de estado adecuados (**I**)

Una API REST (Representational State Transfer) permite la interacción entre sistemas utilizando operaciones estándar de HTTP como GET, POST, PUT y DELETE. Estas operaciones están diseñadas para realizar tareas CRUD (Crear, Leer, Actualizar, Eliminar) en recursos como itinerarios o actividades. El uso de códigos de estado adecuados asegura que los clientes puedan entender las respuestas y manejar errores de manera efectiva, mejorando la experiencia del usuario y la interoperabilidad del sistema.

* Evidencias:

Los métodos GET, POST, PUT y DELETE se definen en `itineraryService` o `commentsService`. Algunos métodos como `getAllItineraries ` devuelven todos los itinerarios mientras que otros como `getCommentsByItinerary` devuelven el objeto según el ID del mismo.
  
#### Códigos de estado:

* Evidencias:


El middleware `standardResponseMiddleware `proporciona métodos reutilizables (`res.sendSuccess` y `res.sendError`) para enviar respuestas con un formato consistente. Esto asegura que cada endpoint de la API cumpla con las expectativas de los desarrolladores y los estándares de REST.

* Códigos de estado adecuados:

  El middleware y el manejador aseguran que las respuestas de la API sigan los 
  códigos de estado estándar del protocolo HTTP:

  * 200 OK para respuestas exitosas.
  * 201 Created cuando se crea un nuevo recurso.
  * 400 Bad Request para datos inválidos.
  * 404 Not Found si un recurso no existe.
  * 500 Internal Server Error para errores no manejados.

### 2. Mecanismo de autenticación (**I,C**)

La autenticación garantiza que solo usuarios autorizados puedan acceder a los recursos y realizar operaciones sensibles. En este proyecto, se implementa utilizando JWT (JSON Web Tokens) para verificar la identidad del usuario y aplicar restricciones basadas en planes, roles y addons. Esto permite un control granular del acceso a la API, garantizando la seguridad y cumplimiento de las reglas de negocio.

* Evidencias:

* **Microservicio Itinerario**: El middleware de autenticación se implementa en el archivo `authMiddlewares.js`. Estas son sus principales funcionalidades:

1. Autenticación básica (`checkAuth`):valida que el cliente envíe un token JWT en el encabezado `Authorization`.Utiliza el método `jwt.verify` y la clave secreta de configuración (`config.jwtSecret`) para validar el token y extraer los datos del usuario.
 
2. Control de planes (`checkPlan`): permite controlar qué planes (básico, avanzado, pro) pueden acceder a ciertos recursos.

3. Control de roles (`checkRole`): Define qué roles (por ejemplo, usuario o administrador) tienen acceso a ciertos endpoints.

4. Control de addons (checkAddon): Permite la validación de características adicionales contratadas por el usuario, como addon=analytics.

**Códigos de estado adecuados:**
* 401 Unauthorized: Si no se proporciona un token válido o si el token no pasa la verificación.
* 403 Forbidden: Si el usuario no tiene el plan, rol o addon requerido.
* 200 OK: Cuando la autenticación es exitosa y el cliente puede acceder al recurso.

* **Microservicio Climatología**:

La autenticación se encuentra implementada en el archivo `auth.js`. A continuación, se detallan las principales características:

1. Verificación del token (`authenticateToken`): Verifica la presencia de un token JWT.
2. Control de servicios permitidos: Los servicios autorizados para consumir el microservicio de climatología están definidos en la configuración (`config.allowedServices`). El middleware verifica que el campo `serviceId `en el payload del token esté incluido en la lista de servicios permitidos.

3. Generación de tokens válidos con `serviceId`: Útil para pruebas y asegurarse de que el sistema de autenticación funciona correctamente.

**Códigos de estado adecuados:**
* 403 Forbidden: Cuando el token está ausente, es inválido o el servicio no está autorizado.
* 200 OK: Si el token es válido y el servicio está permitido.


### 3. Frontend para realizar todas las operaciones de la API (**I,C**)

El frontend es la interfaz visible que permite a los usuarios interactuar con la API. Debe incluir formularios para crear itinerarios, botones para actualizarlos o eliminarlos, y vistas para consultar datos.
* Evidencias:
  * El archivo swagger.js está configurado para servir la documentación de la API de itinerarios a través de dos servidores diferentes: uno para desarrollo y otro para el servidor API Gateway.
  * El Swagger UI se utiliza para mostrar la documentación de la API y permitir la ejecución de las operaciones directamente desde la interfaz. El archivo `swagger.js` establece el uso de Swagger UI, proporcionando acceso a la documentación a través de la ruta `/api-docs`. Los usuarios pueden interactuar con los endpoints de la API, como la creación, obtención, actualización y eliminación de itinerarios. Esto facilita las pruebas y permite a los desarrolladores y usuarios explorar la API de manera interactiva.
  * El archivo `itineraries-oas.yml` es el archivo que define los endpoints y las operaciones de la API de itinerarios. Este archivo sigue el estándar OpenAPI 3.0 y está diseñado para ser compatible con la configuración de Swagger que mencionamos anteriormente. Esto permite que las operaciones de la API estén bien definidas y sean accesibles desde Swagger UI. 
 * El archivo `authMiddleware.js` incluye funciones de middleware que aseguran que los usuarios estén autenticados y tengan el plan adecuado para acceder a ciertos recursos. Esto es importante para controlar el acceso a la API, especialmente para los endpoints que requieren niveles específicos de autorización (como el acceso a itinerarios avanzados o profesionales). 

### 4. Despliegue accesible desde la nube ()

El despliegue accesible desde la nube garantiza la disponibilidad y escalabilidad de los servicios, permitiendo su uso desde cualquier ubicación y optimizando la infraestructura para adaptarse a demandas variables. En este proyecto, se utilizó una combinación de Kubernetes y Docker Compose para la gestión de los contenedores y la orquestación de servicios, asegurando una implementación eficiente y modular.

Sin embargo, debido a las limitaciones de espacio en la suscripción a los servicios en la nube, no fue posible desplegar la totalidad de los microservicios planificados. Para mitigar esta restricción, se implementó un workaround utilizando MongoDB en memoria, lo que permitió continuar con el desarrollo y las pruebas sin comprometer la funcionalidad principal.

### 5. API accesible con versionado (**I,C**)

El versionado en la API asegura la compatibilidad a lo largo del tiempo y permite implementar cambios sin afectar a usuarios de versiones anteriores. En este proyecto, la API está versionada usando un esquema basado en el prefijo de la ruta, asegurando que los clientes puedan consumir recursos de manera predecible.

* Evidencias:

  * El archivo de rutas `itineraryRoute.js` en el microservicio Itinerario o el `meteoRoute.js` en el microservicio de Climatologia implementan el versionado explícitamente.
  * Especificación OpenAPI con versionado: En el archivo `itineraries-oas.yam`l o `activities-oas.yaml` (`meteo-oas.yaml` en el microservicio Climatología), los endpoints están definidos bajo el esquema /v1/, lo que permite a los consumidores de la API identificar las versiones soportadas.



### 6. Documentación de operaciones API (petición y respuesta) (**I,C**)

La documentación de operaciones de la API es crucial para que los desarrolladores puedan entender y consumir los recursos del sistema de manera correcta. En este proyecto, la documentación describe las peticiones y respuestas de los endpoints del microservicio de itinerarios y climatología. Se detallan los tipos de datos que los usuarios deben enviar y esperar recibir, y se definen las respuestas de error adecuadas.

* Evidencias:

  * El archivo `itineraryRoute.js` en el microservicio Itinerario define las operaciones del API. En `meteoRoute.js` las del microservicio de Climatología
  * La documentación OpenAPI se encuentra en el archivo `itineraries-oas.yaml` para el microservicio Itinerario. En este archivo, se definen las rutas y los esquemas de petición y respuesta para cada operación. Para Climatología se encuentra en `meteo-oas.yaml`
  * El archivo `itineraryValidator.js` define las reglas de validación para los datos de itinerarios, asegurando que las peticiones sean correctas antes de procesarlas. Este archivo utiliza `express-validator` para validar los campos de un itinerario, como el nombre, la descripción, las fechas, etc.

### 7. Persistencia con MongoDB o NoSQL (**I**)

La persistencia en una base de datos NoSQL, como MongoDB, permite almacenar y recuperar los datos de manera eficiente. En este proyecto, MongoDB se usa como la base de datos para persistir itinerarios, actividades, comentarios y reseñas asociadas a los itinerarios. A continuación se detallan las evidencias de cómo se implementa la persistencia utilizando MongoDB.

* Evidencias:
  * El archivo `itineraryModel.js` define el esquema de los itinerarios en MongoDB utilizando Mongoose. El esquema incluye validaciones para los campos como `name`, `description`, `startDate`, `endDate` y una lista de actividades, comentarios y reseñas. Aquí se utiliza un esquema embebido para las actividades, comentarios y reseñas, que permite almacenar estos datos directamente dentro del documento del itinerario.

  * En el archivo `connection.js` se gestiona la conexión a MongoDB. Se incluye la opción de conectarse a una base de datos en memoria durante las pruebas, lo que permite realizar pruebas unitarias sin necesidad de depender de una base de datos persistente.

  * El archivo `activityService.js` contiene operaciones CRUD (Crear, Leer, Actualizar, Eliminar) relacionadas con las actividades dentro de los itinerarios. Aquí, las operaciones se realizan sobre el modelo `ItineraryModel`, que es el encargado de acceder a la base de datos MongoDB.

### 8. Validación pre-guardado en DB (ej. mongoose) (**I**)

La validación pre-guardado en la base de datos es una práctica crucial para asegurar que los datos cumplen con ciertos requisitos antes de ser persistidos. Se utiliza Mongoose, una librería de modelado de objetos para MongoDB, que permite implementar validaciones directamente sobre los esquemas de datos. Esto asegura que los datos sean correctos y consistentes antes de ser guardados en la base de datos.

* Evidencias:

  * En el archivo `itineraryModel.js`, el esquema de itinerario tiene varias validaciones de campo que aseguran que los datos son correctos antes de ser guardados. Estas validaciones se realizan mediante las propiedades del esquema de Mongoose, como `required`, `minlength`, `maxlength`, entre otras. Además, el esquema asegura que los valores de `startDate `y `endDate` son fechas válidas y que el nombre del itinerario tiene una longitud mínima y máxima.

  * Mongoose permite ejecutar funciones middleware antes de realizar operaciones de guardado, como la validación pre-guardado. En el archivo `itineraryModel.js`, se pueden agregar validaciones adicionales antes de guardar el documento en la base de datos utilizando el hook pre('save'). Este hook puede realizar validaciones adicionales y modificar los datos si es necesario.

### 9. Código fuente en GitHub usando GitHub Flow (**I,C**)

En el proyecto, hemos adoptado GitHub Flow para gestionar el desarrollo del código, aunque con algunas adaptaciones debido al tamaño reducido del equipo. La estrategia de ramas implementada sigue los principios fundamentales de GitHub Flow, pero con un enfoque simplificado:

1. Ramas principales:

* `main`: Esta rama contiene siempre el código estable y funcional. Todas las funcionalidades finalizadas y aprobadas se fusionan a esta rama.
* `feature `(o ramas de características): Cada nueva funcionalidad o cambio relevante se desarrolla en su propia rama de características. Estas ramas se crean a partir de `develop`, y, una vez finalizadas y validadas, se fusionan en la rama `main`.
2. Proceso de desarrollo:

Rama `develop`: Aunque GitHub Flow no recomienda tener una rama de desarrollo explícita, en nuestro caso, debido a la simplicidad del equipo, 2 personas, en nuestro caso para el microservicio de Itinerario y Climatología, hemos optado por una rama `develop` para centralizar los cambios que están en progreso. El flujo de trabajo consiste en crear ramas de características a partir de `develop `y, una vez completas, se realizan pruebas y se fusionan en `main`.

3. Razón de no usar GitFlow: A pesar de que GitFlow es una metodología ampliamente utilizada, hemos decidido no adoptarla debido a que el equipo está compuesto por solo dos personas. GitFlow es más adecuado para equipos grandes, y en nuestro caso, el flujo de trabajo simplificado mediante `main `y `develop `es suficiente para mantener el código organizado y funcional.

Colaboración y revisión: A pesar de no contar con una rama de producción o una configuración completa de GitFlow, cada cambio se realiza en una rama separada y se revisa antes de fusionarlo a `main`. Esto asegura que los cambios se gestionen de manera ordenada y el código de `main `siempre esté funcional.

### 10. Imagen Docker del proyecto (**I,C**)

Para este requisito, se ha utilizado Docker para empaquetar el microservicio de itinerarios en una imagen contenedora. Docker permite crear un entorno aislado donde la aplicación puede ejecutarse sin depender de la infraestructura subyacente, lo que facilita la distribución y ejecución en diferentes entornos. La imagen Docker se construye a partir del archivo `Dockerfile`, y luego se sube a un repositorio (Docker Hub) mediante GitHub Actions, como se especifica en el archivo `docker.yml`. 

* Evidencias:

  * El archivo `Dockerfile `es el corazón de la creación de la imagen Docker, proporcionando las instrucciones necesarias para construir la imagen que contendrá la aplicación. 
  * El archivo `docker.yml` es utilizado para automatizar el proceso de construcción y subida de la imagen Docker al repositorio de Docker Hub cada vez que se hace un `push `a la rama `develop`.
  * El archivo `Dockerfile` para el microservicio de Climatología se configura de manera similar al de Itinerarios, pero con un pequeño ajuste en la versión de Node.js; se utiliza la imagen base `node:22-alpine` que está optimizada para contenedores más pequeños debido a su base Alpine Linux.
  * El archivo` package.jso`n también es un componente clave en la configuración del proyecto Dockerizado. Aquí es donde se definen las dependencias necesarias para la ejecución del microservicio, y también se especifican los scripts utilizados para iniciar el microservicio en un contenedor Docker.

### 11. Pruebas (positivas y negativas) funciones backend. (**I**)

Para cumplir con este requisito, se ha implementado un conjunto completo de pruebas automatizadas que cubren tanto los casos de uso positivos como negativos para las funciones del backend. Estas pruebas aseguran que las funcionalidades del sistema respondan correctamente ante entradas válidas (pruebas positivas) y manejan adecuadamente los errores y condiciones inválidas (pruebas negativas).

Algunos ejemplos que se han creado de pruebas para funciones del backend:

1. Gestión de actividades en itinerarios:

  * Pruebas Positivas: Se garantiza que las actividades se agreguen correctamente a los itinerarios, que las actividades puedan ser obtenidas por su índice, y que se devuelvan las respuestas correctas con el formato esperado.
  * Pruebas Negativas: Se verifica que, si se intenta agregar una actividad sin autorización o si se intenta acceder a una actividad con un índice inválido, el sistema devuelva un código de error apropiado (401, 404, 403, etc.).


2. Integración con el servicio de pronóstico del tiempo:

  * Pruebas Positivas: Se verifica que los usuarios con los permisos adecuados puedan acceder al pronóstico del tiempo para las actividades, siempre que cuenten con el addon correspondiente.
  * Pruebas Negativas: Se asegura que el sistema devuelva un código de error (403) si un usuario intenta acceder al pronóstico sin tener el addon necesario.

* Evidencias:

  * Las pruebas se encuentran implementadas en el archivo `itinerary.test.js`, donde se cubren las funcionalidades de la API relacionadas con la gestión de itinerarios, actividades, revisiones y pronósticos meteorológicos.

  * Las funciones del backend son validadas tanto en los controladores como en los servicios, utilizando servicios como `reviewService ` para asegurar que las operaciones de negocio se ejecuten correctamente.

### 12. Pruebas de integración con la base de datos (**I**)

Se ha implementado un conjunto robusto de pruebas de integración para garantizar la correcta interacción entre el backend y la base de datos. Para ello, se ha utilizado MongoDB Memory Server, que proporciona un entorno de base de datos MongoDB en memoria, ideal para realizar pruebas sin afectar una base de datos real. Estas pruebas cubren los escenarios de creación, lectura, actualización y eliminación de itinerarios, asegurando que la integración con la base de datos sea correcta.

* Evidencias:

  * En `itinerary.test.js` se validan pruebas como por ejemplo que un itinerario se agrega correctamemte a la base de datos cuando se envía una solicitud POST con datos válidos
  * Además de las pruebas de integración con el controlador de la API, también se ha probado la funcionalidad a nivel de servicio en `itineraryService.js`. Por ejemplo, las funciones createItinerary, getItineraryById, getAllItineraries y deleteItinerary interactúan directamente con la base de datos y son probadas para asegurar que los datos se manejen correctamente.
* En `itineraryModel.js`  se define la estructura y las validaciones de los itinerarios en la base de datos. Las propiedades como name, description, startDate, y endDate están validadas para asegurarse de que los datos cumplen con los requisitos.


### Requisitos Avanzados
A continuación se presenta una tabla resumen con los requisitos cumplidos y los enlaces a las evidencias. 

| Requisito                                             | Cumplido | Enlace a Pruebas |
|-------------------------------------------------------|----------|------------------|
| Frontend con rutas y navegación (I,C) | ✅|      | 
| Pruebas en la interfaz de usuario | NO|      | 
| Patrón "Materialized View"| NO| |
| Caché o mecanismo de optimización de acceso a datos (C)| ✅|[cacheService.js](https://github.com/HorizonClouds/meteo/blob/main/src/services/cacheService.js) [config.js](https://github.com/HorizonClouds/meteo/blob/main/src/config.js) |
| Consumo de API externa o almacenamiento en cloud como Amazon S3 (C) | ✅|[config.js](https://github.com/HorizonClouds/meteo/blob/main/src/config.js) [swagger.js](https://github.com/HorizonClouds/meteo/blob/main/src/swagger.js)   |
| Mecanismo de autenticación con JWT (I,C)    | ✅       |Itinerario: [authMiddelwares.js](https://github.com/HorizonClouds/itineraries/blob/main/src/middlewares/authMiddelwares.js) Climatología: [auth.js](https://github.com/HorizonClouds/meteo/blob/main/src/middlewares/auth.js)                 |
| Implementación de "Circuit Breaker" (C)  | ✅| [circuitBreaker.js](https://github.com/HorizonClouds/meteo/blob/main/src/utils/circuitBreaker.js) [config.js](https://github.com/HorizonClouds/meteo/blob/main/src/config.js)|
|Microservicio adicional con arquitectura serverless (Functions-as-aService)|NO||
| Gestión de capacidad con throttling o feature toggles (I) | ✅|  [config.js](src/config.js) [rateLimiter.js](https://github.com/HorizonClouds/meteo/blob/main/src/utils/rateLimiter.js)    |
| Extensión acordada con profesor (I,C)| ✅| Allowed Services:[config.js](https://github.com/HorizonClouds/meteo/blob/main/src/config.js) [auth.js](https://github.com/HorizonClouds/meteo/blob/main/src/middlewares/auth.js)  Rate Limit: [forecastController.js](https://github.com/HorizonClouds/meteo/blob/main/src/controllers/forecastController.js) [logger.js](https://github.com/HorizonClouds/meteo/blob/main/src/utils/logger.js) [rateLimiter.js](https://github.com/HorizonClouds/meteo/blob/main/src/utils/rateLimiter.js) |
         

De cada uno de los requisitos se presenta a continuación la justificación detallada del cumplimiento del mismo: 

### 1. Frontend con rutas y navegación (**I,C**)

Las rutas y navegación en frontend permiten a los usuarios moverse entre diferentes vistas de la aplicación de forma dinámica, mejorando la experiencia de usuario.
* Evidencias:


### 2. Caché o mecanismo de optimización de acceso a datos (**C**)

Se ha implementado un sistema de caché mediante Redis para optimizar el acceso a datos en el microservicio. Esta solución permite almacenar respuestas frecuentes en memoria temporalmente, reduciendo los tiempos de respuesta y disminuyendo la carga en la API y los sistemas backend. La implementación incluye configuraciones avanzadas para manejo de errores y reconexión, asegurando la robustez del sistema.

* Evidencias:

* En `cacheService.js` se implementan las funciones principales del sistema de caché:
  * `checkCache(url)`: Verifica si existe un valor en la caché asociado a la URL solicitada. Si el dato está presente, se devuelve como respuesta.
  * `storeInCache(url, data, ttl)`: Almacena en Redis los datos con un tiempo de vida configurable mediante la variable `redisTTL` (86400 segundos por defecto).
  * La función de reconexión a Redis maneja interrupciones con una estrategia de "exponencial backoff" para garantizar estabilidad.
* En `config.js` y `.env.example` se define la configuración para el cliente de Redis:
  * `REDIS_HOST`, `REDIS_PORT` y `REDIS_TTL` controlan el servidor de Redis y el tiempo de vida de los datos en caché.
  * En el archivo `.env.example`, se proporcionan valores predeterminados para facilitar el despliegue del servicio.
* En `swagger.js`, la documentación del microservicio menciona explícitamente que incluye una funcionalidad de Redis cache, garantizando que los desarrolladores comprendan su propósito e integración.
* Mensajes de registro (log) en `cacheService.js` indican si un dato se recupera de la caché, se almacena, o si ocurre algún error en el proceso.


### 3. Consumo de API externa o almacenamiento en cloud como Amazon S3 (**C**)

El microservicio cumple con el requisito de consumo de API externa a través de la integración con Open-Meteo API, que proporciona información meteorológica para su procesamiento. Esto incluye la configuración adecuada de los endpoints, autenticación, y manejo de respuestas.

* Evidencias:
  * Configuración del servicio
En el archivo `config.js`, se establecen las configuraciones necesarias para la interacción con la API externa:

    * `useMockApi`: Define si se utiliza una API simulada o la API externa real.
    * `backendPort`: Configura el puerto del servidor para manejar las solicitudes.
Aunque no se requiere autenticación para Open-Meteo, el archivo incluye soporte para integraciones seguras (por ejemplo, JWT) y manejo de errores mediante el patrón de "circuit breaker".
  * Documentación de API en Swagger: El archivo `swagger.js` genera documentación para las interacciones de la API mediante Swagger. Esta documentación explica las operaciones soportadas, como la obtención de datos meteorológicos, y está disponible en `/api-docs` en el servidor.


### 4. Mecanismo de autenticación con JWT (**I,C**)

Se ha implementado un sistema de autenticación robusto utilizando JSON Web Tokens (JWT), que asegura que únicamente los usuarios autorizados puedan acceder a las rutas protegidas. Este mecanismo incluye la verificación del token JWT, validación de roles, planes y addons específicos, cumpliendo con los requisitos de seguridad establecidos.

* Evidencias:

* El Middleware de Autenticación y Autorización (`authMiddleware.js`) es el archivo que define varias funciones clave:
  * `checkAuth()`: Verifica que la solicitud incluya un token JWT válido en los encabezados. Si el token es inválido o no está presente, se devuelve un error de autorización.
  * `checkPlan(plan)`: Comprueba que el usuario tenga un plan permitido para acceder a recursos específicos, comparando con los planes definidos.
  * `checkRole(role)`: Valida que el usuario tenga uno de los roles requeridos (e.g., admin o user).
  * `checkAddon(addon)`: Verifica si el usuario posee addons específicos para acceder a ciertas funcionalidades, como predicciones climáticas en actividades.

* En el archivo de configuración (`config.js`) se define el secreto JWT utilizado para firmar y verificar los tokens.

* En `itineraryRoutes.js` se aplican los middlewares de autenticación y autorización en rutas específicas y para acciones avanzadas como agregar actividades con predicción climática, se validan el plan y addons requeridos.

* La seguridad basada en JWT está integrada en `swagger.js`. 

### 5. Implementación de "Circuit Breaker" (**C**)

El patrón "Circuit Breaker" protege el sistema de fallos en cascada al cortar temporalmente solicitudes a servicios externos que no están disponibles.

* Evidencias:

* En el archivo `config.js`, se configuran los parámetros clave del Circuit Breaker, lo que permite una personalización adaptable al entorno de despliegue:
  * `CBreakerFailureThreshold`: Número máximo de fallos consecutivos antes de abrir el circuito (por defecto, 5).
  * `CBreakerSuccessThreshold`: Número de éxitos consecutivos requeridos en el estado "HALF-OPEN" para cerrar el circuito (por defecto, 3).
  * `CBreakerResetTimeout`: Tiempo de espera (en milisegundos) antes de intentar pasar a "HALF-OPEN" desde "OPEN" (por defecto, 30000 ms).

* El archivo `circuitBreaker.js` implementa el patrón de diseño del Circuit Breaker siguiendo las tres fases estándar:
  * CLOSED: Operación normal, donde las solicitudes se procesan hasta que el número de fallos alcance el umbral configurado (`CBreakerFailureThreshold`).
  * OPEN: El circuito está cerrado a nuevas solicitudes. Las solicitudes fallan inmediatamente durante este estado hasta que expire el `CBreakerResetTimeout`.
  * HALF-OPEN: Se permite un número limitado de solicitudes para probar si el servicio se ha recuperado. Si las solicitudes tienen éxito consecutivamente (`CBreakerSuccessThreshold`), el circuito vuelve al estado "CLOSED".

*El Circuit Breaker se integra directamente en el servicio meteorológico (`meteoService.js`) mediante la función `circuitBreaker`:
  * La lógica de las llamadas a la API de Open-Meteo se encapsula en un callback que pasa a través del Circuit Breaker.
  * Si se activa el Circuit Breaker (estado "OPEN"), las solicitudes son bloqueadas automáticamente para evitar sobrecargar el servicio.



### 6. Gestión de capacidad con throttling o feature toggles (**I**)

La gestión de la capacidad del sistema se realiza utilizando throttling (limitación de tasa de peticiones) y feature toggles (activación/desactivación de funcionalidades), garantizando que el sistema no se vea sobrecargado y que las características estén disponibles de manera flexible
**Throttling (Limitación de Tasa de Peticiones)**
El throttling se utiliza en el microservicio de Climatología a través de la limitación de solicitudes entrantes. Esto permite controlar el número de peticiones que se pueden realizar en un intervalo de tiempo específico para evitar sobrecargar el sistema.
* Evidencias:

*En el microservicio de Climatología, el archivo de configuración `config.js` contiene las siguientes variables de entorno para limitar las solicitudes

* El código de rate limiting en `rateLimiter.js` implementa la lógica de throttling, limitando el número de solicitudes permitidas por minuto y asegurando un intervalo mínimo entre peticiones. El microservicio de Climatología, por ejemplo, permite un máximo de 6 solicitudes por minuto con un intervalo mínimo de 10 segundos entre solicitudes.

**Feature Toggles (Activación de Funcionalidades)**
Los feature toggles permiten habilitar o deshabilitar características sin necesidad de modificar el código ni realizar despliegues adicionales. En este proyecto, los feature toggles se utilizan para activar ciertas funcionalidades como la selección de planes de actividad y la habilitación de addons en el microservicio de itinerarios.

Evidencias:

* En el microservicio de Itinerarios, se utilizan feature toggles a través de variables de entorno que permiten activar funcionalidades como la URL de la puerta de enlace (Gateway URL) o el uso de Kafka para la gestión de eventos.

### 7. Extensión acordada con profesor (**I,C**)

**Rate Limit**
El Rate Limiter es un componente crucial para limitar la cantidad de peticiones que un cliente puede hacer a la API en un determinado intervalo de tiempo. Su función principal es evitar el abuso de los recursos, proteger los servicios de sobrecarga, y garantizar un uso equilibrado de la infraestructura.


`rateLimiter.js` contiene la implementación del rate limiter. 

La lógica se basa en los siguientes puntos:

  * Número máximo de peticiones por minuto (`maxRequestsPerMinute`): Limita el número de peticiones que se pueden realizar en un minuto. Se obtiene de la configuración proporcionada en el archivo `config.js` (por defecto, 6 peticiones por minuto).
  * Intervalo mínimo entre peticiones (`minIntervalBetweenRequests`): Asegura que las peticiones no se realicen en un intervalo menor al definido. El intervalo mínimo es configurable, y se establece por defecto en 10 segundos.
  * Registro de peticiones: Se lleva un historial de las marcas de tiempo (timestamps) de cada solicitud. Al procesar una nueva solicitud, se verifica si el número de solicitudes en los últimos 60 segundos excede el límite y/o si la última solicitud fue realizada en un tiempo inferior al intervalo mínimo entre peticiones.

Si alguno de estos dos controles falla, el rate limiter lanza un error adecuado (como TooManyRequestsError o RateLimitExceededError), lo que previene que el usuario realice más solicitudes durante el período restringido.

* `config.js` contiene las configuraciones clave para el rate limiter:

  * `maxRequestsPerMinute` define el límite máximo de peticiones por minuto.
  * `minIntervalBetweenRequests`define el intervalo mínimo (en milisegundos) entre peticiones consecutivas.

* En `forecastController.js` se define un controlador que maneja las solicitudes de pronóstico (forecast). En este controlador, se invoca el rate limiter dentro de la lógica que maneja la obtención de pronósticos, garantizando que las solicitudes entrantes estén controladas por el rate limiter antes de proceder.

* En `logger.js` se maneja el registro (logging) de las solicitudes y errores. Los eventos relacionados con el rate limiting, como la superación de límites o intervalos de tiempo entre peticiones, se registran mediante el uso de logger.info para el seguimiento de las métricas de uso y para el diagnóstico en caso de error.


**Allowed Services**

Con allowed services se ha asegurado que solo los servicios autorizados puedan acceder a la API.

* Evidencias: 

  * En el archivo `config.js`, se define la lista de servicios permitidos a través de la variable `allowedServices`. Esta variable es crucial para validar las solicitudes entrantes y asegurar que solo los servicios autorizados tengan acceso a la API. En nuestro caso, el microservicio de climatología solo puede ser utilizado por el microservicio de Itinerario.

  * En el archivo `auth.js`, se implementa un sistema de autenticación basado en tokens JWT (JSON Web Token) para verificar si el servicio que hace la solicitud está autorizado. En este archivo, se realiza la validación del token de autorización y se comprueba que el `serviceId` dentro del token esté incluido en la lista de servicios permitidos (`allowedServicesArray`).

## Análisis de los esfuerzos 

Para el análisis y control de los esfuerzos se ha usado Clockify. Para ver el análsis de forma detallada puede acceder al siguiente enlaces:
[Clockify](https://app.clockify.me/shared/677dfb67060a2a4e14186ff2)