# Suites de Pruebas y Validacion End-to-End

Esta pagina documenta la estrategia de pruebas automatizadas y los scripts desarrollados para validar el flujo completo de DecisionRoom G3 de extremo a extremo (E2E).

---

## 1. Arquitectura de Pruebas Automatizadas

El sistema cuenta con una suite automatizada completa que interactua directamente con los protocolos reales de red (HTTP y WebSockets sobre TCP), verificando la consistencia del servidor Rails, el canal ActionCable y la persistencia atomica en Redis sin simular (mockear) la red.

---

## 2. Suite Principal de Flujo Completo (`tests/test_e2e_flow.py`)

El script `test_e2e_flow.py` ejecuta seis escenarios secuenciales que cubren la totalidad de los requisitos funcionales del sistema.

### 2.1. Escenario 1: Verificacion de Salud HTTP (`/health`)

```python
def test_http_health():
    print("[TEST 1] Verificando salud del servidor Rails (/health)...")
    try:
        with urllib.request.urlopen(f"{BACKEND_HTTP_URL}/health", timeout=5) as response:
            assert response.status == 200
            data = json.loads(response.read().decode("utf-8"))
            assert data.get("status") == "ok"
            print(" -> PASS: Servidor Rails activo y respondiendo 200 OK.")
            return True
    except Exception as e:
        print(f" -> FAIL: No se pudo conectar al backend HTTP: {e}")
        return False
```

* **Objetivo:** Comprobar que Puma y el middleware de Rack estan listos para recibir conexiones en el puerto 3000 antes de proceder a las pruebas de socket.

---

### 2.2. Escenario 2: Handshake y Suscripcion a ActionCable

```python
# Handshake: Mensaje de bienvenida
welcome = json.loads(await ws.recv())
assert welcome.get("type") == "welcome", "Fallo handshake: se esperaba 'welcome'"
print(" -> PASS: Handshake 'welcome' recibido de ActionCable.")

# Suscripcion al canal de votacion
subscribe_cmd = {
    "command": "subscribe",
    "identifier": CHANNEL_ID
}
await ws.send(json.dumps(subscribe_cmd))

# Esperar confirmacion y estado inicial
confirmed = False
initial_state = None
while not (confirmed and initial_state):
    msg = json.loads(await ws.recv())
    if msg.get("type") == "ping":
        continue
    if msg.get("type") == "confirm_subscription":
        confirmed = True
        print(" -> PASS: Suscripcion confirmada a 'VotingChannel'.")
    raw_payload = msg.get("message")
    if isinstance(raw_payload, dict) and raw_payload.get("event") == "session_state":
        initial_state = raw_payload["data"]
        print(f" -> PASS: Estado inicial recibido: '{initial_state['poll']['title']}'")
```

* **Filtro de Pings:** Los mensajes de latido (heartbeat) de ActionCable tienen la estructura `{"type":"ping","message":1727581609}`. El campo `message` es un entero con la marca de tiempo Unix. El script valida `isinstance(raw_payload, dict)` para prevenir errores de tipo al procesar los mensajes.

---

### 2.3. Escenario 3: Emision de Voto Valido (Votante 1)

```python
vote_payload = {
    "command": "message",
    "identifier": CHANNEL_ID,
    "data": json.dumps({
        "action": "cast_vote",
        "poll_id": "1",
        "option_id": "opt_A",
        "fingerprint": test_voter_1
    })
}
await ws.send(json.dumps(vote_payload))
```

* **Validacion Cruzada:** Espera tanto el mensaje unicast de confirmacion directa (`vote_accepted`) como el broadcast publico a toda la asamblea (`results_updated`), garantizando la doble via de comunicacion.

---

### 2.4. Escenario 4: Prueba Negativa de Voto Duplicado

```python
duplicate_payload = {
    "command": "message",
    "identifier": CHANNEL_ID,
    "data": json.dumps({
        "action": "cast_vote",
        "poll_id": "1",
        "option_id": "opt_B",
        "fingerprint": test_voter_1
    })
}
await ws.send(json.dumps(duplicate_payload))
```

* **Objetivo:** Simula un intento de fraude donde el mismo votante (`test_voter_1`) intenta cambiar o emitir un segundo voto para la opcion B.
* **Resultado Esperado:** Redis detecta la existencia previa en el Set `poll:1:voters` y el caso de uso `RegisterVote` emite el evento `vote_error`. La prueba falla si el voto es aceptado.

---

### 2.5. Escenario 5: Concurrencia desde Segundo Terminal

```python
vote_2_payload = {
    "command": "message",
    "identifier": CHANNEL_ID,
    "data": json.dumps({
        "action": "cast_vote",
        "poll_id": "1",
        "option_id": "opt_B",
        "fingerprint": test_voter_2
    })
}
await ws.send(json.dumps(vote_2_payload))
```

* **Objetivo:** Verifica que un segundo nodo con huella distinta (`test_voter_2`) pueda emitir su voto concurrentemente sin interferencia del votante 1.

---

### 2.6. Escenario 6: Reinicio de Votacion (Reset)

```python
reset_cmd = {
    "command": "message",
    "identifier": CHANNEL_ID,
    "data": json.dumps({
        "action": "reset_poll",
        "poll_id": "1"
    })
}
await ws.send(json.dumps(reset_cmd))
```

* **Objetivo:** Valida que la accion de reset limpie los contadores a 0 y permita un nuevo ciclo sin reiniciar los contenedores.

---

## 3. Script de Pruebas REST (`tests/test_api_endpoints.ps1`)

Para entornos Windows o pruebas directas sobre la API HTTP:

```powershell
$baseUrl = "http://127.0.0.1:3000"

# 1. Healthcheck
$res = Invoke-RestMethod -Uri "$baseUrl/health" -Method Get

# 2. Consultar Votacion
$poll = Invoke-RestMethod -Uri "$baseUrl/polls/1" -Method Get

# 3. Emitir Voto
$body = @{ option_id = "opt_A"; fingerprint = "ps_voter_01" } | ConvertTo-Json
$voteRes = Invoke-RestMethod -Uri "$baseUrl/polls/1/vote" -Method Post -Body $body -ContentType "application/json"

# 4. Probar Duplicado (Debe arrojar excepcion HTTP)
Invoke-RestMethod -Uri "$baseUrl/polls/1/vote" -Method Post -Body $body -ContentType "application/json"
```

---

## 4. Como Ejecutar las Pruebas

En la terminal de la maquina virtual (Ubuntu):

```bash
cd ~/Downloads/Expo/taller1-arqui-G3
./frontend_desktop/venv/bin/python3 tests/test_e2e_flow.py
```

### Salida Exitosa Esperada:

```text
================================================================
 DecisionRoom G3: Suite de Pruebas de Flujo End-to-End
================================================================
[TEST 1] Verificando salud del servidor Rails (/health)...
 -> PASS: Servidor Rails activo y respondiendo 200 OK.

[TEST 2] Estableciendo conexion WebSocket y handshake con ActionCable...
 -> PASS: Handshake 'welcome' recibido de ActionCable.
 -> PASS: Suscripcion confirmada a 'VotingChannel'.
 -> PASS: Estado inicial recibido: 'Aprobacion del Presupuesto de Infraestructura 2026'

[TEST 3] Emitiendo voto valido (Votante: voter_test_abc123, Opcion: 'opt_A')...
 -> PASS: Evento 'vote_accepted' confirmado.
 -> PASS: Evento 'results_updated' recibido en tiempo real. Totales: {'opt_A': 1, 'opt_B': 0, 'opt_C': 0}

[TEST 4] Probando validacion de voto duplicado (Votante: voter_test_abc123, Opcion: 'opt_B')...
 -> PASS: Voto duplicado rechazado correctamente por Redis/Dominio: 'El terminal o delegado voter_test_abc123 ya emitio su voto previamente.'

[TEST 5] Emitiendo voto desde segunda terminal independiente (Votante: voter_test_def456, Opcion: 'opt_B')...
 -> PASS: Voto de segunda terminal aceptado exitosamente.

[TEST 6] Solicitando reinicio de la votacion (/reset)...
 -> PASS: Votacion reiniciada a cero correctamente: {'opt_A': 0, 'opt_B': 0, 'opt_C': 0}

================================================================
 RESULTADO FINAL: TODOS LOS CASOS DE PRUEBA PASARON EXITOSAMENTE
================================================================
```
