# Contenedores e Infraestructura

Esta pagina describe a profundidad la infraestructura de ejecucion del proyecto, compuesta por contenedores Docker orquestados mediante Docker Compose.

---

## 1. Topologia de Infraestructura

El despliegue de DecisionRoom G3 consta de dos contenedores conectados a traves de una red puente aislada (`bridge network`):

```text
               [ Host / Maquina Local ]
                          |
             +------------+------------+
             |                         |
     Puerto 3000:3000          Puerto 6379:6379
             |                         |
             v                         v
   +--------------------+    +--------------------+
   | Contenedor         |    | Contenedor         |
   | decisionroom_backend|   | decisionroom_redis |
   | (Rails 7 + Puma)   |    | (Redis 7 Alpine)   |
   +---------+----------+    +---------+----------+
             |                         ^
             |   decisionroom_network  |
             +-------------------------+
             DNS: redis://redis:6379/0
```

---

## 2. Analisis Detallado de `docker-compose.yml`

El archivo `docker-compose.yml` en la raiz define la arquitectura de servicios:

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    container_name: decisionroom_redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    networks:
      - decisionroom_network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: decisionroom_backend
    restart: unless-stopped
    command: sh -c "mkdir -p tmp/pids tmp/cache log && rm -f tmp/pids/server.pid && bundle exec puma -C config/puma.rb"
    ports:
      - "3000:3000"
    environment:
      - RAILS_ENV=development
      - REDIS_URL=redis://redis:6379/0
      - PORT=3000
      - ALLOWED_ORIGINS=*
    depends_on:
      - redis
    volumes:
      - ./backend:/app
      - bundle_cache:/usr/local/bundle
    networks:
      - decisionroom_network

volumes:
  redis_data:
  bundle_cache:

networks:
  decisionroom_network:
    driver: bridge
```

### Explicacion de Configuraciones Criticas:

1. **Servicio `redis`:**
   - **Imagen `redis:7-alpine`:** Imagen ultraligera de Linux Alpine (< 35 MB) que optimiza los tiempos de descarga y arranque.
   - **Comando `redis-server --appendonly yes`:** Habilita el modo AOF (Append-Only File), registrando cada operacion de escritura en disco de forma duradera sin comprometer la velocidad en memoria.
   - **Volumen `redis_data`:** Permite que los datos persistan aun si el contenedor se destruye o se recrea.

2. **Servicio `backend`:**
   - **Dependencia `depends_on: - redis`:** Garantiza que el motor de Redis se encuentre inicializado antes de que Rails intente arrancar su servidor.
   - **Enlace de Directorio `./backend:/app` (Bind Mount):** Permite el desarrollo interactivo; cualquier cambio en el codigo de Rails en la maquina anfitriona se refleja en el contenedor en caliente sin reconstruir la imagen.
   - **Volumen `bundle_cache:/usr/local/bundle`:** Mantiene las gemas compiladas en un volumen persistente de Docker para que los comandos `docker compose restart` tarden menos de 1 segundo.
   - **Comando de Arranque `sh -c "mkdir -p ... && rm -f tmp/pids/server.pid ..."`:**
     Esta linea resuelve un problema clasico de Puma en Docker: si el contenedor se apaga de golpe, Puma deja huerfano el archivo `tmp/pids/server.pid`. Al reiniciar, Puma lee ese archivo y asume que ya hay otro servidor corriendo, abortando con error `A server is already running`. El comando borra el PID viejo y asegura que existan las carpetas necesarias antes de levantar el servidor.

---

## 3. Analisis Detallado de `backend/Dockerfile`

El Dockerfile compila la imagen del servidor Rails:

```dockerfile
FROM ruby:3.2-alpine

RUN apk add --no-cache \
    build-base \
    tzdata \
    git

WORKDIR /app

COPY Gemfile Gemfile.lock* ./

RUN bundle install

COPY . .

RUN mkdir -p /app/tmp/pids /app/tmp/cache /app/log

EXPOSE 3000

CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

### Decisiones de Construccion por Capas:
- **`build-base`:** Paquete de Alpine que incluye `gcc`, `g++` y `make`. Es indispensable porque gemas como `puma` y `bootsnap` contienen extensiones nativas en lenguaje C que deben compilarse contra la libc del sistema.
- **Optimizacion de Cache de Capas (Layer Caching):** Se copian primero unicamente `Gemfile` y `Gemfile.lock` antes de ejecutar `bundle install`. De esta manera, si un desarrollador modifica un archivo de codigo en `app/`, Docker reutiliza la capa de dependencias compiladas sin reinstalar las gemas.
- **`EXPOSE 3000`:** Documenta el puerto de escucha del servidor web Puma.

---

## 4. Archivos de Control de Repositorio (`.gitignore`)

El archivo `.gitignore` previene la contaminacion del repositorio con artefactos locales:

- `vendor/bundle`: Gemas locales.
- `venv/` y `frontend_desktop/venv/`: Entornos virtuales de Python locales de cada desarrollador.
- `__pycache__/` y `*.pyc`: Bytecode compilado de Python.
- `backend/tmp/` y `backend/log/`: Archivos temporales, sockets y logs de peticiones generados en runtime.
- `.env`: Variables de entorno sensibles (se provee `.env.example` como plantilla publica).
