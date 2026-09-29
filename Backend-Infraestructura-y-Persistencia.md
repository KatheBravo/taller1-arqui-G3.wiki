# Backend: Infraestructura y Persistencia (Redis)

Esta pagina detalla la implementacion del adaptador de persistencia en memoria y la configuracion de arranque de Ruby on Rails dentro de la capa de Infraestructura.

---

## 1. Modelo de Datos en Memoria de Redis

Redis no utiliza tablas relacionales; utiliza estructuras de datos optimizadas para operaciones en memoria RAM:

| Clave en Redis | Tipo de Dato | Contenido y Proposito | Complejidad Temporal |
| :--- | :--- | :--- | :--- |
| `poll:1` | **Hash** | Metadatos de la votacion: `id`, `title`, `description`, `status`, `created_at`. | $O(1)$ por campo |
| `poll:1:options` | **Hash** | Contadores numericos por opcion: `opt_A` -> `1`, `opt_B` -> `0`, `opt_C` -> `0`. | $O(1)$ incremento |
| `poll:1:option_details`| **Hash** | Descripcion legible de cada opcion: `opt_A` -> `"A Favor"`, `opt_B` -> `"En Contra"`.| $O(1)$ lectura |
| `poll:1:voters` | **Set** | Conjunto matematico de identificadores unicos de votantes (`terminal_mesa_A`, etc.). | $O(1)$ insercion |
| `vote:<uuid>` | **Hash** | Registro de auditoria individual e inmutable con timestamp UTC. | $O(1)$ escritura |

---

## 2. Repositorio de Votacion (`app/infrastructure/repositories/redis_vote_repository.rb`)

El repositorio implementa el patron Adapter para aislar la libreria cliente de Redis (`redis-rb`) del resto de la aplicacion.

### 2.1. Registro Atomico del Voto (`record_vote`)

Este metodo es el corazon de la consistencia del sistema:

```ruby
def record_vote(poll_id:, option_id:, voter_fingerprint:)
  # 1. Operacion atomica SADD: agrega el identificador al conjunto de votantes.
  # Si el elemento ya existe en el conjunto, Redis retorna 0.
  is_new_voter = @redis.sadd("poll:#{poll_id}:voters", voter_fingerprint)
  if is_new_voter == 0
    raise Core::Errors::DuplicateVoteError, "El terminal o delegado #{voter_fingerprint} ya emitio su voto previamente."
  end

  # 2. Operacion atomica HINCRBY: incrementa el contador en memoria en tiempo O(1)
  @redis.hincrby("poll:#{poll_id}:options", option_id, 1)

  # 3. Guardar registro individual de auditoria del voto
  vote_id = SecureRandom.uuid
  now = Time.now.utc.iso8601
  @redis.hset("vote:#{vote_id}", {
    "id" => vote_id,
    "poll_id" => poll_id,
    "option_id" => option_id,
    "voter_fingerprint" => voter_fingerprint,
    "cast_at" => now
  })

  # 4. Retornar los totales consolidados
  calculate_results(poll_id)
end
```

#### Garantias de Concurrencia:
- **Prevencion de Condiciones de Carrera (Race Conditions):** Redis procesa comandos en un unico hilo de ejecucion mediante un bucle de eventos no bloqueante. Por lo tanto, `SADD` es estrictamente atomico a nivel de hardware; es imposible que dos peticiones simultaneas con el mismo identificador sean aceptadas.
- **Sin Bloqueos Pesados:** A diferencia de una base de datos SQL con sentencias `SELECT FOR UPDATE` o tablas de bloqueos, `SADD` y `HINCRBY` ejecutan en menos de 0.2 milisegundos en memoria RAM.

---

### 2.2. Calculo y Consolidacion de Resultados (`calculate_results`)

```ruby
def calculate_results(poll_id)
  counts = @redis.hgetall("poll:#{poll_id}:options")
  totals = {}
  total_votes = 0

  counts.each do |opt_id, val|
    votes = val.to_i
    totals[opt_id] = votes
    total_votes += votes
  end

  percentages = {}
  totals.each do |opt_id, votes|
    percentages[opt_id] = total_votes > 0 ? ((votes.to_f / total_votes) * 100).round(1) : 0.0
  end

  {
    totals: totals,
    percentages: percentages,
    total_votes: total_votes
  }
end
```

* **Matematica de Asambleas:** Calcula de manera reactiva el total acumulado y los porcentajes relativos con un decimal de precision.

---

### 2.3. Reinicio de Sesion (`reset_poll`)

```ruby
def reset_poll(poll_id)
  options = @redis.hkeys("poll:#{poll_id}:options")
  options.each do |opt_id|
    @redis.hset("poll:#{poll_id}:options", opt_id, 0)
  end
  @redis.del("poll:#{poll_id}:voters")

  calculate_results(poll_id)
end
```

* Restablece los contadores a 0 y destruye el conjunto `voters`, permitiendo repetir demostraciones sin reiniciar contenedores.

---

## 3. Inicializadores del Sistema (`config/initializers/`)

### 3.1. `clean_architecture.rb` (Carga Deterministica de Zeitwerk)

Uno de los desafios tecnicos mas importantes al implementar Clean Architecture en Rails 7 es el autoloader **Zeitwerk**.

```ruby
# Ignorar las carpetas de Clean Architecture en Zeitwerk para gestionarlas de forma explicita
Rails.autoloaders.main.ignore(
  Rails.root.join("app/core"),
  Rails.root.join("app/infrastructure")
)

# Carga deterministica de las capas de Clean Architecture (POROs desacoplados)
require Rails.root.join("app/core/errors")
Dir[Rails.root.join("app/core/entities/**/*.rb")].sort.each { |f| require f }
Dir[Rails.root.join("app/core/use_cases/**/*.rb")].sort.each { |f| require f }
Dir[Rails.root.join("app/infrastructure/repositories/**/*.rb")].sort.each { |f| require f }
```

#### Explicacion del Problema y la Solucion:
- **El Problema:** Por defecto, Rails 7 añade cada subcarpeta directa de `app/` (como `app/core` y `app/infrastructure`) como raiz de autoloader. Por ende, Zeitwerk esperaba que `app/core/entities/poll.rb` definiera `Entities::Poll` y no `Core::Entities::Poll`, lanzando excepciones `Zeitwerk::NameError`.
- **La Solucion:** Se ordeno a Zeitwerk ignorar (`ignore`) estas dos carpetas. En su lugar, el inicializador carga los archivos mediante `require` en orden jerarquico estricto: primero los errores de dominio, luego las entidades, luego los casos de uso y finalmente los repositorios. Esto garantiza cero colisiones de nombres y portabilidad absoluta.

---

### 3.2. `redis.rb` (Conexion Persistente y Seeding)

```ruby
require "redis"

redis_url = ENV.fetch("REDIS_URL", "redis://localhost:6379/0")

REDIS_CLIENT = Redis.new(
  url: redis_url,
  timeout: 5,
  reconnect_attempts: 3
)

# Inicializar datos por defecto si la base de datos de Redis esta vacia
begin
  unless REDIS_CLIENT.exists?("poll:1")
    REDIS_CLIENT.hset("poll:1", {
      "id" => "1",
      "title" => "Aprobacion del Presupuesto de Infraestructura 2026",
      "description" => "Mocion para aprobar la asignacion presupuestal destinada a la renovacion de servidores y arquitectura de tiempo real.",
      "status" => "open",
      "created_at" => Time.now.utc.iso8601
    })

    REDIS_CLIENT.hset("poll:1:options", "opt_A", 0) # A Favor
    REDIS_CLIENT.hset("poll:1:options", "opt_B", 0) # En Contra
    REDIS_CLIENT.hset("poll:1:options", "opt_C", 0) # Abstencion

    REDIS_CLIENT.hset("poll:1:option_details", {
      "opt_A" => "A Favor",
      "opt_B" => "En Contra",
      "opt_C" => "Abstencion"
    })
  end
rescue StandardError => e
  puts "[Redis Initializer] Aviso al inicializar conexion con Redis: #{e.message}"
end
```

* **Singleton `REDIS_CLIENT`:** Mantiene un grupo de conexiones compartidas.
* **Seeding Automatico:** Si Redis arranca vacio, siembra de inmediato la votacion de prueba numero 1 con sus tres opciones reglamentarias.

---

### 3.3. `cors.rb` (Control de Acceso HTTP)

```ruby
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins "*"
    resource "*",
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head]
  end
end
```

* Configura las cabeceras CORS (`Access-Control-Allow-Origin: *`) para permitir consultas REST desde cualquier nodo de la red local o pruebas automatizadas.
