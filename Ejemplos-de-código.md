## Ejemplos completos

### cURL

```bash
BASE="http://localhost:8080"

# Paradas cercanas con tiempos (endpoint principal)
curl "$BASE/cercanas?lat=37.3891&lon=-5.9845&max_paradas=2"

# Con bearing y filtro de línea
curl "$BASE/cercanas?lat=37.3891&lon=-5.9845&bearing=180&lineas=01,C4&sentido=1"

# Solo buses en los próximos 5 minutos
curl "$BASE/cercanas?lat=37.3891&lon=-5.9845&tiempo_max=5"

# Formato GeoJSON
curl "$BASE/cercanas?lat=37.3891&lon=-5.9845&formato=geojson"

# Con URL de mapa
curl "$BASE/cercanas?lat=37.3891&lon=-5.9845&incluir_mapa=true"

# Tiempos de una parada concreta
curl "$BASE/paradas/889/tiempos"

# Paradas de la línea 01
curl "$BASE/lineas/01/paradas"

# Sync completo (requiere API key)
curl -X POST "$BASE/sync/all" -H "X-API-Key: $SYNC_API_KEY"
```

### Python

```python
import httpx

BASE = "http://localhost:8080"
HEADERS = {"X-Device-ID": "mi-app-uuid-12345"}

# Paradas cercanas con tiempos
r = httpx.get(f"{BASE}/cercanas", params={
    "lat": 37.3891,
    "lon": -5.9845,
    "max_paradas": 2,
    "bearing": 180,
}, headers=HEADERS)

data = r.json()
for parada in data["paradas"]:
    print(f"{parada['nombre']} ({parada['distancia']}m)")
    for t in parada["tiempos"]:
        print(f"  Linea {t['linea']} -> {t['destino']} en {t['tiempo_minutos']} min")

# Tiempos de una parada concreta
r = httpx.get(f"{BASE}/paradas/889/tiempos", headers=HEADERS)
for t in r.json()["tiempos"]:
    print(f"Linea {t['linea']}: {t['tiempo_minutos']} min -> {t['destino']}")

# Todas las líneas
for linea in httpx.get(f"{BASE}/lineas", headers=HEADERS).json():
    print(f"Linea {linea['numero']}: {linea['nombre']} ({linea['color']})")

# Paradas de una línea
for p in httpx.get(f"{BASE}/lineas/01/paradas", headers=HEADERS).json():
    print(f"  [s{p['sentido']}] #{p['orden']} {p['nombre']}")

# Líneas que pasan por una parada
lineas = httpx.get(f"{BASE}/paradas/889/lineas", headers=HEADERS).json()
print(f"Parada 889: lineas {', '.join(lineas)}")

# Sync (requiere API key)
# Tarda unos 15 minutos: sin ampliar el timeout, httpx corta a los 5 segundos
r = httpx.post(f"{BASE}/sync/all", headers={"X-API-Key": "tu-clave"}, timeout=1800)
print(r.json())
```

### Node.js

```javascript
const BASE = "http://localhost:8080";
const HEADERS = { "X-Device-ID": "mi-app-uuid-12345" };

// Paradas cercanas con tiempos
const params = new URLSearchParams({
  lat: 37.3891, lon: -5.9845, max_paradas: 2, bearing: 180,
});
const res = await fetch(`${BASE}/cercanas?${params}`, { headers: HEADERS });
const data = await res.json();

for (const parada of data.paradas) {
  console.log(`${parada.nombre} (${parada.distancia}m)`);
  for (const t of parada.tiempos) {
    console.log(`  Linea ${t.linea} -> ${t.destino} en ${t.tiempo_minutos} min`);
  }
}

// Tiempos de una parada
const tiempos = await fetch(`${BASE}/paradas/889/tiempos`, { headers: HEADERS });
const td = await tiempos.json();
for (const t of td.tiempos) {
  console.log(`Linea ${t.linea}: ${t.tiempo_minutos} min -> ${t.destino}`);
}

// Todas las líneas
const lineas = await (await fetch(`${BASE}/lineas`, { headers: HEADERS })).json();
for (const l of lineas) {
  console.log(`Linea ${l.numero}: ${l.nombre} (${l.color})`);
}

// Sync (requiere API key)
const sync = await fetch(`${BASE}/sync/all`, {
  method: "POST",
  headers: { "X-API-Key": "tu-clave" },
});
console.log(await sync.json());
```

### Swift

```swift
import Foundation

let base = "http://localhost:8080"
let deviceId = UIDevice.current.identifierForVendor?.uuidString ?? UUID().uuidString

// Paradas cercanas con tiempos
func fetchCercanas(lat: Double, lon: Double, bearing: Double?) async throws -> [String: Any] {
    var components = URLComponents(string: "\(base)/cercanas")!
    components.queryItems = [
        URLQueryItem(name: "lat", value: "\(lat)"),
        URLQueryItem(name: "lon", value: "\(lon)"),
        URLQueryItem(name: "max_paradas", value: "3"),
    ]
    if let bearing = bearing {
        components.queryItems?.append(URLQueryItem(name: "bearing", value: "\(bearing)"))
    }

    var request = URLRequest(url: components.url!)
    request.addValue(deviceId, forHTTPHeaderField: "X-Device-ID")

    let (data, _) = try await URLSession.shared.data(for: request)
    return try JSONSerialization.jsonObject(with: data) as! [String: Any]
}

// Uso
let result = try await fetchCercanas(lat: 37.3891, lon: -5.9845, bearing: 180)
if let paradas = result["paradas"] as? [[String: Any]] {
    for parada in paradas {
        print("\(parada["nombre"]!) (\(parada["distancia"]!)m)")
        if let tiempos = parada["tiempos"] as? [[String: Any]] {
            for t in tiempos {
                print("  Linea \(t["linea"]!) -> \(t["destino"]!) en \(t["tiempo_minutos"]!) min")
            }
        }
    }
}
```
