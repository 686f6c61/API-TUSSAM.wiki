## Flujo de una petición

```mermaid
sequenceDiagram
    participant Cliente as Cliente HTTP
    participant API as TUSSAM API
    participant Cache as SQLite Cache
    participant SQLite as SQLite (paradas)
    participant TUSSAM as API TUSSAM

    Cliente->>API: GET /cercanas?lat=37.38&lon=-5.99

    API->>SQLite: SELECT * FROM paradas
    SQLite-->>API: 1.055 paradas

    Note over API: 1. Bounding box (descarta ~85%)
    Note over API: 2. Haversine (30 restantes)
    Note over API: 3. Ordenar por distancia

    loop Por cada parada (máx 3)
        API->>Cache: ¿tiempos cacheados?
        alt Cache hit (< 1 min)
            Cache-->>API: tiempos cacheados
        else Cache miss / expirado
            API->>TUSSAM: GET /API/infotus-ui/tiempos/{codigo}
            TUSSAM-->>API: tiempos en segundos o 429/5xx
            API->>Cache: guardar en cache
        else TUSSAM no disponible y hay cache antigua
            Cache-->>API: tiempos stale
        end
    end

    API-->>Cliente: {ubicacion, paradas: [{...}, direccion, tiempos]}
```

## Flujo de datos

```mermaid
flowchart LR
    subgraph Origen["Fuentes de Datos"]
        T["API TUSSAM\nreddelineas.tussam.es"]
        N["Nominatim\ngeocodificación"]
    end

    subgraph API["API TUSSAM (FastAPI)"]
        Cache["Cache SQLite\n(TTL fresco 1 min)"]
        DB["SQLite\n4 tablas"]
        EP["Endpoints REST"]
    end

    subgraph Clientes["Consumidores"]
        App["Apps"]
        Web["Navegador"]
        CLI["CLI / servicios"]
    end

    T -->|"sync semanal"| DB
    N -->|"tras cada sync"| DB
    App -->|"GET /cercanas"| API
    Web -->|"GET /paradas"| API
    CLI -->|"GET /lineas"| API
    EP --> Cache
    Cache --> DB
    Cache -.->|"si expira y no hay otra petición en curso"| T
```

## Arquitectura

### Estructura del proyecto

```
TUSSAM/
├── app/
│   ├── main.py              # Endpoints FastAPI + rate limiting + auth
│   ├── database.py           # SQLite: tablas, queries, cache
│   ├── env.py                # Lectura centralizada de variables de entorno
│   ├── scheduler.py          # Sync semanal automático (APScheduler)
│   └── services/
│       └── tussam.py         # Cliente API TUSSAM + geocodificación Nominatim
├── data/
│   └── tussam.db             # SQLite con datos precargados (1.055 paradas, 58 líneas)
├── tests/
│   ├── conftest.py           # Fixtures compartidas
│   ├── test_database.py      # Base de datos
│   ├── test_main.py          # Endpoints
│   ├── test_tussam_service.py # Servicio
│   ├── test_scheduler.py     # Scheduler
│   ├── test_regresiones.py   # Regresiones de la auditoría 2.1.0
│   └── test_e2e.py           # End-to-end con la API real
├── docs/
│   ├── configuracion.md      # Variables de entorno
│   ├── API.md                # Esta documentación
│   └── docker.md             # Despliegue con Docker
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── uv.lock                   # Versiones exactas de las dependencias
└── README.md
```

### Tecnologías

| Componente | Tecnología | Rol |
|------------|------------|-----|
| Framework web | FastAPI | Endpoints REST async |
| Servidor | uvicorn | ASGI server |
| HTTP client | httpx | Peticiones async a TUSSAM y Nominatim |
| Base de datos | SQLite + aiosqlite | Almacenamiento local async |
| Scheduler | APScheduler | Sync semanal automático |
| Contenedor | Docker | Despliegue |

### Fuentes de datos

1. **API de TUSSAM** (`reddelineas.tussam.es`): paradas, líneas, tiempos de llegada en tiempo real. Bloquea la IP durante 10 minutos (`429`, `Retry-After: 600`) en torno a la petición 11 en un minuto, contando juntos tiempos y sincronización (medido en diciembre de 2026; TUSSAM no lo documenta). Por eso la API:
   - no envía más de 9 peticiones por minuto (`TUSSAM_MAX_REQUESTS_PER_MINUTE`), lo que equivale a refrescar 9 paradas distintas por minuto entre todos los clientes;
   - comparte una sola llamada entre las peticiones simultáneas a la misma parada;
   - si recibe un bloqueo, no vuelve a consultar hasta que vence, y mientras sirve cache antigua o `unavailable`.

2. **Nominatim** (OpenStreetMap): geocodificación inversa (coordenadas GPS → calle, número, código postal). Límite: 1 petición/segundo. Los resultados se guardan en la tabla `paradas`.

### Variables de entorno

La lista completa, con valores por defecto y recomendaciones, está en [Configuración](https://github.com/686f6c61/API-TUSSAM/wiki/Configuraci%C3%B3n).
