# Wiki Oficial del Proyecto DecisionRoom G3

Bienvenido a la documentacion tecnica y arquitectonica exhaustiva de **DecisionRoom G3**, un sistema distribuido de votacion en asambleas en tiempo real con sincronizacion instantanea, diseñado e implementado bajo el estilo arquitectonico **Clean Architecture** (Arquitectura Limpia / Puertos y Adaptadores).

Esta wiki fue creada para que todos los integrantes del equipo puedan entender a profundidad cada linea de codigo, cada decision de diseño, la estructura de archivos y el flujo de ejecucion del sistema.

---

## 1. Resumen Ejecutivo del Sistema

DecisionRoom G3 resuelve el problema de coordinacion y emision de votos en recintos asamblearios o juntas directivas, donde multiples delegados deben votar desde terminales de escritorio independientes y visualizar resultados consolidados de forma simultanea e instantanea, con garantias matematicas de prevencion de fraude (doble voto).

### Principales Restricciones y Decisiones del Stack

| Componente | Tecnologia | Version | Capa Arquitectonica | Rol y Responsabilidad |
| :--- | :--- | :--- | :--- | :--- |
| **Backend Framework** | Ruby on Rails (API Mode) | 7.1.3 | Delivery / Mecanismo Web | Servidor web HTTP y orquestador ActionCable sin ActiveRecord. |
| **Persistencia** | Redis | 7.0 (Alpine) | Infraestructura / Persistencia | Almacenamiento en memoria ultrarrapido con operaciones atomicas O(1). |
| **Protocolo en Tiempo Real** | WebSockets (ActionCable) | Subprotocolo Rails | Integracion / Comunicacion | Canal duplex bidireccional sobre TCP para transmision push de eventos. |
| **Frontend Desktop** | Python + Eel (HTML/CSS/JS) | Python 3.10+ / Eel 0.16 | Presentacion / Cliente | Aplicacion de escritorio ligera con renderizado local en navegador webview. |
| **Contenedores** | Docker y Docker Compose | Compose 3.8 | Entorno e Infraestructura | Aislamiento y ejecucion reproducible del backend y la base de datos. |

---

## 2. Mapa Arquitectonico de Clean Architecture

El sistema implementa una estricta separacion de capas segun los postulados de Robert C. Martin (Uncle Bob):

```text
+-----------------------------------------------------------------------+
| CAPA EXTERNA: INFRAESTRUCTURA Y MECANISMOS DE ENTREGA                 |
|                                                                       |
|  [Cliente Desktop (Python/Eel)]       [Puma Web Server (0.0.0.0:3000)]|
|                 |                                   |                 |
|                 v                                   v                 |
|      (WebSockets TCP Stream)             (Controladores REST)         |
|                 |                                   |                 |
|                 +-----------------+-----------------+                 |
|                                   v                                   |
|               [ActionCable Channel: VotingChannel]                    |
+-----------------------------------|-----------------------------------+
                                    | Invoca
                                    v
+-----------------------------------------------------------------------+
| CAPA DE APLICACION: CASOS DE USO (Use Cases)                          |
|                                                                       |
|   - Core::UseCases::RegisterVote (Valida reglas, persiste y emite)   |
|   - Core::UseCases::GetPollResults (Consulta y consolida estados)     |
+-----------------------------------|-----------------------------------+
                                    | Utiliza
                                    v
+-----------------------------------------------------------------------+
| CAPA CENTRAL: ENTIDADES DE DOMINIO (Pure Ruby POROs)                  |
|                                                                       |
|   - Core::Entities::Poll    (Entidad de la Sesion de Votacion)        |
|   - Core::Entities::Option  (Entidad de Opcion Seleccionable)         |
|   - Core::Entities::Vote    (Registro Individual de Auditoria)        |
|   - Core::Errors::*         (Jerarquia de Excepciones de Negocio)     |
+-----------------------------------|-----------------------------------+
                                    | Depende de interfaz
                                    v
+-----------------------------------------------------------------------+
| ADAPTADORES: PERSISTENCIA E INFRAESTRUCTURA                           |
|                                                                       |
|   - Infrastructure::Repositories::RedisVoteRepository                 |
|     * Operaciones atomicas: SADD (voters), HINCRBY (options)          |
|     * Clave-valor en memoria con latencia sub-milisegundo            |
+-----------------------------------------------------------------------+
```

---

## 3. Indice Detallado de la Wiki

Para facilitar la lectura y el estudio del proyecto, la documentacion se encuentra dividida en las siguientes paginas tematicas:

1. **[[Arquitectura y Conceptos|Arquitectura-y-Conceptos]]**:
   Explicacion teorica de Clean Architecture, la regla de dependencia, desacoplamiento del framework (por que omitimos ActiveRecord), principios SOLID y matrices de diseño.

2. **[[Contenedores e Infraestructura|Contenedores-e-Infraestructura]]**:
   Desglose exhaustivo de `docker-compose.yml`, `backend/Dockerfile` y archivos de configuracion del entorno containerizado.

3. **[[Dominio y Casos de Uso del Backend|Backend-Dominio-y-Casos-de-Uso]]**:
   Explicacion de las entidades del dominio (`Poll`, `Option`, `Vote`), la jerarquia de excepciones de negocio (`DomainError`) y los casos de uso (`RegisterVote`, `GetPollResults`).

4. **[[Infraestructura y Persistencia del Backend|Backend-Infraestructura-y-Persistencia]]**:
   Analisis del repositorio `RedisVoteRepository`, las operaciones atomicas de Redis (`SADD`, `HINCRBY`), y los inicializadores de Rails (`clean_architecture.rb`, `redis.rb`, `cors.rb`).

5. **[[Delivery, ActionCable y API del Backend|Backend-Delivery-ActionCable-y-Controladores]]**:
   Detalle del canal de WebSockets `VotingChannel`, el controlador REST `PollsController`, la configuracion de Puma `puma.rb` y las rutas `routes.rb`.

6. **[[Arquitectura Desktop y Python|Frontend-Desktop-Arquitectura-y-Python]]**:
   Analisis de la aplicacion de escritorio `frontend_desktop/main.py`, la concurrencia entre `asyncio` y el bucle de Eel, colas `asyncio.Queue` y empaquetado a `.exe`.

7. **[[Interfaz Web (HTML, CSS, JS)|Frontend-Desktop-Interfaz-Web-HTML-CSS-JS]]**:
   Documentacion de los archivos web servidos localmente: `index.html`, la hoja de estilos reactiva `styles.css` y el puente JavaScript `app.js`.

8. **[[Pruebas y Validacion E2E|Suites-de-Pruebas-y-Validacion-E2E]]**:
   Explicacion paso a paso de la suite automatizada `tests/test_e2e_flow.py` (6 escenarios de prueba) y del script de verificacion REST `tests/test_api_endpoints.ps1`.

9. **[[Guia de Despliegue y Demostracion|Guia-de-Despliegue-y-Demostracion]]**:
   Manual practico de ejecucion para Ubuntu y Windows, comandos de inspeccion en vivo con `redis-cli`, guion de presentacion para el docente y resolucion de problemas comunes.

---

## 4. Estado de la Entrega y Verificacion

- **Repositorio Principal:** [KatheBravo/taller1-arqui-G3](https://github.com/KatheBravo/taller1-arqui-G3)
- **TAG Git:** `v1.0.0`
- **Release Oficial:** `Release v1.0.0 - DecisionRoom G3: Sistema de Votacion en Tiempo Real`
- **Cobertura de Requisitos:** 100% verificado contra la rubrica del Taller 1.
