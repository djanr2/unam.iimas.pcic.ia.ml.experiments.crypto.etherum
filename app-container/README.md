# Paquete de despliegue — ML Multivariate

Esta carpeta contiene todo lo necesario para levantar la aplicación completa
(backend, frontend y base de datos) con un solo comando, usando Podman. Solo
incluye los **ejecutables ya compilados** (jar de Spring Boot, build estático
de Angular y scripts SQL) — no el código fuente ni las herramientas de build
(Maven/Node) son necesarias en la máquina destino.

## Contenido

```
app-container/
├── backend/
│   └── backend-ml-multivariate.jar   # Jar ejecutable de Spring Boot
├── frontend/
│   └── browser/                      # Build estático de producción de Angular
├── database/
│   ├── 01_init_schema.sql            # Script de creación de esquema/tablas (se ejecuta automáticamente)
│   └── tables_reference/             # Copia de referencia de las tablas individuales (no se ejecuta)
├── docker/
│   ├── backend.Dockerfile
│   ├── frontend.Dockerfile
│   └── nginx.conf
├── docker-compose.yml
├── .env                               # Variables de configuración (opcional, ver nota abajo)
└── README.md
```

## Requisitos

- Podman y un proveedor de compose (`podman-compose` o `docker-compose`) instalados en la máquina. Nada más:
  no se requiere Java, Node ni PostgreSQL instalados localmente.

> **Motor de contenedores:** este README usa **Podman**, con el que se
> validaron las instrucciones. **Docker** es una opción alternativa:
> reemplaza la palabra `podman` por `docker` en los comandos
> (por ejemplo, `docker compose up --build`).

## Uso

Desde esta carpeta (`app-container/`):

```bash
podman compose up --build
```

Esto construye las imágenes de backend y frontend a partir de los ejecutables
ya incluidos, descarga la imagen oficial de PostgreSQL, inicializa la base de
datos con el esquema del proyecto y levanta los tres servicios.

Una vez arriba:

- Frontend: http://localhost:4200
- Backend (API): http://localhost:8080

Para detener todo (conserva los datos de la base de datos):

```bash
podman compose down
```

Para volver a encenderlo después, ya sin reconstruir (arranque rápido):

```bash
podman compose up -d
```

`-d` lo corre en segundo plano; si se omite, se queda mostrando los logs en
la terminal. Solo hace falta volver a usar `--build` si se reemplazan los
ejecutables dentro de `app-container/` (ver "Regenerar los ejecutables" más
abajo).

Para detener y borrar también los datos de la base de datos (reinicio limpio):

```bash
podman compose down -v
```

## Nota sobre `.env`

El archivo `.env` está versionado e incluye los valores por defecto
(`ml_multivariate_db` / `postgres` / `12345`, puertos `5432`, `8080` y `4200`).
Son credenciales de uso local, sin valor fuera de esta máquina. Además,
`docker-compose.yml` trae esos mismos valores como predeterminados, así que
`podman compose up --build` funciona igual aunque se borre el archivo. Para
personalizar algo, basta con editar `.env`.

Todos los puertos se publican solo en `127.0.0.1`: la aplicación y la base de
datos son accesibles únicamente desde la propia máquina. Si el puerto `5432`
ya está ocupado (por ejemplo, por un PostgreSQL local), cambia `DB_PORT` en
`.env` y ajusta la cadena `DSN` al inicio de `run_experiments.py`.

## Notas importantes

- **Puerto del backend (8080):** la URL del API ya quedó incluida dentro del
  build de Angular en tiempo de compilación (`http://localhost:8080`). Si se
  cambia `BACKEND_PORT` en `.env`, el frontend dejará de encontrar el backend
  a menos que se regenere el build de Angular con la nueva URL. Se recomienda
  dejar `BACKEND_PORT=8080`.
- **Credenciales de base de datos:** definidas en `.env` (`POSTGRES_USER`,
  `POSTGRES_PASSWORD`, `POSTGRES_DB`). Deben coincidir con lo que el backend
  usa por defecto (usuario `postgres`, contraseña `12345`, base de datos
  `ml_multivariate_db`); si se cambian, el backend no podrá conectarse salvo
  que también se actualicen sus variables de entorno en `docker-compose.yml`.
- **Persistencia:** los datos de PostgreSQL se guardan en un volumen
  (`db_data`), por lo que sobreviven a reinicios (`podman compose restart` /
  `podman compose up` posteriores) mientras no se use `down -v`.