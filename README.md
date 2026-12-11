# Nébula Burger Cloud — Proyecto Final de Servicios Cloud

**Caso académico ficticio:** Nébula Burger es una marca creada para esta demostración. No representa ni afirma relación con un restaurante real. El diseño, datos y configuración deben ser adaptados y verificados por el equipo.

Arquitectura demostrativa para una plataforma de pedidos de restaurante usando React, Node.js, PostgreSQL, Docker Compose, Prometheus y Grafana.

> **Estado y alcance:** este repositorio contiene una implementación de referencia ejecutable en entorno local/simulado. La arquitectura de Google Cloud descrita en el informe es una propuesta de producción; no se afirma que exista un despliegue cloud real.

## Arquitectura

- `web`: frontend React servido por Nginx.
- `api`: API REST Express con endpoint de salud y métricas Prometheus.
- `db`: PostgreSQL en red privada Docker, con volumen persistente.
- `prometheus`: recolección de métricas de la API.
- `grafana`: panel para visualizar métricas.

## Requisitos

- Docker Desktop actualizado (Windows/macOS/Linux).
- Git (para publicar el repositorio).
- Puertos libres: 8080, 3000, 9090 y 3001.

## Ejecutar

1. Copiar `.env.example` a `.env`.
2. Desde esta carpeta ejecutar:

```bash
docker compose up -d --build
docker compose ps
```

3. Abrir:
   - Web: http://localhost:8080
   - API health: http://localhost:3000/health
   - API métricas: http://localhost:3000/metrics
   - Prometheus: http://localhost:9090
   - Grafana: http://localhost:3001 (usuario `admin`, contraseña `admin123`)

## Pruebas rápidas

```bash
curl http://localhost:3000/health
curl http://localhost:3000/api/products
curl http://localhost:3000/metrics
```

Para verificar persistencia: crear productos de prueba con la API, reiniciar los contenedores (`docker compose restart`) y consultar de nuevo.

Para una prueba controlada de tolerancia a fallos: detener la API (`docker compose stop api`), comprobar que `/health` deja de responder y restaurarla (`docker compose start api`). El reinicio automático `unless-stopped` permite recuperar el servicio tras una salida del proceso/daemon, pero **no equivale a alta disponibilidad multi-zona**.

## Credenciales

Las credenciales de `.env.example` son solo para laboratorio. Cambiar todas antes de cualquier despliegue público. No subir `.env` al repositorio.

## Estructura

```text
.
├── docker-compose.yml
├── .env.example
├── web/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── src/
├── api/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── database/init.sql
├── monitoring/prometheus.yml
└── docs/architecture.md
```

## Publicar en GitHub

```bash
git init
git add .
git commit -m "feat: infraestructura cloud de Nébula Burger"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/nebula_burger-cloud.git
git push -u origin main
```

Antes de `git add`, confirmar que `.env` no está siendo incluido: `git status`.

## Evidencias que debes capturar

1. `docker compose ps` con los cinco servicios activos.
2. Página web abierta en `localhost:8080`.
3. Respuesta JSON de `/health`.
4. Prometheus con la métrica `http_requests_total`.
5. Dashboard de Grafana.
6. Prueba de caída y recuperación de la API.
7. Repositorio GitHub público con los archivos.

## Limitaciones conocidas

- El catálogo inicial se sirve desde la API y no es todavía un sistema completo de pedidos.
- La autenticación administrativa, pasarela de pago y validación de pagos no forman parte de esta demostración cloud.
- Para producción se requiere TLS, secretos gestionados, copias de seguridad verificadas, alertas, escalado y redundancia regional.
