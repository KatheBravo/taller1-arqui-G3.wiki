# Guia de Despliegue y Demostracion en Vivo

Esta pagina contiene el manual operativo paso a paso para desplegar DecisionRoom G3 desde cero y el guion secuencial recomendado para la sustentacion en vivo ante el docente.

---

## 1. Requisitos Previos del Sistema

- **Docker y Docker Compose:** Motor de contenedores activo.
- **Python 3.10 o superior:** Con soporte para entornos virtuales (`python3-venv` y `python3-pip`).
- **Navegador Web:** Google Chrome, Microsoft Edge o cualquier navegador basado en Chromium.
- **Curl:** Para verificacion rapida de endpoints.

---

## 2. Preparacion Inicial del Entorno (Una sola vez)

En una terminal en la raiz del proyecto:

```bash
# 1. Crear y activar el entorno virtual de Python
cd frontend_desktop
python3 -m venv venv
source venv/bin/activate

# 2. Instalar dependencias requeridas
pip install -r requirements.txt
cd ..
```

---

## 3. Despliegue de Contenedores (Backend + Redis)

En la terminal raiz:

```bash
# 1. Construir e iniciar los servicios en segundo plano
sudo docker compose up --build -d

# 2. Verificar que ambos contenedores esten en estado 'Up'
sudo docker compose ps

# 3. Comprobar el healthcheck del servidor Rails
curl http://localhost:3000/health
# Respuesta esperada: {"status":"ok"}
```

---

## 4. Lanzamiento de las Terminales de Escritorio

Para simular una asamblea con multiples delegados independientes, abriremos dos terminales conectadas al mismo backend:

### Terminal A (Representa al Delegado 1):
Abre una terminal nueva y ejecuta:
```bash
cd ~/Downloads/Expo/taller1-arqui-G3/frontend_desktop
source venv/bin/activate
CLIENT_NODE_ID="terminal_mesa_A" python3 main.py
```
*Interfaz disponible en:* `http://localhost:8001/index.html`

### Terminal B (Representa al Delegado 2 o Proyector):
Abre otra terminal nueva y ejecuta:
```bash
cd ~/Downloads/Expo/taller1-arqui-G3/frontend_desktop
source venv/bin/activate
CLIENT_NODE_ID="terminal_mesa_B" python3 main.py
```
*Interfaz disponible en:* `http://localhost:8002/index.html`

---

## 5. Guion para la Sustentacion ante el Docente

### Momento 1: Arquitectura y Salud del Sistema
1. Muestra los contenedores corriendo con `sudo docker compose ps`.
2. Ejecuta `curl http://localhost:3000/health`.
3. **Explicacion:** *"El backend esta implementado en Ruby on Rails 7 bajo Clean Architecture, omitiendo ActiveRecord para no acoplarnos a una base de datos relacional. El almacenamiento en memoria se realiza en Redis 7."*

### Momento 2: Inspeccion de la Base de Datos en Vivo
1. En una terminal adicional, abre la consola interactiva de Redis:
   ```bash
   sudo docker exec -it decisionroom_redis redis-cli
   ```
2. Muestra el estado inicial en cero:
   ```bash
   HGETALL poll:1:options
   SMEMBERS poll:1:voters
   ```
3. **Explicacion:** *"Los contadores residen en un Hash de Redis (`poll:1:options`) y los votantes registrados en un Set (`poll:1:voters`)."*

### Momento 3: Demostracion de Sincronizacion Push en Tiempo Real
1. Coloca las dos ventanas del navegador lado a lado (8001 a la izquierda, 8002 a la derecha).
2. En la ventana A, haz clic en **"Emitir Voto: A Favor"**.
3. **Muestra el efecto:**
   - La ventana A bloquea los botones y despliega el banner verde de confirmacion.
   - La ventana B (sin tocar nada) sube instantaneamente la barra verde al 100% y el contador a 1 voto.
4. Vuelve a la consola de Redis y ejecuta `HGETALL poll:1:options` y `SMEMBERS poll:1:voters`.
   - Se vera `opt_A = 1` y `"terminal_mesa_A"` en la lista de votantes.
5. **Explicacion:** *"La comunicacion es 100% reactiva mediante WebSockets bajo el protocolo ActionCable sobre TCP. No existe sondeo HTTP ni refresco manual."*

### Momento 4: Validacion de la Regla de Negocio (Control de Doble Voto)
1. En la ventana A (que ya voto), abre la consola del navegador (`F12`) y ejecuta:
   ```javascript
   eel.send_vote("1", "opt_B")();
   ```
2. **Muestra el efecto:** Aparece un banner rojo con el mensaje de error:
   ```text
   El terminal o delegado terminal_mesa_A ya emitio su voto previamente.
   ```
3. **Explicacion:** *"La regla de negocio se encuentra en el caso de uso `RegisterVote` y se respalda en la operacion atomica `SADD` de Redis en tiempo O(1). Cualquier intento de sufragio duplicado es rechazado en memoria."*

### Momento 5: Concurrencia y Recalculo de Porcentajes
1. En la ventana B, haz clic en **"Emitir Voto: En Contra"**.
2. **Muestra el efecto:** Ambas ventanas muestran ahora:
   - A Favor: 1 voto (50.0%)
   - En Contra: 1 voto (50.0%)
   - Total: 2 votos emitidos.

### Momento 6: Reinicio de Sesion (Reset Demo)
1. Haz clic en el boton inferior **"Reiniciar Votacion (Demo)"** y confirma el dialogo.
2. Ambas ventanas regresan inmediatamente al 0% y habilitan nuevamente sus botones.

### Momento 7: Ejecucion de la Suite de Pruebas Automatizadas
Para el cierre formal, ejecuta en la terminal raiz:
```bash
./frontend_desktop/venv/bin/python3 tests/test_e2e_flow.py
```
Todos los 6 casos de prueba marcaran `[PASS]`, demostrando la confiabilidad y calidad del software entregado.

---

## 6. Resolucion de Problemas Frecuentes (Troubleshooting)

### Error de Permisos al Hacer Git Pull (`Permission denied`):
- **Causa:** Docker creo carpetas temporales (`tmp/`, `log/`) con permisos de superusuario (`root`).
- **Solucion:** Ejecuta en la raiz:
  ```bash
  sudo chown -R $USER:$USER .
  ```

### Mensaje `ModuleNotFoundError: No module named 'websockets'`:
- **Causa:** El script se ejecuto con el `python3` global del sistema en lugar del entorno virtual.
- **Solucion:** Activa el entorno virtual con `source frontend_desktop/venv/bin/activate` o invoca directamente `./frontend_desktop/venv/bin/python3`.

### Error `Puma: Address already in use - bind(2)`:
- **Causa:** Hay otro proceso o contenedor ocupando el puerto 3000.
- **Solucion:** Deten los contenedores con `sudo docker compose down` y verifica procesos con `sudo lsof -i :3000` o `netstat -tlpn`.
