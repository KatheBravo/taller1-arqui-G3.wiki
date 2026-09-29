# Frontend Desktop: Arquitectura y Cliente Python

Esta pagina describe la arquitectura de la aplicacion de escritorio, implementada en Python utilizando **Eel** para la orquestacion de ventanas y la libreria **websockets** para la comunicacion asincrona con el servidor Rails.

---

## 1. Arquitectura de Hilos y Concurrencia

La aplicacion de escritorio opera bajo un modelo de concurrencia dual para mantener la interfaz grafica completamente fluida y sin bloqueos de red:

```text
               +-------------------------------------------+
               |        PROCESO PYTHON (main.py)           |
               |                                           |
               |  [Hilo Principal: Eel GUI]                |
               |  - Servidor Bottle local (HTTP)           |
               |  - Exposicion @eel.expose                 |
               |  - Renderiza HTML / CSS / JS              |
               |                     |                     |
               |   asyncio.Queue     | call_soon_threadsafe|
               |  (Cola de Envio)    v                     |
               |  +-------------------------------------+  |
               |  | outbound_queue                      |  |
               |  +-------------------------------------+  |
               |                     ^                     |
               |                     |                     |
               |  [Hilo Secundario: asyncio Event Loop]    |
               |  - websockets.connect(WS_BACKEND_URL)     |
               |  - Handshake ActionCable                  |
               |  - Escucha continua de broadcasts         |
               +---------------------|---------------------+
                                     |
                          (TCP persistente / WS)
                                     v
                       [ Backend Rails (0.0.0.0:3000) ]
```

---

## 2. Analisis Detallado de `frontend_desktop/main.py`

### 2.1. Configuracion e Identidad del Nodo

```python
WS_BACKEND_URL = os.getenv("WS_BACKEND_URL", "ws://127.0.0.1:3000/cable")
CLIENT_NODE_ID = os.getenv("CLIENT_NODE_ID") or f"terminal_{uuid.uuid4().hex[:6]}"
CHANNEL_IDENTIFIER = json.dumps({"channel": "VotingChannel"})
```

* **`CLIENT_NODE_ID`:** Cada terminal de votacion tiene una identidad propia (por ejemplo, `"terminal_mesa_A"` o `"terminal_mesa_B"`). Esta identidad viaja en el payload del voto como huella digital (`voter_fingerprint`), permitiendo a Redis validar la regla de unicidad en tiempo $O(1)$.

---

### 2.2. Bucle Asincrono de WebSockets (`websocket_listener`)

El bucle asincrono maneja la conexion bidireccional continua con ActionCable:

```python
async def websocket_listener():
    global active_websocket, outbound_queue
    outbound_queue = asyncio.Queue()

    while True:
        try:
            print(f"[WebSocket] Conectando a {WS_BACKEND_URL}...")
            eel.set_connection_status(False, "Conectando al servidor Rails...")()

            async with websockets.connect(WS_BACKEND_URL) as ws:
                active_websocket = ws
                print("[WebSocket] Conexion TCP establecida. Esperando handshake de ActionCable...")

                # 1. Handshake inicial: recibir mensaje de bienvenida
                welcome_raw = await ws.recv()
                welcome_json = json.loads(welcome_raw)
                print(f"[WebSocket] Mensaje del servidor: {welcome_json.get('type')}")

                # 2. Suscribirse al VotingChannel
                subscribe_msg = {
                    "command": "subscribe",
                    "identifier": CHANNEL_IDENTIFIER
                }
                await ws.send(json.dumps(subscribe_msg))
                print(f"[WebSocket] Suscripcion enviada al canal: {CHANNEL_IDENTIFIER}")

                eel.set_connection_status(True, f"Conectado ({CLIENT_NODE_ID})", CLIENT_NODE_ID)()
                try:
                    eel.set_terminal_id(CLIENT_NODE_ID)()
                except Exception:
                    pass

                # Precargar estado inmediatamente via HTTP para garantizar sincronizacion reactiva
                try:
                    initial_data = fetch_initial_poll_data()
                    if initial_data:
                        eel.update_poll_state(initial_data)()
                except Exception:
                    pass

                # Tarea de envio concurrente de mensajes pendientes
                async def sender_task():
                    while True:
                        payload = await outbound_queue.get()
                        await ws.send(json.dumps(payload))
                        outbound_queue.task_done()

                sender_coro = asyncio.create_task(sender_task())

                # 3. Bucle de lectura de eventos desde Rails
                while True:
                    raw_msg = await ws.recv()
                    data = json.loads(raw_msg)
                    msg_type = data.get("type")

                    if msg_type == "ping":
                        continue

                    if msg_type == "confirm_subscription":
                        print("[WebSocket] Suscripcion confirmada por ActionCable.")
                        continue

                    if "message" in data:
                        message_payload = data["message"]
                        event = message_payload.get("event")

                        print(f"[WebSocket] Evento recibido: {event}")

                        if event in ("session_state", "current_status"):
                            eel.update_poll_state(message_payload.get("data"))()

                        elif event == "results_updated":
                            eel.update_results(message_payload)()

                        elif event == "vote_accepted":
                            eel.on_vote_accepted(message_payload)()

                        elif event == "vote_error":
                            eel.on_vote_error(message_payload.get("message"))()

        except (websockets.exceptions.ConnectionClosed, ConnectionRefusedError, OSError) as e:
            print(f"[WebSocket] Desconectado del servidor: {e}. Reconectando en 3 segundos...")
            eel.set_connection_status(False, "Desconectado (Reintentando en 3s...)")()
            await asyncio.sleep(3)
        except Exception as e:
            print(f"[WebSocket] Error inesperado: {e}. Reintentando...")
            await asyncio.sleep(3)
```

#### Puntos Clave de la Implementacion:
1. **Handshake de ActionCable:** ActionCable requiere recibir primero el mensaje `{"type":"welcome"}` antes de procesar el comando `subscribe`.
2. **Cola de Envio `outbound_queue`:** Los eventos de interfaz originados en JavaScript se ejecutan en el hilo sincrono de Eel. Para enviarlos al WebSocket sin provocar bloqueos, se encolan en una `asyncio.Queue` y son transmitidos por la subtarea `sender_task`.
3. **Mapeo Reactivo a JavaScript:**
   - `session_state` -> actualiza titulo, descripcion y totales.
   - `results_updated` -> actualiza barras de progreso y porcentajes.
   - `vote_accepted` -> bloquea botones y emite confirmacion verde.
   - `vote_error` -> despliega banner rojo de error.
4. **Reconexion Automatica Infinita:** Si el contenedor de Rails o Redis se reinicia, el bucle atrapa `ConnectionClosed` o `ConnectionRefusedError`, actualiza la interfaz al estado rojo de desconexion y reintenta cada 3 segundos hasta recuperar el enlace de forma transparente.

---

### 2.3. Funciones Puente `@eel.expose`

Permiten a la interfaz JavaScript invocar metodos nativos de Python:

```python
@eel.expose
def send_vote(poll_id, option_id):
    """Invocado desde JS cuando el delegado presiona votar."""
    action_payload = {
        "command": "message",
        "identifier": CHANNEL_IDENTIFIER,
        "data": json.dumps({
            "action": "cast_vote",
            "poll_id": str(poll_id),
            "option_id": str(option_id),
            "fingerprint": CLIENT_NODE_ID
        })
    }

    if async_loop and outbound_queue:
        async_loop.call_soon_threadsafe(outbound_queue.put_nowait, action_payload)

@eel.expose
def reset_session(poll_id):
    """Invocado desde JS para reiniciar la votacion."""
    action_payload = {
        "command": "message",
        "identifier": CHANNEL_IDENTIFIER,
        "data": json.dumps({
            "action": "reset_poll",
            "poll_id": str(poll_id)
        })
    }

    if async_loop and outbound_queue:
        async_loop.call_soon_threadsafe(outbound_queue.put_nowait, action_payload)
```

---

### 2.4. Asignacion Determinada de Puertos en Linux / Ubuntu

Para permitir ejecutar dos terminales independientes en la misma maquina sin colision de puertos HTTP locales:

```python
# Asignar puerto diferenciado segun el nodo para permitir multiples instancias simultaneas
if CLIENT_NODE_ID == "terminal_mesa_A":
    preferred_port = 8001
elif CLIENT_NODE_ID == "terminal_mesa_B":
    preferred_port = 8002
else:
    preferred_port = 8000
```

Se configuro `mode=False` en Linux para evitar que Eel intente ejecutar el comando `start` de Windows en terminales bash de Ubuntu, abriendo en su lugar el navegador nativo mediante `webbrowser.open(app_url)`.

---

## 3. Dependencias del Cliente (`requirements.txt`)

```text
eel>=0.16.0
websockets>=12.0
python-dotenv>=1.0.0
pyinstaller>=6.0.0
```

* **`eel`:** Libreria para enlazar aplicaciones GUI web locales con Python.
* **`websockets`:** Cliente de WebSockets asincrono de alto rendimiento.
* **`python-dotenv`:** Carga automatica de variables desde archivos `.env`.
* **`pyinstaller`:** Compilador de scripts Python a binarios ejecutables independientes.

---

## 4. Empaquetado Standalone (`build_executable.bat`)

Permite generar un archivo `.exe` para Windows sin requerir la instalacion de Python en la maquina destino:

```bat
python -m eel main.py web --onefile --noconsole --name "DecisionRoom_G3" --icon=NONE
```

* `--onefile`: Empaqueta todo el runtime de Python, librerias y archivos web en un solo binario ejecutable (`dist/DecisionRoom_G3.exe`).
* `--noconsole`: Oculta la ventana negra de la terminal de comandos para una apariencia nativa de aplicacion de escritorio.
