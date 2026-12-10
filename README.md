# Auditoría de rendimiento y seguridad – AVISENS

Autor: Carlos Andrés Cordoba Luna

Programa ADSO · SENA Cauca (CTPI) · Ficha 3229446 · Diciembre de 2026

Aplicación evaluada: AVISENS (dashboard IoT para galpones avícolas), aplicación propia.

## Contenido
- `documento/informe-tecnico.pdf` – informe técnico (y su fuente `informe-tecnico.md`).
- `evidencias/carga/vegeta-results.json` – resultados de Vegeta (API y front) en un solo JSON.
- `evidencias/carga/` – reportes, JSON e histogramas de Vegeta (API `/health/ready` y front), más el intento con 403 y una prueba inicial al build estático.
- `evidencias/seguridad/` – `informe-openvas.pdf` y `informe-openvas.xml` del escaneo, y el registro del primer intento fallido.

Herramientas: Vegeta (carga) y OpenVAS/Greenbone (seguridad).
No hay credenciales, tokens ni datos privados en este repositorio.
