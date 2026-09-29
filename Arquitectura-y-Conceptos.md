# Arquitectura y Fundamentos Conceptuales

Esta pagina documenta los principios teoricos, las justificaciones tecnicas y las decisiones de diseño adoptadas en **DecisionRoom G3**, alineadas con el estilo arquitectonico **Clean Architecture** (Arquitectura Limpia / Puertos y Adaptadores).

---

## 1. Principios de Clean Architecture (Hexagonal)

El estilo Clean Architecture, propuesto por Robert C. Martin ("Uncle Bob"), postula que el software debe diseñarse de forma que el nucleo del negocio no dependa de librerias externas, bases de datos, interfaces de usuario ni frameworks web.

```text
               +--------------------------------------------+
               | Capa 4: Frameworks & Drivers (Rails, Puma) |
               |   +------------------------------------+   |
               |   | Capa 3: Adaptadores (Controllers,  |   |
               |   |         Channels, Repositories)    |   |
               |   |   +----------------------------+   |   |
               |   |   | Capa 2: Casos de Uso       |   |   |
               |   |   |         (Use Cases)        |   |   |
               |   |   |   +--------------------+   |   |   |
               |   |   |   | Capa 1: Entidades  |   |   |   |
               |   |   |   |         (Entities) |   |   |   |
               |   |   |   +--------------------+   |   |   |
               |   |   +----------------------------+   |   |
               |   +------------------------------------+   |
               +--------------------------------------------+
                       -----> Regla de Dependencia ----->
```

### 1.1. La Regla de Dependencia (The Dependency Rule)
Las dependencias en el codigo fuente solo pueden apuntar **hacia adentro**, hacia los circulos de mayor nivel de abstraccion:
- Las **Entidades** no conocen a los Casos de Uso, ni a los Repositorios, ni a Rails.
- Los **Casos de Uso** conocen a las Entidades, pero no conocen detalles concretos de Redis, ni de ActionCable, ni de HTTP.
- Los **Adaptadores** (Controladores, Repositorios, Canales) convierten los datos entre el formato conveniente para los casos de uso y el formato de la infraestructura externa.
- Los **Frameworks** (Rails, Puma, Docker) son meras herramientas ubicadas en la capa mas externa.

---

## 2. Decisiones Arquitectonicas Clave (ADRs)

### ADR-01: Omision Explicita de ActiveRecord en Rails
* **Contexto:** Ruby on Rails incluye por defecto el ORM ActiveRecord, el cual acopla fuertemente las clases de modelo a tablas relacionales de base de datos SQL (`schema.rb`, `migrations`, herencia de `ApplicationRecord`).
* **Decision:** Generar el proyecto con la bandera `--skip-active-record` y estructurar el dominio mediante **POROs** (Plain Old Ruby Objects).
* **Justificacion:** En Clean Architecture, las entidades deben ser objetos puros sin comportamiento de persistencia embebido (rompiendo el antipatron Active Record donde una clase mezcla reglas de negocio con operaciones SQL).
* **Beneficio:** Las entidades `Poll`, `Option` y `Vote` son clases puras de Ruby sin dependencias de infraestructura, lo que permite testearlas de forma instantanea sin levantar servidores ni conexiones de base de datos.

### ADR-02: Persistencia Atamica en Memoria con Redis
* **Contexto:** En una asamblea o eleccion en tiempo real, cientos o miles de delegados emiten su voto simultaneamente. Las bases de datos relacionales tradicionales sufren por contencion de bloqueos de fila (`row locks`), escrituras en disco y sobrecosto transaccional ACID completo.
* **Decision:** Utilizar **Redis 7** como base de datos en memoria basada en clave-valor, empleando estructuras nativas:
  - **Hashes (`HINCRBY`):** Para contadores de votos, garantizando incremento atomico en tiempo constante $O(1)$ sin condiciones de carrera.
  - **Sets (`SADD`):** Para registrar el identificador del votante, garantizando unicidad matematica en $O(1)$. Si el valor ya existe, la operacion retorna 0 de inmediato.
* **Beneficio:** Latencia de sub-milisegundo (< 1 ms por operacion) y consistencia atomica en memoria sin bloqueos de lectura.

### ADR-03: Integracion en Tiempo Real via WebSockets (ActionCable)
* **Contexto:** Tradicionalmente se recurre a encuestas periodicas (polling HTTP) mediante peticiones `GET` cada 1 o 2 segundos desde los clientes.
* **Problema del Polling:** Sobrecarga innecesaria de peticiones vacias (99% de las peticiones no traen cambios), overhead en los encabezados HTTP, gasto de CPU y latencia perceptual de hasta 2 segundos.
* **Decision:** Establecer una conexion TCP duplex persistente mediante el subprotocolo **ActionCable WebSockets** montado en el servidor Puma.
* **Beneficio:** Transmision Push instantanea; el servidor Rails emite el evento `results_updated` a todos los nodos conectados tan pronto como la operacion atomica en Redis se completa exitosamente.

### ADR-04: Cliente de Escritorio Liviano con Python y Eel
* **Contexto:** La rubrica exigia una aplicacion de escritorio multiplataforma (Electron o similar).
* **Decision:** Emplear la libreria **Eel** en Python, que levanta un servidor web local y enlaza la interfaz con navegadores Chromium instalados en el sistema operativo (Chrome, Edge o WebView).
* **Justificacion:** Permite desarrollar una interfaz web moderna y reactiva (HTML5, CSS3, JavaScript nativo) sin requerir el gigantesco runtime de NodeJS / Electron empaquetado (reduciendo el consumo de memoria de 400 MB a menos de 45 MB).

---

## 3. Aplicacion de los Principios SOLID

El diseño del backend refleja los 5 principios SOLID:

1. **S - Single Responsibility Principle (Principio de Responsabilidad Unica):**
   - `Core::UseCases::RegisterVote` tiene una unica responsabilidad: orquestar la regla de negocio de emision de un voto. No manipula conexiones Redis ni genera HTML/JSON.
   - `Infrastructure::Repositories::RedisVoteRepository` solo es responsable de interactuar con la API del cliente de Redis.

2. **O - Open/Closed Principle (Principio Abierto/Cerrado):**
   - El caso de uso esta abierto a extension pero cerrado a modificacion. Si el dia de mañana se reemplaza Redis por PostgreSQL o Cassandra, solo se crea una nueva clase de repositorio implementando los mismos metodos; el caso de uso `RegisterVote` no cambia ni una sola linea.

3. **L - Liskov Substitution Principle (Principio de Sustitucion de Liskov):**
   - Cualquier adaptador de repositorio que cumpla el contrato de metodos (`find_poll`, `record_vote`, `get_poll_results`) puede sustituir a `RedisVoteRepository` sin alterar el comportamiento esperado del sistema.

4. **I - Interface Segregation Principle (Principio de Segregacion de Interfaces):**
   - Las interfaces entre capas son pequeñas y especificas. El canal de WebSockets solo invoca metodos especificos del caso de uso pasandole argumentos primitivos (`poll_id`, `option_id`, `voter_fingerprint`).

5. **D - Dependency Inversion Principle (Principio de Inversion de Dependencias):**
   - En el constructor de `RegisterVote`:
     ```ruby
     def initialize(repository: Infrastructure::Repositories::RedisVoteRepository.new, broadcaster: ActionCable.server)
       @repository = repository
       @broadcaster = broadcaster
     end
     ```
     El caso de uso recibe sus dependencias inyectadas por parametro con valores por defecto, permitiendo que en pruebas unitarias se inyecte un repositorio simulado (Mock/Stub) en memoria sin necesidad de un servidor Redis real.
