## Base de datos

El repositorio incluye `data/tussam.db` con el catálogo completo a 22 de diciembre de 2026 (red diurna de un día laborable y líneas nocturnas A1 a A8). Incluye 29 paradas que en esa fecha no tenían ninguna línea en servicio; se conservan porque pueden deberse a desvíos temporales. No necesitas ejecutar ningún sync para empezar; la red cambia con el tiempo y la sincronización semanal la pone al día.

### Esquema

```mermaid
erDiagram
    paradas {
        TEXT codigo PK "Código de la parada (ej: 43)"
        TEXT nombre "Nombre descriptivo"
        REAL latitud "Coordenada GPS"
        REAL longitud "Coordenada GPS"
        TEXT calle "Calle geocodificada"
        TEXT numero "Número de portal"
        TEXT codigo_postal "CP (41xxx)"
        TEXT municipio "Sevilla"
        TEXT provincia "Sevilla"
        TEXT comunidad_autonoma "Andalucía"
        TEXT direccion_completa "Calle + número"
    }

    lineas {
        TEXT numero PK "Número de línea (ej: 01)"
        TEXT nombre "Nombre oficial"
        TEXT color "Color hex (ej: #f54129)"
    }

    paradas_lineas {
        TEXT parada_codigo FK
        TEXT linea_numero FK
        INTEGER sentido "1 = ida, 2 = vuelta"
        INTEGER orden "Posición en el recorrido"
    }

    tiempos_cache {
        TEXT parada_codigo PK
        TEXT tiempos_json "JSON con tiempos"
        TIMESTAMP cached_at "TTL: 1 minuto"
    }

    paradas ||--o{ paradas_lineas : tiene
    lineas ||--o{ paradas_lineas : tiene
    paradas ||--o{ tiempos_cache : cachea
```

### Tabla de datos

| Tabla | Registros | Descripción |
|-------|-----------|-------------|
| `paradas` | 1.055 | Paradas de autobús con dirección geocodificada |
| `lineas` | 58 | Líneas de TUSSAM con nombre y color |
| `paradas_lineas` | 2.369 | Relación N:M (qué líneas paran en cada parada) |
| `tiempos_cache` | efímero | Cache de tiempos de llegada (TTL: 1 min) |

### Cobertura de direcciones

| Campo | Paradas cubiertas | Porcentaje |
|-------|------------------|------------|
| `calle` | 1.055/1.055 | 100% |
| `numero` | 814/1.055 | 77,2% |
| `codigo_postal` | 1.055/1.055 | 100% |
| `municipio` | 1.055/1.055 | 100% |
| `direccion_completa` | 1.055/1.055 | 100% |

El 22,8% sin número son paradas en glorietas, puentes, avenidas sin portales o estaciones (ej: «Prado San Sebastián», «Aeropuerto de Sevilla»). Estas tienen `numero = "s/n"`.

## Sincronización y geocodificación

### Sincronización inicial

La base de datos incluida ya tiene 1.055 paradas, 58 líneas y sus relaciones. Si necesitas refrescar los datos:

```bash
# Sincronizar paradas, líneas y relaciones desde la API de TUSSAM
curl -X POST http://localhost:8081/sync/all -H "X-API-Key: $SYNC_API_KEY"
```

La petición tarda unos 15 minutos en responder, porque respeta el límite de TUSSAM. Si hay un proxy delante, amplía su tiempo de espera o lánzala desde la propia máquina. Hazlo en horario de servicio: TUSSAM solo lista las líneas activas en ese momento. Las nocturnas (A1 a A8) se consultan aparte y se incluyen siempre.

### Geocodificación de direcciones

Cuando se añaden paradas nuevas (por cambios en las líneas), sus campos `calle` y `numero` pueden estar vacíos. Se rellenan desde el endpoint protegido de sincronización:

```bash
curl -X POST http://localhost:8081/sync/direcciones -H "X-API-Key: $SYNC_API_KEY"
```

La API consulta Nominatim (OpenStreetMap), respeta su rate limit de 1 petición por segundo y guarda los resultados directamente en SQLite.

La API **no** hace geocodificación en caliente durante las peticiones. Las direcciones se pregrabaron una vez y se almacenan directamente en la tabla `paradas`. Esto garantiza respuestas instantáneas.

### Scheduler semanal

El scheduler integrado ejecuta la sincronización cada domingo a las 11:00 UTC. Configurable por variables de entorno:

```bash
# En docker-compose.yml
SYNC_ENABLED=true   # Activar/desactivar
SYNC_DAY=sun        # Día de la semana
SYNC_HOUR=11        # Hora UTC
SYNC_MINUTE=0       # Minuto
```

## Sincronización automática

La API incluye un scheduler integrado (APScheduler) que sincroniza datos automáticamente.

**Configuración por defecto:** cada domingo a las 11:00 UTC.

Se ajusta con las variables `SYNC_ENABLED`, `SYNC_DAY`, `SYNC_HOUR` y `SYNC_MINUTE` (ver [Configuración](https://github.com/686f6c61/API-TUSSAM/wiki/Configuraci%C3%B3n#sincronizaci%C3%B3n)).

El scheduler ejecuta automáticamente:

1. Sync de paradas desde la API de TUSSAM, con las líneas activas en ese momento y las nocturnas (A1 a A8) de la madrugada siguiente
2. Sync de líneas
3. Sync de relaciones parada-linea
4. Geocodificación de paradas nuevas (Nominatim)

Las fases 1 a 3 comparten un único recorrido de la red (unas 115 peticiones, 15 minutos). Si la fase 1 (paradas) falla, se aborta todo el sync. Las fases 2-4 son independientes: si una falla, las demás continúan.

Para desactivar: `SYNC_ENABLED=false`.

## Estructura de datos de la API de TUSSAM

Esta API actúa como proxy de la API interna de TUSSAM (`reddelineas.tussam.es`). Documentamos aquí la estructura de datos que devuelve la fuente original.

### Campos por estimación (cada bus en camino)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `vehiculo` | int | Identificador único del autobús |
| `segundos` | int | Segundos hasta llegada a la parada |
| `distancia` | int | Distancia en metros del bus a la parada |
| `destino.texto` | string | Nombre de la parada de destino final |
| `atributos` | array | Avisos o características del viaje, casi siempre vacío `[]` |

### Campo `atributos`

El campo `atributos` es un array de strings que TUSSAM no documenta y que esta API reenvía sin modificar. Casi siempre llega vacío. El único valor observado hasta ahora (diciembre de 2026) es:

| Valor | Interpretación |
|-------|----------------|
| `viaje_incompleto` | El autobús no completa el recorrido; `destino` indica dónde termina |

Los clientes deben tolerar valores desconocidos: TUSSAM puede añadir otros en cualquier momento.

### Campos por línea

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `linea` | int | ID numérico de la línea |
| `labelLinea` | string | Etiqueta visible (ej: "01", "C4") |
| `sublinea` | int | Variante de la línea |
| `color` | string | Color corporativo en hex |
| `destinos[].sentido` | int | 1 = ida, 2 = vuelta |
| `destinos[].horaInicio` | string | Primera salida del día (HH:MM) |
| `destinos[].horaFin` | string | Última salida del día (HH:MM) |

### Fuentes consultadas

- API oficial: `reddelineas.tussam.es/API/infotus-ui/`
- TFG "Big data y analítica de datos. Aplicaciones en movilidad, logística y transportes" — Manuel Jerez González, Universidad de Sevilla
