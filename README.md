# Reto Final — Cazamutantes (Sala de videojuegos / Arcade)

Solución desarrollada por **Juan Esteban Soto Pérez** (SENA — Tecnólogo en Análisis y Desarrollo de Software, Ficha `3228973B`) para el reto **Cazamutantes** del bootcamp de testing.

## Descripción del dominio

- **Dominio:** Sala de videojuegos / Arcade
- **Entidad principal:** `maquina` (`nombre`, `ubicacion`, `tarifa` entre `0` y `50000`)
- **Stack:** Node.js 22, Express, PostgreSQL, Vitest, Supertest, React Testing Library y Playwright

## Estructura de pruebas e integración continua

- **`api/tests/`**: Pruebas unitarias de servicios, pruebas de dobles (mocks/stubs), contrato HTTP con Supertest e integración real con PostgreSQL mediante Knex.
- **`front/tests/`**: Pruebas de componentes (`MaquinaForm` y `App`) con React Testing Library y `user-event`.
- **`e2e/tests/`**: Pruebas de extremo a extremo y control de red/errores (`page.route`) con Playwright.
- **`.github/workflows/ci.yml`**: Pipeline de CI con servicio PostgreSQL, ejecución de pruebas de backend, frontend y E2E, y publicación de reportes.

## Ejecución local

Desde la carpeta `partida/`:

```bash
# 1. Levantar la base de datos PostgreSQL
docker compose up -d --wait db

# 2. Ejecutar tests del backend
cd api && pnpm test

# 3. Ejecutar tests del frontend
cd ../front && pnpm test

# 4. Arrancar el backend y ejecutar tests E2E
cd ../api && pnpm start
# (en otra terminal, desde partida/e2e)
cd ../e2e && pnpm test
```
