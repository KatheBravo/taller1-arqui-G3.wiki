# Backend: Capa de Dominio y Casos de Uso

En Clean Architecture, el nucleo del sistema se compone de las **Entidades de Dominio** (Enterprise Business Rules) y los **Casos de Uso** (Application Business Rules). Estas capas se encuentran completamente aisladas del framework Rails, de la base de datos y de la red.

---

## 1. Entidades de Dominio (`app/core/entities/`)

Las entidades son clases puras de Ruby (**POROs** - Plain Old Ruby Objects). No heredan de ninguna clase externa ni poseen anotaciones de mapeo relacional.

### 1.1. Entidad `Poll` (`app/core/entities/poll.rb`)
Modela la asamblea o sesion de votacion activa.

```ruby
module Core
  module Entities
    class Poll
      attr_reader :id, :title, :description, :status, :created_at

      def initialize(id:, title:, description:, status: "open", created_at: nil)
        @id = id.to_s
        @title = title.to_s
        @description = description.to_s
        @status = status.to_s
        @created_at = created_at || Time.now.utc.iso8601
      end

      def open?
        @status == "open"
      end

      def closed?
        @status == "closed"
      end

      def to_h
        {
          id: @id,
          title: @title,
          description: @description,
          status: @status,
          created_at: @created_at
        }
      end
    end
  end
end
```

* **Atributos:**
  - `id`: Identificador unico de la votacion (ej: `"1"`).
  - `title`: Titulo de la mocion (ej: `"Aprobacion del Presupuesto de Infraestructura 2026"`).
  - `description`: Descripcion informativa para los delegados.
  - `status`: Estado del proceso (`"open"` o `"closed"`).
  - `created_at`: Marca temporal ISO 8601 UTC.
* **Metodos de Consulta de Negocio:** `open?` y `closed?` encapsulan la logica de estado, evitando comparaciones manuales de strings dispersas por el codigo.

---

### 1.2. Entidad `Option` (`app/core/entities/option.rb`)
Modela cada una de las alternativas seleccionables dentro de una votacion.

```ruby
module Core
  module Entities
    class Option
      attr_reader :id, :poll_id, :text, :current_votes

      def initialize(id:, poll_id:, text:, current_votes: 0)
        @id = id.to_s
        @poll_id = poll_id.to_s
        @text = text.to_s
        @current_votes = current_votes.to_i
      end

      def to_h
        {
          id: @id,
          poll_id: @poll_id,
          text: @text,
          current_votes: @current_votes
        }
      end
    end
  end
end
```

---

### 1.3. Entidad `Vote` (`app/core/entities/vote.rb`)
Modela la constancia individual e inmutable de un voto emitido para fines de auditoria.

```ruby
module Core
  module Entities
    class Vote
      attr_reader :id, :poll_id, :option_id, :voter_fingerprint, :cast_at

      def initialize(id:, poll_id:, option_id:, voter_fingerprint:, cast_at: nil)
        @id = id.to_s
        @poll_id = poll_id.to_s
        @option_id = option_id.to_s
        @voter_fingerprint = voter_fingerprint.to_s
        @cast_at = cast_at || Time.now.utc.iso8601
      end

      def to_h
        {
          id: @id,
          poll_id: @poll_id,
          option_id: @option_id,
          voter_fingerprint: @voter_fingerprint,
          cast_at: @cast_at
        }
      end
    end
  end
end
```

---

## 2. Jerarquia de Errores de Dominio (`app/core/errors.rb`)

En Clean Architecture, los errores de negocio no son excepciones genericas de sistema (como `RuntimeError` o `StandardError`), sino tipos concretos que representan una violacion de invariantes del dominio.

```ruby
module Core
  module Errors
    class DomainError < StandardError; end
    class PollNotFoundError < DomainError; end
    class PollClosedError < DomainError; end
    class InvalidOptionError < DomainError; end
    class DuplicateVoteError < DomainError; end
  end
end
```

### Proposito de cada excepcion:
- **`PollNotFoundError`:** La sesion de votacion solicitada no existe.
- **`PollClosedError`:** La sesion fue finalizada y no acepta nuevos sufragios.
- **`InvalidOptionError`:** El identificador de la opcion votada no pertenece a la mocion actual.
- **`DuplicateVoteError`:** El delegado o terminal ya registro un voto en la sesion actual.

---

## 3. Casos de Uso (`app/core/use_cases/`)

Los casos de uso encapsulan y dirigen los flujos de interaccion del sistema. Reciben entradas de los adaptadores, aplican las reglas de las entidades y coordinan la persistencia y emision de eventos.

### 3.1. Caso de Uso: `RegisterVote` (`app/core/use_cases/register_vote.rb`)

```ruby
module Core
  module UseCases
    class RegisterVote
      def initialize(repository: Infrastructure::Repositories::RedisVoteRepository.new, broadcaster: ActionCable.server)
        @repository = repository
        @broadcaster = broadcaster
      end

      def execute(poll_id:, option_id:, voter_fingerprint:)
        # 1. Regla de Negocio: Validar que la votacion exista
        poll = @repository.find_poll(poll_id)
        unless poll
          raise Core::Errors::PollNotFoundError, "La votacion con ID #{poll_id} no existe."
        end

        # 2. Regla de Negocio: Validar que la sesion siga abierta
        unless poll.open?
          raise Core::Errors::PollClosedError, "La votacion '#{poll.title}' se encuentra cerrada."
        end

        # 3. Regla de Negocio: Validar que la opcion exista
        options = @repository.find_options(poll_id)
        valid_option = options.any? { |opt| opt.id == option_id.to_s }
        unless valid_option
          raise Core::Errors::InvalidOptionError, "La opcion '#{option_id}' no pertenece a esta votacion."
        end

        # 4. Persistir el voto en el repositorio (verificando unicidad atomica en Redis)
        results = @repository.record_vote(
          poll_id: poll_id,
          option_id: option_id,
          voter_fingerprint: voter_fingerprint
        )

        # 5. Broadcast de evento en tiempo real hacia todos los clientes WebSocket
        broadcast_payload = {
          event: "results_updated",
          poll_id: poll_id.to_s,
          totals: results[:totals],
          percentages: results[:percentages],
          total_votes: results[:total_votes],
          timestamp: Time.now.utc.iso8601
        }

        # Transmitir a ActionCable
        @broadcaster.broadcast("voting_session", broadcast_payload)
        @broadcaster.broadcast("voting_session_#{poll_id}", broadcast_payload)

        {
          success: true,
          message: "Voto registrado correctamente.",
          data: broadcast_payload
        }
      end
    end
  end
end
```

#### Flujo Secuencial de `RegisterVote`:
1. **Inyeccion de Dependencias:** El constructor acepta un `@repository` y un `@broadcaster`, desacoplando la implementacion concreta.
2. **Validacion de Existencia:** Comprueba que la votacion exista en la base de datos.
3. **Validacion de Estado:** Comprueba mediante el metodo de la entidad `poll.open?` si la asamblea esta activa.
4. **Validacion de Opciones:** Verifica que la opcion seleccionada (`opt_A`, `opt_B`, etc.) pertenezca a la votacion.
5. **Persistencia Atomica:** Invoca a `repository.record_vote(...)`, que ejecuta las primitivas atomicas en Redis. Si el votante ya participo, el repositorio lanza `Core::Errors::DuplicateVoteError`.
6. **Difusion Push en Tiempo Real:** Realiza un broadcast por ActionCable hacia los flujos `"voting_session"` y `"voting_session_#{poll_id}"`.
7. **Retorno de Resultado:** Retorna un hash estandarizado con el estado de la transaccion.

---

### 3.2. Caso de Uso: `GetPollResults` (`app/core/use_cases/get_poll_results.rb`)

```ruby
module Core
  module UseCases
    class GetPollResults
      def initialize(repository: Infrastructure::Repositories::RedisVoteRepository.new)
        @repository = repository
      end

      def execute(poll_id:)
        poll = @repository.find_poll(poll_id)
        unless poll
          raise Core::Errors::PollNotFoundError, "La votacion con ID #{poll_id} no existe."
        end

        @repository.get_poll_results(poll_id)
      end
    end
  end
end
```

* **Responsabilidad:** Consultar y consolidar la informacion general de la votacion, sus opciones, los votos acumulados y los porcentajes calculados para alimentar a la interfaz grafica al conectarse.
