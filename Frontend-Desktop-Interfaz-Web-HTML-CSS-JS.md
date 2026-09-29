# Frontend Desktop: Interfaz Web (HTML5, CSS3, JavaScript)

Esta pagina documenta la capa de presentacion visual de la terminal de escritorio, construida con tecnologias web nativas servidas localmente a traves del puente de **Eel**.

---

## 1. Estructura Semantica (`web/index.html`)

El archivo `index.html` proporciona una interfaz semantica estructurada en cuatro componentes principales:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DecisionRoom G3 - Terminal de Votacion en Tiempo Real</title>
  <link rel="stylesheet" href="css/styles.css">
  <script type="text/javascript" src="/eel.js"></script>
</head>
<body>
  <div class="app-container">
    
    <!-- 1. Encabezado de la Terminal -->
    <header class="app-header">
      <div>
        <h1>DecisionRoom G3</h1>
        <div class="subtitle">Terminal de Asambleas y Consenso en Tiempo Real</div>
      </div>
      <div class="header-badges">
        <div id="status-badge" class="status-badge">
          <span class="status-dot"></span>
          <span id="status-text">Conectado a Rails / ActionCable</span>
        </div>
        <div class="terminal-badge" id="terminal-badge">Terminal ID: Sincronizando...</div>
      </div>
    </header>

    <!-- 2. Banner de Notificaciones / Errores -->
    <div id="alert-banner" class="alert-banner"></div>

    <!-- 3. Tarjeta de Detalle de la Votacion -->
    <section class="poll-card">
      <div class="poll-header">
        <h2 id="poll-title" class="poll-title">Aprobacion del Presupuesto de Infraestructura 2026</h2>
        <span id="poll-status" class="poll-state-tag">Sesion Abierta</span>
      </div>
      <p id="poll-description" class="poll-description">
        Mocion para aprobar la asignacion presupuestal destinada a la renovacion de servidores y arquitectura de tiempo real.
      </p>
    </section>

    <!-- 4. Seccion de Opciones de Votacion -->
    <section class="options-section">
      <div class="option-row">
        <span class="section-title">Opciones Disponibles</span>
        <span id="total-votes" class="section-title">0 votos emitidos</span>
      </div>

      <!-- Opcion A: A Favor -->
      <div class="option-item">
        <div class="option-row">
          <span class="option-name">A Favor</span>
          <span id="count-opt_A" class="option-metrics">0 votos (0%)</span>
        </div>
        <div class="progress-track">
          <div id="bar-opt_A" class="progress-fill opt_A"></div>
        </div>
        <div>
          <button class="vote-btn" onclick="onVoteClick('opt_A')">Emitir Voto: A Favor</button>
        </div>
      </div>

      <!-- Opcion B: En Contra -->
      <div class="option-item">
        <div class="option-row">
          <span class="option-name">En Contra</span>
          <span id="count-opt_B" class="option-metrics">0 votos (0%)</span>
        </div>
        <div class="progress-track">
          <div id="bar-opt_B" class="progress-fill opt_B"></div>
        </div>
        <div>
          <button class="vote-btn" onclick="onVoteClick('opt_B')">Emitir Voto: En Contra</button>
        </div>
      </div>

      <!-- Opcion C: Abstencion -->
      <div class="option-item">
        <div class="option-row">
          <span class="option-name">Abstencion</span>
          <span id="count-opt_C" class="option-metrics">0 votos (0%)</span>
        </div>
        <div class="progress-track">
          <div id="bar-opt_C" class="progress-fill opt_C"></div>
        </div>
        <div>
          <button class="vote-btn" onclick="onVoteClick('opt_C')">Emitir Voto: Abstencion</button>
        </div>
      </div>
    </section>

    <!-- 5. Pie de Pagina -->
    <footer class="app-footer">
      <div class="footer-info">
        Clean Architecture + Rails API + Redis + ActionCable WebSockets
      </div>
      <div>
        <button class="reset-btn" onclick="onResetClick()">Reiniciar Votacion (Demo)</button>
      </div>
    </footer>

  </div>
  <script src="js/app.js"></script>
</body>
</html>
```

---

## 2. Sistema de Diseño (`web/css/styles.css`)

El archivo CSS implementa un sistema visual moderno en modo oscuro (**Dark Mode**) con enfasis en legibilidad y contrastes accesibles:

### 2.1. Variables de Color y Tema
```css
:root {
  --bg-primary: #0f172a;       /* Slate 900: Fondo principal */
  --bg-secondary: #1e293b;     /* Slate 800: Tarjetas y contenedores */
  --bg-card: #273549;          /* Track de barras de progreso */
  --border-color: #334155;     /* Bordes de seccion */
  --text-primary: #f8fafc;     /* Texto de alto contraste */
  --text-secondary: #94a3b8;   /* Texto descriptivo */
  --accent-primary: #38bdf8;   /* Sky Blue: Acentos y botones */
  --accent-success: #22c55e;   /* Emerald: A Favor y conexiones activas */
  --accent-warning: #f59e0b;   /* Amber: Abstencion */
  --accent-danger: #ef4444;    /* Rose: En Contra y alertas de error */
  --bar-favor: #22c55e;
  --bar-contra: #ef4444;
  --bar-abstencion: #f59e0b;
}
```

### 2.2. Barras de Progreso Animadas
```css
.progress-track {
  background-color: var(--bg-card);
  height: 12px;
  border-radius: 9999px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  width: 0%;
  border-radius: 9999px;
  transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.progress-fill.opt_A { background-color: var(--bar-favor); }
.progress-fill.opt_B { background-color: var(--bar-contra); }
.progress-fill.opt_C { background-color: var(--bar-abstencion); }
```

* **Transicion Fluida:** La propiedad `transition: width 0.4s` suaviza visualmente los saltos en tiempo real cuando llegan eventos push desde WebSockets.

---

## 3. Logica de Cliente en JavaScript (`web/js/app.js`)

El archivo `app.js` conecta el DOM con los metodos de Python mediante la API bidireccional de Eel.

### 3.1. Funciones Expuestas a Python (Server Push de Eel)

```javascript
// Estado local de la sesion
let currentPollId = "1";
let hasVotedInSession = false;

// 1. Asignar el identificador del nodo (ej: terminal_mesa_A)
eel.expose(set_terminal_id);
function set_terminal_id(nodeId) {
  const badgeEl = document.getElementById("terminal-badge");
  if (badgeEl && nodeId) {
    badgeEl.textContent = `Terminal ID: ${nodeId}`;
  }
}

// 2. Controlar badge de conectividad (verde/rojo)
eel.expose(set_connection_status);
function set_connection_status(isConnected, text, nodeId) {
  if (isConnected) {
    statusBadgeEl.className = "status-badge";
    statusTextEl.textContent = text || "Conectado a Rails / ActionCable";
  } else {
    statusBadgeEl.className = "status-badge disconnected";
    statusTextEl.textContent = text || "Desconectado (Reconectando...)";
  }
  if (nodeId) {
    set_terminal_id(nodeId);
  }
}

// 3. Actualizar estado general de la votacion
eel.expose(update_poll_state);
function update_poll_state(data) {
  if (!data) return;

  const poll = data.poll || {};
  currentPollId = poll.id || "1";

  if (pollTitleEl) pollTitleEl.textContent = poll.title || "Votacion en Vivo";
  if (pollDescriptionEl) pollDescriptionEl.textContent = poll.description || "";
  if (pollStatusEl) {
    pollStatusEl.textContent = poll.status === "open" ? "Sesion Abierta" : "Sesion Cerrada";
  }

  if (data.totals && data.percentages) {
    applyTotals(data.totals, data.percentages, data.total_votes);
  }
}

// 4. Actualizar resultados en tiempo real recibidos por WebSockets
eel.expose(update_results);
function update_results(payload) {
  if (!payload) return;
  applyTotals(payload.totals || {}, payload.percentages || {}, payload.total_votes || 0);
}

function applyTotals(totals, percentages, totalVotes) {
  if (totalVotesEl) {
    totalVotesEl.textContent = `${totalVotes} votos emitidos`;
  }

  for (const [optId, votes] of Object.entries(totals)) {
    const pct = percentages[optId] !== undefined ? percentages[optId] : 0;
    const barEl = document.getElementById(`bar-${optId}`);
    const countEl = document.getElementById(`count-${optId}`);

    if (barEl) barEl.style.width = `${pct}%`;
    if (countEl) countEl.textContent = `${votes} votos (${pct}%)`;
  }
}
```

---

### 3.2. Manejo de Votos y Control de Fraude Local

```javascript
// Confirmacion de voto aceptado
eel.expose(on_vote_accepted);
function on_vote_accepted(payload) {
  hasVotedInSession = true;
  showAlert("success", "Tu voto ha sido registrado correctamente y procesado en Redis.");
  disableVoteButtons();
}

// Rechazo de voto por regla de dominio
eel.expose(on_vote_error);
function on_vote_error(errorMessage) {
  showAlert("error", errorMessage || "No fue posible registrar el voto.");
}

function onVoteClick(optionId) {
  if (hasVotedInSession) {
    showAlert("error", "Ya has emitido tu voto desde este terminal.");
    return;
  }
  // Enviar a Python para transmision por WebSocket
  eel.send_vote(currentPollId, optionId)();
}

function disableVoteButtons() {
  const buttons = document.querySelectorAll(".vote-btn");
  buttons.forEach(btn => {
    btn.disabled = true;
    if (!btn.dataset.origText) btn.dataset.origText = btn.textContent;
    btn.textContent = "Voto Registrado";
  });
}

function enableVoteButtons() {
  const buttons = document.querySelectorAll(".vote-btn");
  buttons.forEach(btn => {
    btn.disabled = false;
    if (btn.dataset.origText) btn.textContent = btn.dataset.origText;
  });
}
```

* **`dataset.origText`:** Preserva el texto original del boton (`"Emitir Voto: A Favor"`) cuando se bloquea tras votar, garantizando que al presionar el boton de reinicio ("Reset Demo"), los botones recuperen exactamente sus etiquetas originales.
