API REST para obtener horarios y paradas de TUSSAM (Transportes Urbanos de Sevilla) en tiempo real. Diseñada para alimentar apps, webs, integraciones y cualquier cliente HTTP.

**[Mapa de paradas](https://tussam.686f6c61.dev/paradas.html)** · **[Repositorio](https://github.com/686f6c61/API-TUSSAM)** · **[Última versión](https://github.com/686f6c61/API-TUSSAM/releases/latest)**

```bash
docker pull ghcr.io/686f6c61/api-tussam:latest
```

## Contenido

| Página | Qué encontrarás |
|--------|-----------------|
| [Primeros pasos](https://github.com/686f6c61/API-TUSSAM/wiki/Primeros-pasos) | Instalar la API y hacer la primera consulta |
| [Despliegue con Docker](https://github.com/686f6c61/API-TUSSAM/wiki/Despliegue-con-Docker) | Contenedor, datos, copias de seguridad y actualizaciones |
| [Configuración](https://github.com/686f6c61/API-TUSSAM/wiki/Configuraci%C3%B3n) | Todas las variables de entorno |
| [Referencia de endpoints](https://github.com/686f6c61/API-TUSSAM/wiki/Referencia-de-endpoints) | Rutas, parámetros, respuestas, autenticación y errores |
| [Filtros y formatos](https://github.com/686f6c61/API-TUSSAM/wiki/Filtros-y-formatos) | Orientación, líneas, sentido y GeoJSON |
| [Ejemplos de código](https://github.com/686f6c61/API-TUSSAM/wiki/Ejemplos-de-c%C3%B3digo) | cURL, Python, Node.js y Swift |
| [Datos y sincronización](https://github.com/686f6c61/API-TUSSAM/wiki/Datos-y-sincronizaci%C3%B3n) | Catálogo incluido, actualización semanal y datos de TUSSAM |
| [Arquitectura](https://github.com/686f6c61/API-TUSSAM/wiki/Arquitectura) | Componentes, flujo de una petición y fuentes de datos |
| [Seguridad](https://github.com/686f6c61/API-TUSSAM/wiki/Seguridad) | Protecciones y límites de peticiones |
| [Desarrollo](https://github.com/686f6c61/API-TUSSAM/wiki/Desarrollo) | Estructura del código, tecnologías y pruebas |
| [Registro de cambios](https://github.com/686f6c61/API-TUSSAM/wiki/Registro-de-cambios) | Novedades de cada versión |

## ¿Por qué esta API?

TUSSAM ofrece una API interna en `reddelineas.tussam.es` con las siguientes limitaciones:

- **Rate limit muy estricto**: al superar unas 10 peticiones por minuto bloquea la IP durante 10 minutos (HTTP 429).
- **Sin CORS abierto**: no permite llamadas desde navegadores ni apps.
- **Formato propietario**: coordenadas multiplicadas por 10⁶, fechas con formato específico.
- **Sin direcciones**: solo coordenadas GPS, sin calle ni número.

Esta API actúa como **proxy inteligente** que resuelve esos problemas:

- **Cacheo automático** de tiempos de llegada (TTL: 1 minuto).
- **Single-flight por parada**: peticiones simultáneas comparten una sola llamada a TUSSAM.
- **Fallback con cache antigua** si TUSSAM falla temporalmente.
- **Normalización** de coordenadas (÷ 10⁶ → grados decimales).
- **Geocodificación inversa** pregrabada: cada parada tiene calle y número.
- **Ritmo de salida acotado** para no provocar el bloqueo de TUSSAM y, si aun así llega, pausa hasta que vence. Los errores puntuales se reintentan con backoff.
- **CORS abierto** para llamadas desde cualquier cliente.
- **Endpoint agregado**: una sola llamada devuelve paradas cercanas y tiempos.

### Capacidad: lo que impone el origen

El cupo de TUSSAM se cuenta por IP y lo comparten todos los usuarios de una misma instancia. Conviene tenerlo presente al dimensionar un despliegue, porque ninguna optimización de esta API puede superarlo:

- La API refresca como máximo **9 paradas distintas por minuto**. Las que ya están en cache no cuentan, sin importar cuántos clientes las pidan.
- Agotado el cupo, se sirve la última respuesta guardada (hasta 10 minutos, marcada con `stale: true`) o, si no la hay, se indica `unavailable`. Nunca se presenta como «no hay buses».
- Durante la sincronización semanal, que dura unos 15 minutos, quedan libres 1 o 2 peticiones por minuto para los usuarios.
