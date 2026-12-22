## Filtros avanzados

Todos estos filtros se aplican al endpoint `/cercanas`.

### Bearing (orientación)

Filtra paradas según la dirección a la que mira el usuario. Fundamental cuando hay paradas en aceras opuestas de una calle.

```
        N (0°)
        |
  O ----+---- E (90°)
 (270°) |
        S (180°)
```

- `bearing`: grados (0 = Norte, 90 = Este, 180 = Sur, 270 = Oeste)
- `bearing_tolerance`: diferencia máxima permitida (default 60°). Paradas fuera de esta tolerancia se descartan.

```bash
# Mirando al sur, solo paradas en esa dirección (±45°)
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&bearing=180&bearing_tolerance=45"
```

Con bearing, la respuesta incluye `bearing` (rumbo hacia la parada) y `bearing_diff` (diferencia angular). Los resultados se ordenan por `bearing_diff` (menor diferencia primero).

### Filtrar por líneas

```bash
# Solo buses de las líneas 01, C4 y 21
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&lineas=01,C4,21"
```

Las líneas se convierten automáticamente a mayúsculas (`c4` → `C4`).

### Filtrar por sentido

```bash
# Solo sentido 1 (ida)
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&sentido=1"
```

- `sentido=1`: ida
- `sentido=2`: vuelta
- Sin filtro: ambos sentidos

Buses con `sentido=null` (línea presente en ambos sentidos en esa parada) pasan siempre el filtro.

### Filtrar por tiempo máximo

```bash
# Solo buses que llegan en los próximos 10 minutos
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&tiempo_max=10"
```

Este filtro excluye tiempos negativos (buses ya en la parada).

### Incluir mapa

```bash
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&incluir_mapa=true"
```

Añade un campo `mapa_url` a cada parada con un enlace a OpenStreetMap:

```
https://www.openstreetmap.org/?mlat=37.39125&mlon=-5.984236#map=18/37.39125/-5.984236
```

## Formatos de respuesta

### JSON (por defecto)

Formato estándar con envelope `ubicacion` + `paradas`. Ver sección de `/cercanas`.

### GeoJSON

```bash
curl "http://localhost:8080/cercanas?lat=37.3891&lon=-5.9845&formato=geojson"
```

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [-5.984236, 37.391250]
      },
      "properties": {
        "codigo": "889",
        "nombre": "Recaredo (San Roque)",
        "distancia": 66,
        "tiempos": [
          {
            "linea": "01",
            "color": "#f54129",
            "tiempo_minutos": 4,
            "destino": "HOSPITAL V.ROCIO",
            "distancia_metros": 783,
            "sentido": 1
          }
        ],
        "tiempos_status": "ok"
      }
    }
  ]
}
```

**Diferencias con formato JSON:**

- `coordinates` sigue el estándar GeoJSON: **[longitud, latitud]** (lon primero).
- `properties` solo incluye: `codigo`, `nombre`, `distancia`, `tiempos`, `tiempos_status` y, si los datos son de cache antigua, `stale` y `cached_at`.
- No incluye: `bearing`, `bearing_diff`, `calle`, `direccion_completa`, `mapa_url`, `latitud`, `longitud`.
- El envelope `ubicacion` no existe en GeoJSON.

Compatible con librerías de mapas como Leaflet, Mapbox GL y OpenLayers.
