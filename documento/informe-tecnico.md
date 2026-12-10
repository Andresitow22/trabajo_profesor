# Auditoría de rendimiento y seguridad de una aplicación web
Portada: Carlos Andrés Cordoba Luna · Programa ADSO, SENA Cauca (CTPI) · Ficha 3229446 · Fecha: 9-dic-2026

## 1. Descripción de la aplicación
**Nombre:** AVISENS.

**Propósito:** dashboard web para que pequeños productores avícolas de Colombia monitoreen sus galpones con sensores IoT (temperatura, humedad, amoníaco y peso). Tecnologías: frontend React 19 + Vite + TypeScript, backend NestJS, PostgreSQL, Redis (cola de mensajes de WhatsApp) y un microservicio de predicciones en Python.

**Entorno evaluado:** la aplicación completa corriendo en Docker Desktop en el PC de un integrante (Windows), con 5 contenedores:

| Servicio | URL de prueba |
|---|---|
| Front (`avisens-frontend`) | http://localhost:8080/ |
| API (`avisens-backend`) | http://localhost:3000/health/ready |
| PostgreSQL, Redis, ML | solo red interna de Docker |

**Alcance autorizado:** aplicación propia del equipo, en entorno local. No se probó ningún sitio de terceros ni la red del instituto.

**Rutas evaluadas (solo lectura, no modifican datos):** `GET /` del front y `GET /health/ready` de la API, que solo comprueba la conexión con PostgreSQL y Redis.

**Verificación de disponibilidad antes de las pruebas:** `docker ps` mostró los 5 contenedores encendidos (backend, base de datos, Redis y ML en estado *healthy*; el front en *unhealthy*, ver sección 2), y una petición de prueba con `curl` al front devolvió HTTP 200.

**Objetivo de las pruebas:** comprobar cómo responde AVISENS ante una carga pequeña y controlada de solicitudes simultáneas e identificar, con un escaneo automatizado, vulnerabilidades o configuraciones riesgosas antes de su puesta en producción.

Organización del equipo:

| Rol | Responsable | Tareas |
|---|---|---|
| Rendimiento | Carlos Andrés Cordoba Luna | Configurar y ejecutar Vegeta, registrar parámetros y resultados |
| Seguridad | Carlos Andrés Cordoba Luna | Ejecutar OpenVAS sobre el alcance autorizado, identificar hallazgos y severidad |
| Análisis y documentación | Carlos Andrés Cordoba Luna | Organizar evidencias, coordinar el análisis comparativo, consolidar documento y repositorio |

El autor revisó todos los resultados y puede explicar el trabajo completo.

## 2. Prueba de carga (Vegeta v12.12.0)
Entorno: AVISENS completo corriendo en Docker Desktop (Windows, 12 CPU): `avisens-frontend` (puerto 8080, servidor de desarrollo de Vite por `docker-compose.override.yml`), `avisens-backend` (NestJS, 3000), `avisens-db` (PostgreSQL), `avisens-redis` y `avisens-ml`. Vegeta se ejecutó en un contenedor (`peterevans/vegeta`) apuntando a `host.docker.internal`. Fecha: 9-dic-2026, 20:31-20:32 (hora Colombia).

Configuración (igual en ambas rutas): tasa 10 solicitudes/s, duración 10 s, método GET, rutas de solo lectura.

```
echo "GET http://host.docker.internal:3000/health/ready" | vegeta attack -duration=10s -rate=10/s | vegeta report
echo "GET http://host.docker.internal:8080/" | vegeta attack -duration=10s -rate=10/s -header "Host: localhost:8080" | vegeta report
```

| Métrica | API `/health/ready` | Front `/` |
|---|---|---|
| Solicitudes | 100 | 100 |
| Tasa objetivo / real / throughput | 10 / 10,10 / 10,09 por s | 10 / 10,10 / 5,92 por s |
| Éxito | 100 % (200 x100) | 100 % (200 x100) |
| Latencia mínima | 7,8 ms | 6,42 s |
| Latencia media | 12,1 ms | 7,01 s |
| p50 / p90 / p95 / p99 | 11,5 / 15,9 / 18,1 / 24,2 ms | 7,06 / 7,27 / 7,30 / 7,39 s |
| Latencia máxima | 24,6 ms | 7,41 s |

![Figura 1. Reporte de Vegeta: API `/health/ready` (100 % de éxito, media 12,1 ms).](../evidencias/carga/captura-vegeta-api.jpg)

![Figura 2. Reporte de Vegeta: front `/` (100 % de éxito, media 7,01 s).](../evidencias/carga/captura-vegeta-front.jpg)

Hallazgos durante la prueba:

1. Primer intento al front: 100 % de respuestas 403 Forbidden (evidencia en `evidencias/carga/intento-403-host-bloqueado/`). Causa: el servidor de desarrollo de Vite bloquea nombres de host no permitidos (`host.docker.internal`). No es una caída sino una protección; se repitió enviando `Host: localhost:8080`.

![Figura 3. Primer intento al front: 100 respuestas 403 Forbidden.](../evidencias/carga/intento-403-host-bloqueado/captura-vegeta-front-403.jpg)

2. Una sola solicitud al front, sin carga, tardó 4,66 s (medido con curl). La lentitud no la provoca la carga sino el modo desarrollo (Vite compila al vuelo sobre una carpeta compartida de Windows).
3. Docker marca `avisens-frontend` como "unhealthy": su healthcheck tiene un límite de 5 s y la página tarda más.
4. Durante la prueba del front, la imagen de OpenVAS se estaba descomprimiendo en el mismo equipo y consumía CPU; esto pudo sumar tiempo a las latencias del front.

Interpretación:

- El backend responde rápido y estable (máximo 24,6 ms) incluyendo la consulta a PostgreSQL y Redis.
- El front no tuvo errores, pero 7 s por página es inaceptable para un usuario; el throughput (5,92/s) quedó por debajo de la tasa enviada porque las respuestas se acumulaban.
- La diferencia pequeña entre mínimo y máximo (6,4 a 7,4 s) indica que el tiempo es un costo fijo por solicitud, no picos.
- ¿Soportaría 50 usuarios simultáneos? Con estos datos no se puede afirmar: solo se probaron 10 req/s durante 10 s, en local, con el front en modo desarrollo. El backend da señales buenas, pero falta medirlo con más carga y en rutas que consulten datos reales.
- Prueba adicional de referencia: el build de producción servido como archivo estático (`evidencias/carga/prueba-inicial-build-estatico/`) dio 100 % de éxito con media de 18,7 ms, lo que muestra que el problema es el modo de ejecución y no el código del front.

### Respuestas a las preguntas de análisis de la prueba de carga

1. **¿Cuántas solicitudes se ejecutaron? ¿Cuántas fallaron?** 100 a la API y 100 al front; fallaron 0 en ambas (todas respondieron 200). En el primer intento al front fallaron las 100 (403), por la causa explicada arriba.
2. **¿Cuál fue el tiempo promedio de respuesta?** API: 12,1 ms. Front: 7,01 s.
3. **¿Qué indican los valores mínimo y máximo?** En la API (7,8 a 24,6 ms) el servidor responde siempre rápido y la variación es pequeña. En el front (6,42 a 7,41 s) el mínimo ya es alto: cada página cuesta unos 7 s aunque no haya picos, así que el problema es un costo fijo del modo desarrollo y no la cantidad de solicitudes.
4. **¿Qué porcentaje de error se obtuvo y qué podría explicarlo?** 0 % en las pruebas válidas. En el primer intento al front hubo 100 % de error 403: el servidor de desarrollo de Vite rechaza peticiones con un nombre de host que no está en su lista permitida.
5. **¿Se puede afirmar que la aplicación soportaría 50 usuarios simultáneos?** No. Solo se enviaron 10 solicitudes por segundo durante 10 s, en un PC local y con el front en modo desarrollo. La API da buenas señales, pero el front ya no alcanzó a responder al ritmo pedido (throughput 5,92/s frente a 10/s). Para afirmarlo habría que probar 50 usuarios o más, durante más tiempo y en el entorno real.
6. **¿Qué cambios o pruebas adicionales recomendarían?** Ver el párrafo siguiente.

Pruebas recomendadas: repetir con el front en modo producción (nginx, target `runner` del Dockerfile), subir la tasa de forma gradual y acordada (10, 25, 50/s), probar endpoints de lecturas de sensores y medir en el servidor real.

## 3. Prueba de seguridad (OpenVAS / Greenbone Community Edition)
Herramienta: OpenVAS en Docker (imagen `immauss/openvas`, interfaz web Greenbone 27.5). Tarea: "Auditoria AVISENS - Full and fast". Inicio 10-dic-2026 01:56 UTC, fin 02:15 UTC, es decir, 9-dic-2026 de 20:56 a 21:15, hora Colombia (unos 20 minutos).

Alcance autorizado: solo los 5 contenedores de AVISENS en la red interna de Docker `avisens-project_default`:

| IP | Servicio |
|---|---|
| 172.18.0.2 | avisens-redis (Redis 7) |
| 172.18.0.3 | avisens-ml (Python, uvicorn) |
| 172.18.0.4 | avisens-backend (NestJS) |
| 172.18.0.5 | avisens-frontend (Vite, modo desarrollo) |
| 172.18.0.6 | avisens-db (PostgreSQL) |

Configuración: escaneo "Full and fast", lista de puertos "All TCP and Nmap top 100 UDP", hosts considerados vivos, sin credenciales (escaneo no autenticado), calidad de detección mínima (QoD) 70 %.

Incidente del proceso: el primer arranque de OpenVAS se detuvo porque no pudo actualizar sus feeds por rsync (puerto 873) desde `feed.community.greenbone.net` (error de resolución de nombre; evidencia en `evidencias/seguridad/intento1-openvas-log-fallo-sync.txt`). Se reinició con `SKIPSYNC=true` y se usaron los feeds incluidos en la imagen (SCAP del 5-oct-2026, CERT y GVMD del 9-dic-2026).

### Resultados
| Severidad | Cantidad |
|---|---|
| Alta | 1 |
| Media | 0 |
| Baja | 10 |
| Informativa (Log) | 44 |

![Figura 4. Resultados del reporte en la consola de OpenVAS, ordenados por severidad.](../evidencias/seguridad/captura-openvas-resultados.jpg)

Reporte completo: `evidencias/seguridad/informe-openvas.pdf` (34 páginas) y `informe-openvas.xml`.

### Hallazgo 1 (ALTO, CVSS 7.5): Redis Server No Password

- Host/puerto: 172.18.0.2 (avisens-redis), 6379/tcp. QoD 99 %. OID 1.3.6.1.4.1.25623.1.0.105291. No tiene CVE asociado (es una mala configuración, no un fallo del software).
- Qué reporta la herramienta: fue posible conectarse a Redis sin contraseña.
- Verificación del equipo: en `docker-compose.yml` Redis arranca con `redis-server --appendonly yes`, sin `requirepass`. Por tanto **no es falso positivo**.

![Figura 5. Detalle del hallazgo "Redis Server No Password" en OpenVAS (CVSS 7.5, QoD 99 %).](../evidencias/seguridad/captura-openvas-redis-detalle.jpg)

- Riesgo: cualquier proceso que llegue a la red interna puede leer o borrar la cola de mensajes de WhatsApp (BullMQ) o cambiar la configuración de Redis. Atenuante: el puerto 6379 no está publicado fuera de Docker, por lo que hoy solo es alcanzable desde otro contenedor de la misma red.
- Solución propuesta por la herramienta: "Set password". Aplicación: añadir `--requirepass ${REDIS_PASSWORD}` al comando de Redis, guardar `REDIS_PASSWORD` en el `.env` (no versionado), configurar la conexión de BullMQ del backend con esa contraseña y actualizar el healthcheck (`redis-cli -a ... ping`).

### Hallazgo 2 (BAJO, CVSS 2.6): TCP Timestamps Information Disclosure

- Hosts: los 5 contenedores. Permite estimar cuánto tiempo lleva encendido el equipo (uptime). Solución sugerida: `net.ipv4.tcp_timestamps = 0`. En contenedores Docker esta opción depende del kernel del anfitrión; riesgo muy bajo. ¿Falso positivo? No: es el comportamiento normal de Linux, pero en contenedores revela el uptime del motor de Docker y no el de la aplicación.

### Hallazgo 3 (BAJO, CVSS 2.1): ICMP Timestamp Reply Information Disclosure (CVE-1999-0524)

- Hosts: los 5 contenedores responden a solicitudes ICMP timestamp. Solución sugerida: bloquear ICMP timestamp con un firewall. Riesgo muy bajo. ¿Falso positivo? No: la herramienta recibió la respuesta ICMP tipo 14; su impacto práctico es casi nulo.

### Información relevante (Log, sin severidad)

- Front (80/tcp): faltan cabeceras de seguridad HTTP como `Content-Security-Policy`, `Cross-Origin-Opener-Policy` y otras (el servidor de desarrollo de Vite no las envía).
- Backend (3000/tcp): sí envía cabeceras de seguridad (CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options`, etc.). Es un punto positivo. También envía `Strict-Transport-Security` por HTTP plano, donde no tiene efecto (debe servirse sobre HTTPS).
- ML (8000/tcp): muestra el banner `server: uvicorn` y le faltan cabeceras de seguridad.
- PostgreSQL (5432) y Redis (6379) detectados en la red interna.

### Limitaciones del escaneo

- No autenticado: no revisa paquetes instalados dentro de los contenedores ni la lógica de la aplicación (login, permisos, inyección SQL en formularios, etc.).
- Feeds sin actualizar en el momento del escaneo: pueden faltar vulnerabilidades publicadas después de octubre de 2026.
- Solo se probó la red interna de Docker en un PC de desarrollo, no el servidor de producción.
- Filtro QoD ≥ 70 %: se ocultan detecciones de baja confianza.
- Que no aparezcan vulnerabilidades medias no significa que la aplicación sea completamente segura.

### Respuestas a las preguntas de análisis de la prueba de seguridad

1. **¿Qué vulnerabilidades, alertas o configuraciones riesgosas identificó la herramienta?** Redis sin contraseña; TCP timestamps e ICMP timestamp activos en los 5 contenedores; y, como información, falta de cabeceras de seguridad HTTP en el front y en ML, HSTS enviado por HTTP plano en el backend y el banner `uvicorn` visible en ML.
2. **¿Qué severidad asigna a cada hallazgo?** Redis: alta (CVSS 7.5). TCP timestamps: baja (2.6). ICMP timestamp: baja (2.1). Cabeceras, HSTS y banner: informativos (Log, 0.0).
3. **¿Qué podría ocurrir si no se corrige el hallazgo más importante?** Si alguien logra ejecutar código en cualquier contenedor de la red (o si en producción el puerto 6379 queda expuesto), podría leer o borrar la cola de mensajes de WhatsApp, inyectar trabajos falsos o reconfigurar Redis para escribir archivos en el servidor. Las alertas a los avicultores dejarían de llegar o llegarían alteradas.
4. **¿Qué recomendación técnica propone la herramienta y cómo la aplicarían?** Propone *Set password*. Se aplicaría con `requirepass` en el comando de Redis, la clave en el `.env` (fuera del repositorio), la conexión de BullMQ del backend con esa clave y un nuevo escaneo para confirmar que el hallazgo desaparece.
5. **¿Que no haya más hallazgos significa que la aplicación es completamente segura?** No. El escaneo fue no autenticado, con feeds no actualizados, solo sobre la red local de Docker y sin probar la lógica de la aplicación (login, permisos, formularios). Un escáner automático también puede dar falsos negativos.

## 4. Análisis comparativo

1. **Diferencia entre prueba de carga y de seguridad.** La de carga mide cómo responde la aplicación cuando recibe muchas solicitudes (tiempos, errores, capacidad). La de seguridad busca debilidades que un atacante podría aprovechar (configuraciones, servicios expuestos, versiones vulnerables). Una pregunta es "¿aguanta?", la otra es "¿se puede abusar?".
2. **¿Segura pero lenta?** Sí. En AVISENS el front no tuvo hallazgos altos y aun así tarda unos 7 s por página en modo desarrollo. Al revés, el backend respondió en 12 ms pero depende de un Redis sin contraseña. Rendimiento y seguridad son independientes.
3. **Por qué hacerlas antes de publicar.** Porque los problemas encontrados aquí (front lento y "unhealthy", Redis sin contraseña) son baratos de corregir ahora y caros en producción: usuarios que abandonan la app o datos expuestos.
4. **Tres primeras acciones de mejora, según los resultados:** (1) poner contraseña a Redis, porque es el único hallazgo alto y está confirmado; (2) desplegar el front en modo producción con nginx y cabeceras de seguridad, porque explica los 7 s por página, el estado *unhealthy* y la falta de cabeceras, y la prueba al build estático mostró 18,7 ms; (3) repetir las pruebas con más carga, con feeds actualizados y con un escáner de aplicaciones web, porque las pruebas actuales no permiten afirmar capacidad para 50 usuarios ni seguridad completa. El detalle está en la sección 6.

## 5. Conclusiones

1. El backend de AVISENS responde rápido y sin errores bajo una carga pequeña (100/100, media 12,1 ms, máximo 24,6 ms), incluyendo la verificación de PostgreSQL y Redis.
2. El front no falla pero es lento (media 7,01 s) y Docker lo marca "unhealthy", porque corre con el servidor de desarrollo de Vite. El build de producción respondió en 18,7 ms, así que el problema es el modo de ejecución.
3. El único hallazgo alto es Redis sin contraseña (CVSS 7.5), confirmado en la configuración; su exposición está limitada a la red interna de Docker.
4. Las cabeceras de seguridad están bien en el backend pero faltan en el front y en el servicio de ML.
5. Con estos datos no se puede afirmar que AVISENS soporte 50 usuarios ni que sea completamente segura: las pruebas fueron pequeñas, locales y con un escaneo no autenticado.

## 6. Recomendaciones priorizadas

1. **Proteger Redis con contraseña (prioridad alta).** Es el único hallazgo alto, está confirmado y su corrección es sencilla (`requirepass` + variable en `.env` + conexión BullMQ). Volver a escanear para comprobar que desaparece.
2. **Desplegar el front en modo producción con nginx y cabeceras de seguridad (prioridad alta).** Resuelve a la vez la lentitud (7 s → milisegundos), el estado "unhealthy" y la falta de CSP y cabeceras similares (añadirlas en `nginx.conf`). Hacer lo mismo con ML (quitar `--reload` y ocultar el banner).
3. **Ampliar las pruebas (prioridad media).** Repetir la prueba de carga con el front en producción y tasas graduales acordadas (10, 25, 50/s) sobre endpoints de lecturas reales; repetir OpenVAS con feeds actualizados y, si es posible, autenticado; complementar con un escáner de aplicaciones web (por ejemplo OWASP ZAP) para revisar login y formularios. Mitigar TCP/ICMP timestamps en el firewall del servidor real (prioridad baja).
