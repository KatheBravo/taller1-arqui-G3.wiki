# Backend: Delivery, ActionCable WebSockets y API

En Clean Architecture, los mecanismos de entrega (**Delivery Mechanisms**) corresponden a las puertas de entrada por las cuales el mundo exterior interactua con los casos de uso del sistema. En DecisionRoom G3, la entrega se realiza principalmente a traves de **WebSockets con ActionCable** y complementariamente mediante **Endpoints REST**.

---

## 1. Canal de WebSockets (`app/channels/voting_channel.rb`)

ActionCable implementa un protocolo de comunicacion bidireccional sobre WebSockets. El cliente de escritorio mantiene un socket abierto en `ws://127.0.0.1:3000/cable` y se suscribe al identificador `{"channel": "VotingChannel"}`.

### Codigo Fuente Completo del Canal:

```ruby
class VotingChannel < ApplicationCable::Channel
  def subscribed
    stream_from "voting_session"
    stream_from "voting_session_#{params[:poll_id]}" if params[:poll_id].present?

    # Al conectarse, enviar inmediatamente el estado actual de la sesion al cliente
    poll_id = params[:poll_id] || "1"
    repository = Infrastructure::Repositories::RedisVoteRepository.new
    results = repository.get_poll_results(poll_id)

    if results
      transmit({
        event: "session_state",
        data: results
      })
    end
  rescue StandardError => e
    Rails.logger.error("[VotingChannel] Error en subscribed: #{e.message}")
  end

  def unsubscribed
    # Limpieza al desconectarse el socket si fuese necesaria
  end

  # Accion invocada por el cliente Python cuando el usuario vota
  def cast_vote(data)
    poll_id = data["poll_id"] || "1"
    option_id = data["option_id"]
    fingerprint = data["fingerprint"] || "anon_#{SecureRandom.hex(4)}"

    use_case = Core::UseCases::RegisterVote.new

    begin
      result = use_case.execute(
        poll_id: poll_id,
        option_id: option_id,
        voter_fingerprint: fingerprint
      )

      # Confirmacion directa al votante
      transmit({
        event: "vote_accepted",
        message: result[:message],
        data: result[:data]
      })
    rescue Core::Errors::DomainError => e
      transmit({
        event: "vote_error",
        error_type: e.class.name.demodulize,
        message: e.message
      })
    rescue StandardError => e
      transmit({
        event: "vote_error",
        error_type: "SystemError",
        message: "Ocurrio un error interno al procesar el voto: #{e.message}"
      })
    end
  end

  # Accion para solicitar el estado actual
  def request_status(data)
    poll_id = data["poll_id"] || "1"
    repository = Infrastructure::Repositories::RedisVoteRepository.new
    results = repository.get_poll_results(poll_id)

    transmit({
      event: "current_status",
      data: results
    })
  rescue StandardError => e
    Rails.logger.error("[VotingChannel] Error en request_status: #{e.message}")
  end

  # Accion para reiniciar la sesion de votacion
  def reset_poll(data)
    poll_id = data["poll_id"] || "1"
    repository = Infrastructure::Repositories::RedisVoteRepository.new
    updated = repository.reset_poll(poll_id)

    payload = {
      event: "results_updated",
      poll_id: poll_id.to_s,
      totals: updated[:totals],
      percentages: updated[:percentages],
      total_votes: updated[:total_votes],
      timestamp: Time.now.utc.iso8601
    }

    ActionCable.server.broadcast("voting_session", payload)
  end
end
```

### Analisis del Comportamiento del Canal:

1. **`subscribed` (Ciclo de Vida):**
   - El cliente entra al stream `"voting_session"`.
   - Consulta el estado actual en Redis y lo transmite (`transmit`) de forma privada al socket recién conectado (`session_state`). Esto garantiza que una terminal que se una tarde vea los votos existentes de inmediato.
2. **`cast_vote` (Mapeo a Caso de Uso):**
   - Extrae los parametros del JSON recibido.
   - Instancia el caso de uso `Core::UseCases::RegisterVote.new` e invoca `execute`.
   - Si la ejecucion es valida: envia confirmacion privada `vote_accepted` al votante y el caso de uso emite el broadcast general a toda la asamblea.
   - Si se viola una regla (ej. voto doble): captura `Core::Errors::DomainError` y transmite privadamente el evento `vote_error`.
3. **`transmit` vs `broadcast`:**
   - `transmit`: Envia un mensaje unicast unicamente al cliente dueño de ese socket (ej. su confirmacion o error).
   - `broadcast`: Envia un mensaje multicast a todos los clientes suscritos al canal (ej. las barras de porcentaje actualizadas).

---

## 2. Controlador REST de Fallback (`app/controllers/polls_controller.rb`)

Provee acceso HTTP para clientes sin soporte de WebSockets, scripts de monitoreo y pruebas automatizadas:

```ruby
class PollsController < ApplicationController
  # GET /polls o GET /polls/1
  def show
    poll_id = params[:id] || "1"
    use_case = Core::UseCases::GetPollResults.new
    results = use_case.execute(poll_id: poll_id)

    render json: results
  end

  # GET /polls
  def index
    poll_id = "1"
    use_case = Core::UseCases::GetPollResults.new
    results = use_case.execute(poll_id: poll_id)

    render json: results
  end

  # POST /polls/:id/vote
  def vote
    poll_id = params[:id]
    option_id = params[:option_id]
    voter_fingerprint = params[:fingerprint] || request.remote_ip

    use_case = Core::UseCases::RegisterVote.new
    result = use_case.execute(
      poll_id: poll_id,
      option_id: option_id,
      voter_fingerprint: voter_fingerprint
    )

    render json: result
  end

  # POST /polls/:id/reset
  def reset
    poll_id = params[:id]
    repository = Infrastructure::Repositories::RedisVoteRepository.new
    results = repository.reset_poll(poll_id)

    payload = {
      event: "results_updated",
      poll_id: poll_id.to_s,
      totals: results[:totals],
      percentages: results[:percentages],
      total_votes: results[:total_votes],
      timestamp: Time.now.utc.iso8601
    }
    ActionCable.server.broadcast("voting_session", payload)

    render json: { success: true, message: "Votacion reiniciada.", data: payload }
  end
end
```

---

## 3. Enrutamiento y Servidor Web

### 3.1. Rutas (`config/routes.rb`)

```ruby
Rails.application.routes.draw do
  # Endpoint WebSocket de ActionCable
  mount ActionCable.server => "/cable"

  # Healthcheck rapido para Docker y balanceadores
  get "/health", to: proc { [200, { "Content-Type" => "application/json" }, ['{"status":"ok"}']] }

  # API de Votaciones
  resources :polls, only: [:index, :show] do
    post :vote, on: :member
    post :reset, on: :member
  end
end
```

* **Healthcheck `GET /health`:** Responde directamente en un bloque Proc de Rack sin pasar por el ciclo completo de ActionController, entregando una respuesta ultra-rapida en menos de 0.5 ms.
* **Montaje de ActionCable:** Montado directamente en `/cable`.

---

### 3.2. Configuracion de Puma (`config/puma.rb`)

```ruby
max_threads_count = ENV.fetch("RAILS_MAX_THREADS") { 5 }
min_threads_count = ENV.fetch("RAILS_MIN_THREADS") { max_threads_count }
threads min_threads_count, max_threads_count

bind "tcp://0.0.0.0:#{ENV.fetch('PORT') { 3000 }}"
environment ENV.fetch("RAILS_ENV") { "development" }

FileUtils.mkdir_p("tmp/pids")
FileUtils.mkdir_p("tmp/cache")
FileUtils.mkdir_p("log")

File.delete("tmp/pids/server.pid") if File.exist?("tmp/pids/server.pid")

plugin :tmp_restart
```

* **`bind "tcp://0.0.0.0:3000"`:** En entornos Dockerizados es mandatorio enlazar a la direccion `0.0.0.0`. Si se enlazara a `127.0.0.1` (localhost), el servidor solo escucharia peticiones generadas dentro del contenedor, siendo inaccesible desde el host anfitrion.
* **Manejo de Hilos (Threads 5, 5):** Permite procesar de manera concurrente peticiones HTTP y suscripciones WebSocket.

---

### 3.3. Configuracion de Cable (`config/cable.yml`)

```yaml
development:
  adapter: redis
  url: <%= ENV.fetch("REDIS_URL") { "redis://localhost:6379/0" } %>
  channel_prefix: decisionroom_development
```

* ActionCable utiliza el motor pub/sub de Redis para sincronizar mensajes entre multiples instancias de Puma si el backend llegara a escalarse horizontalmente.
