## Estructura del proyecto

```
TUSSAM/
├── app/
│   ├── __init__.py          # Paquete principal
│   ├── main.py              # Endpoints FastAPI, rate limiting, auth, cabeceras de seguridad
│   ├── database.py          # SQLite: esquema, queries, conexión persistente, lock de escritura
│   ├── env.py               # Lectura centralizada de variables de entorno
│   ├── scheduler.py          # Scheduler semanal con APScheduler
│   └── services/
│       └── tussam.py        # Cliente HTTP para API TUSSAM y Nominatim
├── scripts/
│   └── build_wiki.py        # Genera la wiki de GitHub desde la documentación
├── docs/
│   ├── configuracion.md     # Variables de entorno
│   ├── API.md               # Documentación completa de la API
│   └── docker.md            # Guía de despliegue con Docker
├── tests/
│   ├── conftest.py           # Fixtures compartidos
│   ├── test_database.py      # Tests de base de datos
│   ├── test_main.py          # Tests de endpoints
│   ├── test_tussam_service.py # Tests del servicio
│   ├── test_scheduler.py     # Tests del scheduler
│   ├── test_regresiones.py   # Regresiones de la auditoría 2.1.0
│   └── test_e2e.py           # Tests end-to-end (requieren red)
├── data/                     # Base de datos SQLite (incluida en repo)
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── uv.lock                   # Versiones exactas de las dependencias
├── LICENSE
├── CHANGELOG.md
└── README.md
```

> La web (landing, documentación y mapa de paradas) no vive en esta rama: es un
> sitio estático que se sirve desde la rama [`landing`](https://github.com/686f6c61/API-TUSSAM/tree/landing)
> mediante GitHub Pages, en `https://tussam.686f6c61.dev/`.

## Tecnologías

| Componente | Tecnología | Justificación |
|------------|-----------|---------------|
| Framework web | FastAPI 0.168+ | Async nativo, validación automática, OpenAPI, alto rendimiento |
| Base de datos | SQLite + aiosqlite | Sin servidor, un solo archivo, perfecto para ~1000 registros |
| Cliente HTTP | httpx 0.29+ | Async, soporte HTTP/2, timeouts configurables |
| Servidor | Uvicorn | Servidor ASGI de alto rendimiento |
| Scheduler | APScheduler 3.11+ | Programación de tareas async |
| Contenedor | Docker + Python 3.14-slim | Imagen multietapa para amd64 y arm64, sin pip ni herramientas de construcción |
| Tests | pytest + pytest-asyncio | Testing async, fixtures, cobertura |

## Tests

```bash
# Instalar las versiones exactas de uv.lock
uv sync --extra dev

# Todas las pruebas, salvo las E2E, que consultan la API real
uv run pytest tests/ --ignore=tests/test_e2e.py

# E2E (requieren conexión a internet)
uv run pytest tests/test_e2e.py
```

97 tests unitarios cubren:
- **Base de datos**: esquema, CRUD, cache (con TTL en UTC), migraciones, transacciones bajo lock de escritura
- **Endpoints**: todas las rutas, códigos HTTP, validación de formato de parámetros, GeoJSON
- **Servicio TUSSAM**: paradas cercanas, bearing, rate limiting combinado, sync con conteo de fallos
- **Scheduler**: jobs, variables de entorno, manejo de errores

Los tests de `test_e2e.py` golpean la API real de TUSSAM y solo pasan si el origen está accesible (no bloqueado por Cloudflare); no forman parte de la suite determinista.

## Web: landing, documentación y mapa

El sitio web es estático (HTML/CSS/JS, sin backend) y **vive en la rama [`landing`](https://github.com/686f6c61/API-TUSSAM/tree/landing)**, no en `main`. Se publica con GitHub Pages en `https://tussam.686f6c61.dev/` e incluye:

- **Landing** de presentación de la API.
- **Documentación** web navegable: autenticación, rate limiting, resiliencia, referencia completa de endpoints con ejemplos, códigos de error y variables de entorno.
- **Mapa de paradas** interactivo con búsqueda y filtros por línea y por zona.

Para trabajar en la web, sitúate en la rama `landing` y sírvela con cualquier servidor estático (`python3 -m http.server`).
