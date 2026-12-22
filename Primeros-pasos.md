## Instalación

### Desde GitHub Container Registry (más rápido)

```bash
docker pull ghcr.io/686f6c61/api-tussam:latest
export SYNC_API_KEY=$(openssl rand -hex 32)
docker run -d -p 8081:8080 \
  -e SYNC_API_KEY="$SYNC_API_KEY" \
  -v tussam-data:/app/data \
  ghcr.io/686f6c61/api-tussam:latest
```

El volumen con nombre `tussam-data` se inicializa con la base de datos incluida en la imagen. Si en su lugar montas una carpeta vacía del host, esta oculta esos datos y la API arranca sin paradas (`"status": "no_data"`).

| Etiqueta | Contenido |
|----------|-----------|
| `latest` | Última versión publicada (etiqueta de Git `v*`) |
| `2.2.1`, `2.2` | Versión concreta |
| `main` | Rama principal, reconstruida cada semana con los parches de seguridad de la imagen base |

### Con Docker Compose (recomendado para desarrollo)

```bash
git clone https://github.com/686f6c61/API-TUSSAM.git
cd API-TUSSAM
export SYNC_API_KEY=$(openssl rand -hex 32)
docker compose up -d
```

La API estará en `http://localhost:8081`. La base de datos con 1.055 paradas viene incluida en el repositorio y se monta como volumen.

### Con Python (desarrollo)

```bash
git clone https://github.com/686f6c61/API-TUSSAM.git
cd API-TUSSAM
uv sync                       # instala las versiones exactas de uv.lock
export SYNC_API_KEY=$(openssl rand -hex 32)
uv run uvicorn app.main:app --port 8080
```

Requiere [uv](https://docs.astral.sh/uv/). También funciona con `pip install -e .`, aunque entonces las versiones no quedan fijadas.

## Uso

### Petición típica

```bash
curl "http://localhost:8081/cercanas?lat=37.3891&lon=-5.9845&max_paradas=2"
```

### Respuesta

```json
{
  "ubicacion": {"lat": 37.3891, "lon": -5.9845, "bearing": null},
  "paradas": [
    {
      "codigo": "43",
      "nombre": "Recaredo (Puerta Carmona)",
      "latitud": 37.389663,
      "longitud": -5.984265,
      "distancia": 66,
      "calle": "Calle Recaredo",
      "numero": "6-7",
      "codigo_postal": "41003",
      "municipio": "Sevilla",
      "direccion_completa": "Calle Recaredo 6-7",
      "tiempos_status": "ok",
      "tiempos": [
        {
          "linea": "C4",
          "color": "#008431",
          "tiempo_minutos": 4,
          "destino": "PLAZA DE ARMAS",
          "distancia_metros": 783,
          "vehiculo": 1882,
          "atributos": [],
          "sentido": 1
        }
      ]
    }
  ]
}
```

### Todos los endpoints

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/` | No | Información de la API |
| GET | `/health` | No | Health check (verifica DB) |
| GET | `/cercanas` | No | **Principal**: paradas cercanas + tiempos |
| GET | `/paradas` | No | Todas las paradas |
| GET | `/paradas/cercanas` | No | Paradas cercanas (solo coordenadas) |
| GET | `/paradas/{codigo}` | No | Una parada específica |
| GET | `/paradas/{codigo}/tiempos` | No | Tiempos de una parada |
| GET | `/paradas/{codigo}/lineas` | No | Líneas que pasan por una parada |
| GET | `/lineas` | No | Todas las líneas |
| GET | `/lineas/{numero}/paradas` | No | Paradas de una línea, en orden de recorrido |
| POST | `/sync/paradas` | API Key | Sincronizar paradas |
| POST | `/sync/lineas` | API Key | Sincronizar líneas |
| POST | `/sync/paradas-lineas` | API Key | Sincronizar qué líneas paran en cada parada |
| POST | `/sync/direcciones` | API Key | Geocodificar paradas sin dirección |
| POST | `/sync/all` | API Key | Paradas, líneas y relaciones (unos 15 minutos) |

Para clientes móviles, webs o integraciones, el flujo recomendado es usar `/cercanas` cuando se parte de coordenadas. Si el cliente ya conoce el código de una parada, `/paradas/{codigo}/tiempos` mantiene un contrato estable: cuando TUSSAM no responde, devuelve `200` con `tiempos: []` y `upstream_status: "unavailable"` en lugar de propagar un `503`. Si el código no está en el catálogo, responde `404`.

Para documentación interactiva en desarrollo: `http://localhost:8081/docs` (Swagger UI) o `/redoc`. En producción se puede desactivar con `ENABLE_DOCS=false`.

## Parámetros del endpoint principal

`GET /cercanas` acepta los siguientes parámetros para filtrar y ordenar resultados:

| Parámetro | Tipo | Default | Descripción |
|-----------|------|---------|-------------|
| `lat` | float | obligatorio | Latitud del usuario |
| `lon` | float | obligatorio | Longitud del usuario |
| `radio` | int | 300 | Radio de búsqueda en metros |
| `max_paradas` | int | 3 | Máximo de paradas a devolver |
| `bearing` | float | null | Orientación del usuario (0-360°) |
| `bearing_tolerance` | float | 60 | Tolerancia para el filtro de orientación |
| `tiempo_max` | int | null | Solo buses que lleguen en ≤ X minutos |
| `lineas` | string | null | Filtrar líneas: "01,C4,21" |
| `sentido` | int | null | 1 (ida) o 2 (vuelta) |
| `incluir_mapa` | bool | false | Añadir URL de OpenStreetMap |
| `formato` | string | "json" | "json" o "geojson" |

### Filtrar por orientación (bearing)

Cuando hay dos paradas en sentidos opuestos (una por cada acera), puedes filtrar por la orientación del usuario:

```
GET /cercanas?lat=37.3891&lon=-5.9845&bearing=180&bearing_tolerance=45
```

Esto devuelve solo las paradas cuya orientación desde el usuario difiere en 45° o menos de 180° (sur). Las paradas en sentido opuesto (bearing ~0°) se descartan. El `bearing` puede venir de cualquier cliente con brújula, sensores de orientación o lógica propia.
