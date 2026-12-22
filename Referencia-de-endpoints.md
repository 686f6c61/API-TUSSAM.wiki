## Autenticación

La API tiene dos niveles de acceso:

| Tipo | Endpoints | Autenticación |
|------|-----------|---------------|
| **Lectura** | Todos los `GET` | Ninguna (público) |
| **Administración** | `POST /sync/*` | Header `X-API-Key` obligatorio |

```bash
# Endpoints públicos: sin autenticación
curl http://localhost:8080/paradas

# Endpoints de sync: requieren X-API-Key
curl -X POST http://localhost:8080/sync/all \
  -H "X-API-Key: tu-clave-secreta"
```

La API key se configura con la variable de entorno `SYNC_API_KEY`. Si no se configura, los endpoints de sync rechazan la petición. Para pruebas locales sin clave se puede activar explícitamente `ALLOW_UNAUTHENTICATED_SYNC=true`. La comparación de claves usa `hmac.compare_digest` para prevenir timing attacks.

## Límites de peticiones

Dos límites que se aplican **de forma conjunta**: se responde `429` si se supera cualquiera de los dos.

| Identificación | Límite | Cuándo se aplica |
|----------------|--------|---------------|
| Header `X-Device-ID` | **60 req/min** | Además del límite por IP, si el cliente envía el header (max 64 caracteres) |
| IP del cliente | **300 req/min** | Siempre |

El límite por IP es generoso porque muchos dispositivos pueden compartir IP (CGNAT, iCloud Private Relay, WiFi compartida).

**Para clientes con identificador persistente**: enviar `X-Device-ID` con un UUID único generado al instalar o configurar el cliente:

```
X-Device-ID: 550e8400-e29b-41d4-a716-446655440000
```

Cuando se excede el límite, la API devuelve:

```
HTTP 429 Too Many Requests
Retry-After: 60

{"detail": "Demasiadas peticiones. Máximo 60/min."}
```

### Cabeceras de límite en cada respuesta

Todas las respuestas incluyen cabeceras con el estado actual del rate limit:

| Cabecera | Descripción |
|----------|-------------|
| `X-RateLimit-Limit` | Límite máximo: 60 (dispositivo) o 300 (IP) |
| `X-RateLimit-Remaining` | Peticiones restantes en la ventana actual |
| `X-RateLimit-Reset` | Segundos restantes hasta reiniciar la ventana |

Estas cabeceras y `Retry-After` son legibles desde JavaScript en el navegador (`Access-Control-Expose-Headers`).

Este límite protege la API, pero **no equivale a la capacidad real de refresco**: TUSSAM admite unas 10 peticiones por minuto y por IP, compartidas entre todos los clientes de la instancia. Ver [Fuentes de datos](https://github.com/686f6c61/API-TUSSAM/wiki/Arquitectura#fuentes-de-datos).

El limitador incluido es local al proceso. En despliegues con varios workers o réplicas, aplica también límites en el proxy, CDN o balanceador.

## Referencia de endpoints

### `GET /cercanas`

**Endpoint principal.** Devuelve las paradas más cercanas CON tiempos de llegada en una sola llamada. Diseñado para clientes que necesitan minimizar llamadas HTTP.

Para apps, webs e integraciones que parten de coordenadas, este es el endpoint recomendado. Si el cliente ya conoce el código de una parada, puede usar `GET /paradas/{codigo}/tiempos`; ese endpoint también evita propagar caídas de TUSSAM al cliente.

**Parámetros:**

| Parámetro | Tipo | Obligatorio | Default | Rango | Descripción |
|-----------|------|:-----------:|---------|-------|-------------|
| `lat` | float | **Si** | — | -90 a 90 | Latitud del usuario |
| `lon` | float | **Si** | — | -180 a 180 | Longitud del usuario |
| `radio` | int | No | 300 | 50 - 2000 | Radio de búsqueda en metros |
| `max_paradas` | int | No | 3 | 1 - 10 | Máximo de paradas a devolver |
| `bearing` | float | No | null | 0 - 360 | Orientación del usuario en grados |
| `bearing_tolerance` | float | No | 60 | 0 - 180 | Tolerancia de orientación en grados |
| `tiempo_max` | int | No | null | >= 0 | Solo buses que lleguen en máximo X minutos |
| `lineas` | string | No | null | — | Filtrar líneas separadas por comas (ej: `01,C4`) |
| `sentido` | int | No | null | 1 o 2 | Filtrar por sentido/direccion |
| `formato` | string | No | `json` | json, geojson | Formato de respuesta |
| `incluir_mapa` | bool | No | false | — | Incluir URL de OpenStreetMap |

**Ejemplo:**

```bash
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&max_paradas=2&bearing=180"
```

**Respuesta:**

```json
{
  "ubicacion": {
    "lat": 37.3891,
    "lon": -5.9845,
    "bearing": 180
  },
  "paradas": [
    {
      "codigo": "889",
      "nombre": "Recaredo (San Roque)",
      "latitud": 37.391250,
      "longitud": -5.984236,
      "distancia": 66,
       "bearing": null,
       "bearing_diff": null,
       "calle": "Calle Recaredo",
       "numero": "6-7",
       "codigo_postal": "41003",
       "municipio": "Sevilla",
       "direccion_completa": "Calle Recaredo 6-7",
       "tiempos_status": "ok",
      "tiempos": [
        {
          "linea": "01",
          "color": "#f54129",
          "tiempo_minutos": 4,
          "destino": "HOSPITAL V.ROCIO",
          "distancia_metros": 783,
          "sentido": 1
        },
        {
          "linea": "C3",
          "color": "#008431",
          "tiempo_minutos": 7,
          "destino": "PRADO",
          "distancia_metros": 1200,
          "sentido": null
        }
      ]
    }
  ]
}
```

**Campos de la respuesta:**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `codigo` | string | Código único de la parada |
| `nombre` | string | Nombre descriptivo |
| `latitud`, `longitud` | float | Coordenadas GPS |
| `distancia` | int | Metros desde la ubicación del usuario |
| `bearing` | int / null | Rumbo hacia la parada (solo si se envía `bearing`) |
| `bearing_diff` | int / null | Diferencia angular con el bearing del usuario |
| `calle` | string | Calle de la parada (vacío si no geocodificada) |
| `direccion_completa` | string | "Calle Número" formateado |
| `tiempos_status` | string | `ok`, `unavailable` o `error` (ver más abajo) |
| `stale`, `cached_at` | bool, string / ausentes | Solo si los tiempos proceden de cache antigua |
| `tiempos` | array | Buses en camino (máximo **5** por parada) |
| `mapa_url` | string / ausente | URL de OpenStreetMap (solo si `incluir_mapa=true`) |

**Campos de cada tiempo:**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `linea` | string | Número de línea (ej: `"01"`, `"C4"`) |
| `color` | string | Color hex de la línea |
| `tiempo_minutos` | int | Minutos hasta la llegada. Puede ser **negativo** (-30 = bus en la parada) |
| `destino` | string | Nombre del destino final |
| `distancia_metros` | int / null | Distancia del bus a la parada |
| `vehiculo` | int / null | Identificador del autobús |
| `atributos` | array | Avisos del viaje (ej: `viaje_incompleto`) |
| `sentido` | int / null | `1` (ida), `2` (vuelta), `null` si la parada tiene esa línea en ambos sentidos |

**Comportamiento importante:**

- Si TUSSAM está caída, `/cercanas` **siempre devuelve 200**. Cada parada incluye `tiempos_status` para distinguir los casos: `ok` (consulta correcta; la lista vacía significa que no vienen buses), `unavailable` (el origen no respondió, respondió algo ilegible o se agotó su cupo, y no había cache) o `error` (fallo inesperado).
- Cuando los tiempos provienen de cache antigua, la parada añade `stale: true` y `cached_at` con el instante de la última consulta buena.
- Los tiempos se cachean **1 minuto**. Peticiones repetidas en ese intervalo no golpean la API de TUSSAM.
- Las peticiones simultáneas a una misma parada comparten una sola llamada saliente, y las de distintas paradas se resuelven en paralelo.
- El campo de dirección se llama `direccion_completa` (unificado con `GET /paradas/{codigo}`). Los campos `provincia`, `comunidad_autonoma` y `updated_at` **no se incluyen** en `/cercanas`; para obtenerlos, usar `GET /paradas/{codigo}`.
- El filtro `lineas` convierte automáticamente a mayúsculas y normaliza espacios (`c4, 01` → `{"C4", "01"}`).
- El filtro `tiempo_max` excluye tiempos negativos (buses ya en la parada).

**Errores:**

| Código | Cuándo |
|--------|--------|
| 400 | `lat` fuera de [-90, 90] |
| 400 | `lon` fuera de [-180, 180] |
| 400 | `bearing` fuera de [0, 360] |
| 400 | `formato` distinto de `json` o `geojson` |
| 400 | `sentido` distinto de 1 o 2 |
| 422 | `radio` fuera de [50, 2000] |
| 422 | `max_paradas` fuera de [1, 10] |
| 422 | `bearing_tolerance` fuera de [0, 180] |
| 429 | Rate limit superado (ver cabecera `Retry-After`) |
| 422 | `tiempo_max` negativo |

---

### `GET /paradas`

Todas las paradas de TUSSAM con todos sus campos, incluyendo dirección completa.

```bash
curl http://localhost:8080/paradas
```

```json
[
  {
    "codigo": "889",
    "nombre": "Recaredo (San Roque)",
    "latitud": 37.391250,
    "longitud": -5.984236,
    "calle": "Calle Recaredo",
    "numero": "5",
    "codigo_postal": "41003",
    "municipio": "Sevilla",
    "provincia": "Sevilla",
    "comunidad_autonoma": "Andalucia",
    "direccion_completa": "Calle Recaredo 5",
    "updated_at": "2026-02-16 20:41:18"
  }
]
```

Ordenadas por `codigo`. Actualmente devuelve 1.055 paradas.

---

### `GET /paradas/cercanas`

Paradas cercanas **sin tiempos de llegada**. Más rápido que `/cercanas`. Útil para marcadores en un mapa.

**Parámetros:**

| Parámetro | Tipo | Obligatorio | Default | Rango | Descripción |
|-----------|------|:-----------:|---------|-------|-------------|
| `lat` | float | **Si** | — | -90 a 90 | Latitud |
| `lon` | float | **Si** | — | -180 a 180 | Longitud |
| `radio` | int | No | 500 | 50 - 2000 | Radio en metros |
| `bearing` | float | No | null | 0 - 360 | Orientación del usuario |
| `bearing_tolerance` | float | No | 60 | 0 - 180 | Tolerancia en grados |

> **Nota:** `radio` aquí vale 500 por defecto (vs 300 en `/cercanas`).

```bash
curl "http://localhost:8080/paradas/cercanas?lat=37.3997&lon=-5.9838&radio=200"
```

```json
[
  {
    "codigo": "20",
    "nombre": "Ronda de Capuchinos (San Julian)",
    "latitud": 37.399726,
    "longitud": -5.983828,
    "calle": "Ronda de Capuchinos",
    "numero": "2",
    "distancia": 5,
    "bearing": 145,
    "bearing_diff": 35
  }
]
```

Devuelve todos los campos de la parada más `distancia`, `bearing` y `bearing_diff`. No tiene límite de resultados (devuelve todas las paradas dentro del radio). No incluye tiempos.

**Errores:** mismos que `/cercanas` para lat, lon, bearing, radio, bearing_tolerance.

---

### `GET /paradas/{codigo}`

Datos completos de una parada por su código.

```bash
curl http://localhost:8080/paradas/889
```

```json
{
  "codigo": "889",
  "nombre": "Recaredo (San Roque)",
  "latitud": 37.391250,
  "longitud": -5.984236,
  "calle": "Calle Recaredo",
  "numero": "5",
  "codigo_postal": "41003",
  "municipio": "Sevilla",
  "provincia": "Sevilla",
  "comunidad_autonoma": "Andalucia",
  "direccion_completa": "Calle Recaredo 5",
  "updated_at": "2026-02-16 20:41:18"
}
```

**Errores:**

| Código | Cuándo |
|--------|--------|
| 404 | Parada con ese código no existe |

---

### `GET /paradas/{codigo}/tiempos`

Tiempos de llegada en tiempo real para una parada. Los tiempos se obtienen de la API de TUSSAM y se cachean durante 1 minuto.

```bash
curl http://localhost:8080/paradas/889/tiempos
```

```json
{
  "parada": "889",
  "nombre": "Recaredo (San Roque)",
  "latitud": 37.391250,
  "longitud": -5.984236,
  "tiempos": [
    {
      "linea": "27",
      "color": "#8B4513",
      "tiempo_minutos": 3,
      "destino": "SEVILLA ESTE",
      "distancia_metros": 560,
      "sentido": 1
    },
    {
      "linea": "C3",
      "color": "#008431",
      "tiempo_minutos": 5,
      "destino": "PRADO",
      "distancia_metros": 980,
      "sentido": null
    }
  ]
}
```

- Máximo **10** tiempos por parada, ordenados por `tiempo_minutos` ascendente.
- `tiempo_minutos` puede ser **negativo** (ej: -30 indica bus ya en la parada o próximo a salir).
- `sentido`: `null` cuando la parada tiene esa línea en ambos sentidos o la relación aún no está sincronizada. Usar el campo `destino` para distinguir.
- Si TUSSAM falla y existe cache reciente pero expirada, la respuesta incluye `stale: true` y `cached_at`.
- Si TUSSAM falla y no hay cache utilizable, la respuesta sigue siendo `200` con `tiempos: []`, `upstream_status: "unavailable"` y `upstream_detail`. Esto evita que una app falle por una caída o bloqueo temporal de upstream.

```json
{
  "parada": "889",
  "nombre": "Recaredo (San Roque)",
  "latitud": 37.391250,
  "longitud": -5.984236,
  "tiempos": [],
  "upstream_status": "unavailable",
  "upstream_detail": "TUSSAM API no disponible. Inténtalo en unos segundos."
}
```

**Diferencia con `/cercanas`:** este endpoint devuelve hasta **10** tiempos por parada. `/cercanas` devuelve máximo **5**.

**Errores:**

| Código | Cuándo |
|--------|--------|
| 404 | La parada no está en el catálogo (no se llega a consultar TUSSAM) |
| 500 | Error inesperado interno |

> **Nota:** igual que `/cercanas`, este endpoint evita propagar errores operativos de TUSSAM al cliente. La disponibilidad de upstream se comunica en el cuerpo de la respuesta.

---

### `GET /paradas/{codigo}/lineas`

Líneas que pasan por una parada.

```bash
curl http://localhost:8080/paradas/889/lineas
```

```json
["01", "24", "27", "C3"]
```

Devuelve un array de strings con los números de línea, ordenados alfabéticamente. Si la parada no existe o no tiene líneas asignadas, devuelve `[]`.

---

### `GET /lineas`

Todas las líneas de TUSSAM.

```bash
curl http://localhost:8080/lineas
```

```json
[
  {
    "numero": "01",
    "nombre": "Plg. Norte - H. Virgen del Rocio",
    "color": "#f54129",
    "updated_at": "2026-02-15 22:50:08"
  }
]
```

Ordenadas por `numero`. Actualmente devuelve 58 líneas.

---

### `GET /lineas/{numero}/paradas`

Paradas de una línea, ordenadas por sentido y posición en el recorrido.

```bash
curl http://localhost:8080/lineas/01/paradas
```

```json
[
  {
    "sentido": 1,
    "orden": 0,
    "codigo": "252",
    "nombre": "Trabaj. Inmigrantes (Diego de Almagro)",
    "latitud": 37.412338,
    "longitud": -5.982419,
    "calle": "Avenida Diego de Almagro",
    "numero": "",
    "codigo_postal": "41008",
    "municipio": "Sevilla",
    "provincia": "Sevilla",
    "comunidad_autonoma": "Andalucia",
    "direccion_completa": "Avenida Diego de Almagro",
    "updated_at": "2026-02-16 20:41:18"
  },
  {
    "sentido": 2,
    "orden": 0,
    "codigo": "2",
    "nombre": "Menendez Pelayo (Puerta Carmona)",
    "latitud": 37.388370,
    "longitud": -5.984992
  }
]
```

- `sentido=1`: ida. `sentido=2`: vuelta.
- `orden`: posición de la parada en el recorrido (empieza en 0).
- Si la línea no existe, devuelve `[]`.

---

### `GET /health`

Health check para Docker y load balancers.

```bash
curl http://localhost:8080/health
```

```json
{
  "status": "ok",
  "db": "connected",
  "paradas_en_db": 1055,
  "version": "2.2.1"
}
```

**Errores:**

| Código | Cuándo |
|--------|--------|
| 503 | Base de datos no accesible |

---

### `GET /`

Información basica de la API.

```bash
curl http://localhost:8080/
```

```json
{"message": "TUSSAM API", "version": "2.2.1", "docs": "/docs"}
```

---

### Endpoints de sincronización

Todos los endpoints `POST /sync/*` requieren el header `X-API-Key`.

#### `POST /sync/all`

Sincronización completa: paradas + líneas + relaciones parada-linea.

```bash
curl -X POST http://localhost:8080/sync/all \
  -H "X-API-Key: tu-clave"
```

```json
{
  "message": "Sincronizacion completa",
  "paradas": 1055,
  "lineas": 58,
  "paradas_lineas": 2369
}
```

Si falla alguna fase, responde `200` con `message: "Sincronización parcial"` y el motivo en la clave correspondiente. Si fallan todas, responde `502` con los motivos en `detail`.

La sincronización completa hace unas 115 peticiones y tarda alrededor de 15 minutos, porque TUSSAM bloquea la IP durante 10 minutos si se superan unas 10 peticiones por minuto. Ajusta el tiempo de espera del cliente y del proxy. Si la IP ya está bloqueada, responde `502` e indica cuántos segundos faltan.

#### `POST /sync/paradas`

Solo sincroniza paradas desde la API de TUSSAM.

```bash
curl -X POST http://localhost:8080/sync/paradas -H "X-API-Key: tu-clave"
```

```json
{"message": "Se sincronizaron 1.055 paradas"}
```

#### `POST /sync/lineas`

Solo sincroniza líneas.

```bash
curl -X POST http://localhost:8080/sync/lineas -H "X-API-Key: tu-clave"
```

```json
{"message": "Se sincronizaron 50 lineas"}
```

#### `POST /sync/paradas-lineas`

Sincroniza las relaciones parada-linea (que líneas pasan por cada parada y en que sentido).

```bash
curl -X POST http://localhost:8080/sync/paradas-lineas -H "X-API-Key: tu-clave"
```

```json
{"message": "Se sincronizaron 2369 relaciones parada-linea"}
```

#### `POST /sync/direcciones`

Busca la calle y el número de las paradas que aún no los tienen. Se ejecuta mediante un endpoint protegido, no durante las peticiones públicas. Esto evita sobrecargar Nominatim y permite ejecutarla solo cuando hay nuevas paradas.

```bash
curl -X POST http://localhost:8080/sync/direcciones -H "X-API-Key: tu-clave"
```

La sincronización usa Nominatim (OpenStreetMap) con rate limiting automático (1 petición/segundo). Las direcciones se guardan directamente en la tabla `paradas`.

**Errores comunes a todos los endpoints de sync:**

| Código | Cuándo |
|--------|--------|
| 403 | `X-API-Key` ausente o incorrecta |
| 409 | Ya hay una sincronización en curso |
| 502 | TUSSAM no responde, ha limitado la IP o ha devuelto datos incompletos. No se modifica el catálogo |
| 503 | `SYNC_API_KEY` no está configurada o usa un valor de ejemplo |

## Códigos de error

| Código | Significado | Cuándo ocurre |
|--------|-------------|---------------|
| 400 | Parámetro inválido | lat/lon fuera de rango, bearing fuera de [0,360], sentido != 1 o 2, formato no soportado |
| 403 | No autorizado | Endpoint de sync sin `X-API-Key` o con clave incorrecta |
| 404 | No encontrado | `GET /paradas/{codigo}` y `GET /paradas/{codigo}/tiempos` con código inexistente |
| 409 | Conflicto | Endpoint de sync con otra sincronización en curso |
| 422 | Validación fallida | Parámetro fuera de rango (radio > 2000, max_paradas > 10, bearing_tolerance > 180, tiempo_max < 0) |
| 429 | Rate limit excedido | Más de 60 req/min por dispositivo o 300 req/min por IP |
| 500 | Error interno | Error inesperado en `GET /paradas/{codigo}/tiempos` |
| 502 | Fallo del origen | Endpoint de sync cuando TUSSAM falla, limita la IP o devuelve datos incompletos |
| 503 | Servicio no disponible | Base de datos no accesible o endpoints de sync sin `SYNC_API_KEY` configurada |

Todas las respuestas de error siguen el formato:

```json
{"detail": "Descripcion del error"}
```

Las respuestas 422 (validación de FastAPI) tienen formato extendido:

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["query", "radio"],
      "msg": "Input should be greater than or equal to 50",
      "input": "10"
    }
  ]
}
```
