# Urban Park

Sistema de estacionamiento urbano (tipo Urban Park) con arquitectura de microservicios, según el Proyecto Integrador.

## Arranque

```bash
docker compose up --build
```

Abre: [http://localhost](http://localhost)

Keycloak admin: [http://localhost:8080](http://localhost:8080) → `admin` / `admin`

### Usuarios demo

| Usuario | Password | Roles |
|---------|----------|-------|
| cliente1 | cliente123 | CLIENTE |
| cliente2 | cliente123 | CLIENTE |
| cliente3 | cliente123 | CLIENTE |
| operador1 | operador123 | OPERADOR |
| admin1 | admin123 | ADMIN, OPERADOR |

## Arquitectura

```
Navegador → Nginx (:80)
              ├─ /                 frontend HTML
              ├─ /api/espacios/**  ms-espacios (:8081) + PostgreSQL
              ├─ /api/vehiculos/** ms-vehiculos (:8082) + PostgreSQL
              ├─ /api/tickets/**   ms-tickets (:8083) + PostgreSQL
              ├─ /api/ia/**        ms-ia (:8084)
              └─ Keycloak (:8080)  JWT / roles
```

### Mapeo modelo gimnasio → Urban Park

| Gimnasio (referencia) | Urban Park |
|-----------------------|------------|
| Miembros / actividades | Vehículos / plazas |
| Check-in membresía | Ticket entrada/salida |
| Recomendación rutina (IA) | Recomendación de plaza (IA) |

## Resilience4j

`ms-tickets` llama a `ms-espacios` con **OpenFeign + Circuit Breaker + Retry**.

Demo en UI: pestaña **Tickets** → **Probar Resilience4j** (`GET /api/tickets/ocupacion`).

Para forzar fallback: `docker compose stop ms-espacios` y vuelve a probar.

## IA (Ollama)

`ms-ia` usa **Ollama** para elegir la plaza disponible y asignarla.

| Endpoint | Qué hace |
|----------|----------|
| `POST /api/ia/recomendar` | Ollama elige plaza (no ocupa) |
| `POST /api/ia/asignar` | Ollama elige plaza **y abre ticket** |
| `GET /api/ia/ollama` | Estado del modelo |

Modelo por defecto: `llama3.2:3b` (el que ya tienes en Ollama).

El compose **reutiliza el Ollama del host** (`localhost:11434`) para evitar conflicto de puerto.
Si aún no tienes el modelo:

```bash
ollama pull llama3.2:3b
# o, si Ollama está en Docker aparte:
docker exec ollama ollama pull llama3.2:3b
```

Luego:

```bash
docker compose up --build
```

Solo si quieres Ollama **dentro** del compose (sin ocupar 11434 en el host):

```bash
docker compose --profile ollama-docker up --build
```
(y cambia `OLLAMA_BASE_URL` a `http://ollama:11434`).

## Ficha

Ver [FICHA.md](./FICHA.md).
