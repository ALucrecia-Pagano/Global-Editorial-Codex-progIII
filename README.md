![Vista previa de Editorial Codex](docs/social-preview.png)

# Librería Editorial Codex · Global de Programación III

Librería web que conecta el frontend del primer parcial (HTML, CSS y JavaScript nativos) con la API del TP de los capítulos 1 a 4 (FastAPI + PostgreSQL), servida con Nginx y desplegada en Easypanel.

## Stack
- Frontend: HTML5, CSS3 y JavaScript nativo, servido con Nginx.
- Backend: Python 3.12, FastAPI, SQLModel/SQLAlchemy async y Alembic.
- Base de datos: PostgreSQL con driver asyncpg.
- Despliegue: Docker y Easypanel, con Nginx como reverse proxy de `/api/`.

## Datos del grupo
- Materia: Programación III — Tecnicatura Universitaria en Programación, UTN FRM
- Comisión: 4
- Profesores: Giuliano Espejo y Matías Torres
- Grupo: Editorial Codex
- Integrantes: Liendo Mateo, Avila Lucas, García Juan, Pagano Amanda, Valentini Tiziano
- URL pública: https://editorial-codex.a2qkmo.easypanel.host/

> Nota: la demo desplegada en Easypanel estuvo disponible durante la cursada y puede no estar activa al momento de consultarla.

## Estructura del repositorio
```text
├── frontend/    # Nginx, Dockerfile, default.conf.template, env.example y carpeta public/
├── backend/     # API FastAPI, modelos SQLModel, migraciones Alembic y seed
├── docs/        # Consigna del examen global en Markdown y PDF
├── evidencia/   # Resultados de los casos G-01 a G-07 sobre la URL pública
├── herramientas/ # Script de carga del catálogo de demostración por API
├── openspec/    # Especificaciones y changes del flujo OpenSpec
├── CHANGES.md   # Mapa de personas, tabla resumen y fichas de changes (CH-01 a CH-06)
├── DEPLOY.md    # Registro del despliegue en Easypanel
└── AGENTS.md    # Reglas de desarrollo, arquitectura y convenciones del equipo
```

## Arquitectura y funcionamiento
El navegador solo habla con Nginx. Nginx sirve la carpeta `public/` y reenvía las peticiones a `/api/` hacia el backend mediante la variable de entorno `API_UPSTREAM`, evitando problemas de CORS. Todo pedido pasa por el cliente centralizado `frontend/public/js/api.js`.

## Cómo correrlo en local

### Backend
Desde la carpeta `backend/`:
1. Crear una base de datos nueva en PostgreSQL.
2. Copiar `env.example` a `.env` y completar `DATABASE_URL=postgresql+asyncpg://usuario:contraseña@localhost:puerto/base` sin subirlo al repo.
3. Crear y activar el entorno virtual:
   ```bash
   python -m venv .venv
   # Git Bash (Windows): source .venv/Scripts/activate
   # PowerShell (Windows): .venv\Scripts\Activate.ps1
   # Linux/macOS: source .venv/bin/activate
   ```
4. Instalar dependencias, migrar y sembrar:
   ```bash
   pip install -r requirements.txt
   alembic upgrade head
   python -m scripts.seed
   ```
5. Iniciar la API:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

### Frontend
Desde la carpeta `frontend/` con Docker Desktop iniciado:
```bash
docker build -t libreria-frontend .
docker run --rm --name libreria-frontend -p 127.0.0.1:8080:80 -e API_UPSTREAM=host.docker.internal:8000 libreria-frontend
```
Abrir `http://127.0.0.1:8080` y comprobar `http://127.0.0.1:8080/api/health/ready`.
Aviso: al probar cambios del front, recargar con `Ctrl+Shift+R`.

## Datos de prueba
El seed carga datos ficticios (1 cliente, 2 libros y 1 venta) y rechaza una base que ya tenga registros.

Después del seed, cargar el catálogo de demostración (editoriales, géneros, autores y 10 libros, total 12 libros) a través de la API con:
```bash
python herramientas/cargar_catalogo.py --base http://127.0.0.1:8080/api
```
El script es idempotente (correrlo dos veces no duplica nada) y también acepta la URL pública: `--base https://<dominio>/api`.

## Decisiones técnicas
- Selectores: los selectores de clientes y autores usan los listados `GET /clientes/` y `GET /autores/` (la consigna pide documentar esta elección).
- Persistencia: el borrador de la venta vive en memoria y `localStorage` solo guarda el tema y el estado de la barra lateral.
- Importes: los importes confirmados salen siempre de la respuesta de la API.
- Stock: como indica la consigna, el stock es un dato del catálogo; registrar una venta no lo descuenta.
- Paginación: el catálogo pide 8 libros por página (`limit=8` y `offset`), así con los 12 libros de demostración se puede avanzar de página. El historial pide 10 ventas por página.
- Portadas: no se suben desde la página. Son archivos del frontend en `assets/img/portadas/`, nombrados por ISBN (`{isbn}.webp`); si un libro no tiene archivo, se muestra `portada-fallback.svg`.
- Caché del navegador: los `<link>` y `<script>` de `index.html` llevan `?v=AAAAMMDD`. Cada vez que cambia un CSS o JS se sube ese número para que los navegadores bajen la versión nueva.
- Sinopsis: las sinopsis son contenido de presentación del frontend (`js/sinopsis.js`, por ISBN), igual que las portadas; la API no tiene campo de descripción y el backend no se modifica. Si un libro no tiene sinopsis, la sección no se muestra.
- Animaciones: en pantallas de 768 px o más, el detalle se abre como un libro 3D (`css/catalogo.css`, `js/catalogo.js`); en el celular se muestra directamente la tarjeta, porque el libro abierto no entra en la pantalla. Además, el título "Codex" tiene una estela de polvo dorado (`js/titulo-magico.js`) y los destellos son partículas en `<canvas>` (`js/destellos.js`). Todas respetan `prefers-reduced-motion: reduce` (sin giros, sin crecimiento ni destellos).

## Estado de los changes
| Change | Nombre | Estado |
|---|---|---|
| CH-01 | `imagen-frontend` | Hecho |
| CH-02 | `primer-despliegue-easypanel` | Hecho |
| CH-03 | `catalogo-y-detalle` | Hecho |
| CH-04 | `altas-libros-y-clientes` | Hecho |
| CH-05 | `ventas-e-historial` | Hecho |
| CH-06 | `verificacion-y-entrega` | Hecho |

La evidencia de los casos G-01 a G-07 está en `evidencia/casos-G.md`. Para consultar el alcance de cada change, ver `CHANGES.md`.

## Cómo se trabaja
OpenSpec por change, una rama por change y Pull Request a `main`; los ajustes chicos de documentación o estilo posteriores se integraron directo en `main`. Ver `CHANGES.md` ("Cómo arrancar tu change") y `AGENTS.md`.

## Repositorios de origen
- Frontend del primer parcial: https://github.com/ALucrecia-Pagano/primer-parcial-libreria-frontend
- Backend (TP de capítulos 1 a 4 en `despliegue/`): https://github.com/ALucrecia-Pagano/Parcial-libreria-backend
