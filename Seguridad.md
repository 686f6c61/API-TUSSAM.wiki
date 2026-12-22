## Seguridad

- **Endpoints públicos** (`GET`): sin autenticación, protegidos por rate limiting y validación de formato de parámetros en el borde (los códigos de parada deben ser numéricos; los de línea, alfanuméricos).
- **Endpoints de sync** (`POST /sync/*`): requieren API Key mediante cabecera `X-API-Key`, comparada con `hmac.compare_digest` para evitar *timing attacks*. Solo se ejecuta una sincronización a la vez (`409` si hay otra en curso).
- **Cabeceras de seguridad HTTP**: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` en todas las respuestas, y `Strict-Transport-Security` en producción.
- **Cliente saliente**: `follow_redirects` desactivado hacia el origen para evitar SSRF por redirecciones no previstas.
- **CORS**: restringido a métodos `GET` y `POST`; los orígenes se configuran con `CORS_ORIGINS` (vacío por defecto en producción).
- **Docs**: activas por defecto en desarrollo, desactivadas en producción; configurables con `ENABLE_DOCS`.
- **Hosts**: se pueden limitar con `ALLOWED_HOSTS` (localhost se añade siempre para no romper el health check).
- **API Key**: `SYNC_API_KEY` no tiene valor por defecto. El servicio rechaza operar (`503`) si falta o conserva el valor de ejemplo. `ALLOW_UNAUTHENTICATED_SYNC` se bloquea en producción.

```bash
# Ejemplo con API Key (define la clave en tu entorno, nunca en el repositorio)
curl -X POST http://localhost:8081/sync/all -H "X-API-Key: $SYNC_API_KEY"
```

## Límites de peticiones

La API aplica dos cubos de rate limiting **de forma conjunta**, no como alternativa. Cada petición se contabiliza en el cubo de su IP y, si trae un `X-Device-ID` válido, también en el de ese dispositivo. Se responde `429` si **cualquiera** de los dos supera su límite, de modo que el identificador de dispositivo (que elige el cliente) nunca sirve para saltarse el techo por IP:

| Nivel | Límite | Cabecera | Propósito |
|-------|--------|----------|-----------|
| IP | 300 req/min | Dirección IP real | Techo anti-DDoS, siempre aplicado |
| Dispositivo | 60 req/min | `X-Device-ID` | Sublímite más estricto por cliente |

Las cabeceras `X-RateLimit-Remaining`, `X-RateLimit-Limit` y `X-RateLimit-Reset` se incluyen en cada respuesta (reportan el cubo más restrictivo). Cuando se alcanza el límite, la API responde `429 Too Many Requests` con `Retry-After`. El endpoint `/health` está exento.

**Detrás de un proxy:** el contenedor arranca uvicorn con `--proxy-headers`, y la variable `TRUSTED_PROXY_IPS` controla desde qué IPs se acepta `X-Forwarded-For` para derivar la IP real del cliente. Si hay varios proxies encadenados, decláralos todos: se toma la primera IP desde la derecha que no sea de confianza, porque lo que queda a su izquierda puede haberlo escrito el propio cliente. Sin configurarla, se limita por la IP de conexión directa. Este limitador es local al proceso: despliega con un solo worker y escala por réplicas; para un límite global real, externaliza el estado (Redis) o aplica límites también en el proxy o CDN.
