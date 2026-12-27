# Experimentos: modelos polinómicos multivariados para el cierre de ETH

Datos y configuración de los experimentos de la tesis *Evolutionary Algorithm for Polynomial Model Optimization Applied to Multivariate Analysis of Digital Assets*. Cada carpeta numerada corresponde a un dataset. Sobre cada uno, el algoritmo híbrido FAA + EGA obtiene polinomios que estiman el precio de cierre diario de Ethereum (`ETH.close`).

## Dependencias

Antes de empezar, instala lo siguiente. Los comandos de instalación son para Ubuntu (o Ubuntu en WSL2); en otras distribuciones usa el gestor de paquetes equivalente.

| Dependencia | Para qué | Versión probada | Obligatoria |
|---|---|---|---|
| **Windows con WSL2** (solo si usas Windows) | Entorno Linux donde corre Podman | WSL 2.5, Ubuntu 24.04 | Solo en Windows |
| **systemd activo en WSL2** | Podman lo necesita para la red entre contenedores | — | Solo en Windows |
| **Podman** | Ejecuta la aplicación y la base de datos en contenedores | 5.4 | Sí |
| **podman-compose** (o `docker-compose`) | Levanta los tres servicios con un comando | 1.3 | Sí |
| **dbus-user-session** | Bus de usuario de systemd, requerido por la red de Podman | — | Solo en Linux/WSL |
| **Python 3** con `venv` y `pip` | Ejecuta `run_experiments.py` | 3.13 (se requiere 3.10 o superior) | Solo para repetir las corridas |
| **Excel o LibreOffice** | Editar `experimentos-parametros.xlsx` | — | Solo para repetir las corridas |
| **Git** | Clonar el repositorio | — | Sí |
| **Conexión a internet** | La primera vez, descarga las imágenes de PostgreSQL, Nginx y Java (unos cientos de MB) | — | Sí |

Los puertos `4200`, `8080` y `5432` deben estar libres en tu máquina (si `5432` está ocupado, ver [`app-container/README.md`](app-container/README.md)).

### Instalación en Ubuntu / WSL2

En Windows, abre PowerShell como administrador, instala WSL con Ubuntu y reinicia:

```powershell
wsl --install -d Ubuntu-24.04
```

Dentro de Ubuntu, activa systemd. Edita `/etc/wsl.conf` para que contenga:

```ini
[boot]
systemd=true
```

Luego, desde PowerShell, reinicia WSL con `wsl --shutdown` y vuelve a abrir Ubuntu. Comprueba que systemd quedó activo con `ps -p 1 -o comm=` (debe responder `systemd`).

Instala las dependencias:

```bash
sudo apt update
sudo apt install -y git podman podman-compose dbus-user-session python3 python3-venv python3-pip
```

Comprueba las versiones:

```bash
podman --version
podman compose version
python3 --version
```

#### Si aparece el error `Failed to connect to bus` (WSL2)

**El problema.** Al ejecutar `podman compose up`, en WSL2 puede aparecer un error como este:

```
Error: netavark: error while applying dns entries: IO error: aardvark-dns failed to start: Failed to connect to bus: No such file or directory
Error: unable to start container ...
```

Las imágenes se construyen bien, pero los contenedores no arrancan. La causa es que Podman necesita el *bus de usuario* de systemd (el socket `/run/user/<uid>/bus`) para crear la red por la que se comunican los contenedores. En WSL2, WSLg monta su propio sistema de archivos sobre `/run/user/<uid>` y puede dejar oculto ese socket, aunque systemd esté activo y `dbus-user-session` esté instalado. Es un comportamiento de WSL2, no un error de este proyecto.

**Cómo comprobarlo.** Si el socket no existe, el problema es este:

```bash
ls -l /run/user/$(id -u)/bus
# ls: cannot access '/run/user/1000/bus': No such file or directory
```

**La solución.** Reinicia el gestor de usuario de systemd para que vuelva a crear el socket. Ejecútalo en una terminal normal de Ubuntu, porque pide tu contraseña de `sudo`:

```bash
sudo systemctl restart user@$(id -u).service
ls -l /run/user/$(id -u)/bus
```

Ahora el segundo comando debe mostrar el socket (`srw-rw-rw- … /run/user/1000/bus`). Vuelve a ejecutar `podman compose up -d --build` y los tres servicios arrancarán.

Notas:
- Probado en WSL 2.5.9 con Ubuntu 24.04 (una versión reciente de WSL); allí esta solución funcionó. Es probable que quien se tope con el error en una instalación nueva de WSL2 lo resuelva igual.
- El problema puede reaparecer después de reiniciar WSL (`wsl --shutdown`) o Windows. Si vuelve a salir el error, repite la solución antes de `podman compose up`.
- Al reiniciar el gestor de usuario pueden cerrarse los programas que dependan de él (por ejemplo, `zellij`). Guarda tu trabajo antes.

Las imágenes del proyecto usan nombres completos (`docker.io/library/...`), por lo que no necesitas configurar registros en Podman.

Clona el repositorio:

```bash
git clone https://github.com/djanr2/unam.iimas.pcic.ia.ml.experiments.crypto.etherum.git
cd unam.iimas.pcic.ia.ml.experiments.crypto.etherum
```

## Cómo empezar


> **Motor de contenedores:** este README usa **Podman**, con el que se validaron las instrucciones. **Docker** es una opción alternativa: reemplaza la palabra `podman` por `docker` en los comandos (por ejemplo, `docker compose up -d --build` y `docker exec ml-experiments-db …`).

| Quiero… | Qué hacer |
|---|---|
| **1. Ver los resultados de la tesis sin ejecutar nada** | Levanta la aplicación y carga el dump: sección [Cargar los resultados originales de la tesis](#cargar-los-resultados-originales-de-la-tesis-dump) |
| **2. Repetir los experimentos** | Levanta la aplicación (ver abajo), registra el dataset de una carpeta en la interfaz y lanza sus corridas con `run_experiments.py` (ver [Ejecutar las corridas](#ejecutar-las-corridas)) |
| **3. Usar la aplicación con mis propios datos** | Levanta la aplicación (ver abajo) y abre http://localhost:4200 |

Para levantar la aplicación (backend, frontend y base de datos):

```bash
cd app-container
podman compose up -d --build
```

Queda disponible en http://localhost:4200 (frontend), http://localhost:8080 (API) y `localhost:5432` (PostgreSQL). Todos los puertos son accesibles solo desde tu máquina. Para apagarla: `podman compose down`. Más detalles en [`app-container/README.md`](app-container/README.md).

El código fuente del backend y del frontend está en los repositorios [backend-ml-multivariate](https://github.com/djanr2/backend-ml-multivariate) y [frontend-ml-multivariate](https://github.com/djanr2/frontend-ml-multivariate). Los ejecutables de `app-container/` se compilaron a partir de ellos.

## Datos comunes a todas las carpetas

- **Fuente:** velas diarias de ETH, BTC, XRP, LTC y SOL, del 31 dic 2025 al 1 sep 2026.
- **Atributos por activo:** `high`, `low`, `volume`, `numberOfTrades`, `takerBuyBaseAssetVolume` y `close`. No se incluye `open`, porque coincide prácticamente con `close(t−1)`.
- **Instantes:** vela actual (sin sufijo) y rezagos `_1` a `_5` (t−1 a t−5), salvo en las carpetas del experimento de rezagos (09–14).
- **Variable objetivo:** siempre la **última columna**, `ETH.close`.
- **Partición cronológica:**
  - Entrenamiento + validación: 1 ene – 31 jul 2026 (212 registros). El algoritmo usa el 70% inicial para entrenar (148 registros, hasta el 28 may) y el 30% final para validar (64 registros, 29 may – 31 jul).
  - Test: 1 – 31 ago 2026 (31 registros), fuera de muestra.

## Estructura de cada carpeta

| Archivo | Contenido |
|---|---|
| `original.csv` | Serie completa (31 dic 2025 – 1 sep 2026) con los atributos y rezagos del dataset. Es la fuente de los demás archivos |
| `training-validation.csv` | Registros del 1 ene al 31 jul 2026, sin modificar. Es el archivo que se registra en el backend |
| `[NN] … .csv` | Copia idéntica de `training-validation.csv` con el nombre con que se registró en el backend |
| `test.csv` | Registros del 1 al 31 ago 2026. Lleva al final dos columnas extra, `ETH.low` y `ETH.high`, que la interfaz usa para dibujar el rango real del día. No son entradas del modelo |
| `experimentos-parametros.xlsx` | Una fila por corrida con sus hiperparámetros y semillas, y los resultados: `idTest`, `RMS_train` y `RMS_val` en escala normalizada 0–1. La hoja `Leyenda` describe el contenido. Los valores de `idDataset` e `idTest` corresponden a la instalación donde se ejecutaron los experimentos: en otro equipo, `idDataset` debe sustituirse por el id asignado al registrar el dataset, y `idTest` y los resultados se generan de nuevo |
| `run_experiments.py` | Script que lanza las corridas del Excel contra el backend (`POST /api/tests`), en lotes, y escribe los resultados en el Excel. Es reanudable |

## Carpetas

### Experimentos principales (objetivo Y = `ETH.close(t)`)

| Carpeta | ID | Activos | Entradas | Corridas |
|---|---|---|---|---|
| `01 BTC-XRP-ETH` | A | BTC + XRP + ETH | 107 | 100 |
| `02 BTC-LTC-ETH` | B | BTC + LTC + ETH | 107 | 100 |
| `03 BTC-SOL-ETH` | C | BTC + SOL + ETH | 107 | 100 |

### Controles (objetivo Y)

| Carpeta | ID | Activos | Entradas | Corridas |
|---|---|---|---|---|
| `04 ETH` | D | Solo ETH | 35 | 30 |
| `05 BTC-ETH` | E | BTC + ETH | 71 | 30 |
| `06 ETH-XRP` | H | ETH + XRP (sin BTC) | 71 | 30 |
| `07 ETH-LTC` | I | ETH + LTC (sin BTC) | 71 | 30 |
| `08 ETH-SOL` | J | ETH + SOL (sin BTC) | 71 | 30 |

Junto con A, B y C forman un diseño factorial: con o sin BTC, y con o sin un tercer activo.

### Estimación a un paso (objetivo Y+1 = `ETH.close(t+1)`)

Son las subcarpetas `y+1` de las carpetas 01, 02 y 03. Tienen las mismas entradas que su carpeta madre, y el objetivo es el cierre del día siguiente. No incluyen `original.csv`, porque se generan a partir del de la carpeta madre.

| Carpeta | ID | Activos | Entradas | Corridas |
|---|---|---|---|---|
| `01 BTC-XRP-ETH/y+1` | A+1 | BTC + XRP + ETH | 107 | 100 |
| `02 BTC-LTC-ETH/y+1` | B+1 | BTC + LTC + ETH | 107 | 100 |
| `03 BTC-SOL-ETH/y+1` | C+1 | BTC + SOL + ETH | 107 | 100 |

En estos `test.csv`, las columnas extra `ETH.low` y `ETH.high` contienen los límites de la vela objetivo (t+1).

### Experimento de rezagos (objetivo Y)

Son los mismos datos que D y A, B y C, pero con menos rezagos: solo la vela actual (`lag0`) o la vela actual y el día anterior (`lag1`).

| Carpeta | ID | Activos | Rezagos | Entradas | Corridas |
|---|---|---|---|---|---|
| `09 ETH-lag0` | D0 | Solo ETH | t | 5 | 30 |
| `10 ETH-lag1` | D1 | Solo ETH | t, t−1 | 11 | 30 |
| `11 BTC-XRP-ETH-lag0` | A0 | BTC + XRP + ETH | t | 17 | 100 |
| `12 BTC-XRP-ETH-lag1` | A1 | BTC + XRP + ETH | t, t−1 | 35 | 30 |
| `13 BTC-LTC-ETH-lag0` | B0 | BTC + LTC + ETH | t | 17 | 100 |
| `14 BTC-SOL-ETH-lag0` | C0 | BTC + SOL + ETH | t | 17 | 100 |

## Configuración de las corridas

Todas las carpetas usan la **misma lista de combinaciones de hiperparámetros y semillas** (diseño pareado). Los datasets de 100 corridas usan las 100 combinaciones, y los de 30 corridas, las 30 primeras. Así, las diferencias entre carpetas se deben al conjunto de variables y no a la configuración del algoritmo.

| Parámetro | Valor |
|---|---|
| `numTerm` | 9 (fijo) |
| `powerL` | 3–6 (grado máximo L = 5, 7, 9, 11) |
| `numGeneration` | 15–50 |
| `numIndividual` | 20–50 |
| `crossRate` | 0.6–1.0 |
| `mutationRate` | 0.1–0.7 |
| `quasiMinmax` / `trainingRate` / `regularizationFactor` | 0.0 / 70 / 1e-7 |
| `seedDataset` | 20260101 (no altera la partición, que es cronológica) |
| `seedEga`, `seedFaa` | Enteros distintos por corrida, en ±2^47 |

Las combinaciones se generaron por muestreo Latin Hypercube con semilla maestra fija, por lo que son reproducibles.

## Ejecutar las corridas

Con la aplicación levantada (ver [Cómo empezar](#cómo-empezar)):

1. Abre http://localhost:4200 y registra el dataset de la carpeta (el archivo `[NN] … .csv`). Anota el `idDataset` que le asigna la aplicación.
2. En `experimentos-parametros.xlsx` de esa carpeta, sustituye la columna `idDataset` por ese id. Deja vacías `idTest`, `RMS_train` y `RMS_val`: se generan de nuevo.
3. Instala las dependencias de Python, preferiblemente en un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate        # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

4. Cierra el Excel y lanza las corridas desde la carpeta del dataset:

```bash
cd "01 BTC-XRP-ETH"
python3 run_experiments.py Sweep_100 10
```

El primer argumento es la hoja del Excel y el segundo, el tamaño del lote. El script se conecta a la API en `localhost:8080` y a PostgreSQL en `localhost:5432` (ambos definidos al inicio del script), y puede reanudarse si se interrumpe. Cada corrida tarda un tiempo apreciable y el backend ejecuta 4 a la vez, por lo que las 100 corridas de un dataset pueden llevar horas.

## Cargar los resultados originales de la tesis (dump)

La carpeta `dumps/` contiene un respaldo de PostgreSQL con **todos los experimentos de la tesis ya ejecutados** (`ml_multivariate_db_2026-12-26.dump`, 4.3 MB): datasets, 1140 corridas, individuos, términos, pronósticos y tuplas. Cargarlo permite consultar y graficar los resultados en la aplicación sin volver a ejecutar las corridas.

**Requisito:** Podman con compose. Ejecuta todo desde la carpeta `app-container/`.

**1. Levanta una base de datos vacía.** Si ya habías usado la aplicación y tienes datos propios, bórralos primero (`podman compose down -v` elimina el volumen de la base). El dump solo se puede cargar en tablas vacías.

```bash
cd app-container
podman compose up -d --build
```

Al arrancar por primera vez, la base crea el esquema automáticamente. Espera a que esté lista antes de continuar (el comando termina cuando responde):

```bash
until podman exec ml-experiments-db pg_isready -h 127.0.0.1 -U postgres -d ml_multivariate_db -q; do sleep 2; done
```

**2. Agrega temporalmente tres columnas.** El dump se generó con una versión anterior del esquema, cuya tabla `test` tenía las columnas `hash`, `minmax_error` y `rms_error` (todas vacías, `NULL`). Se agregan para poder restaurar y se quitan al final:

```bash
podman exec ml-experiments-db psql -U postgres -d ml_multivariate_db -c \
  "ALTER TABLE test ADD COLUMN hash bytea, ADD COLUMN minmax_error numeric(20,9), ADD COLUMN rms_error numeric(20,9);"
```

**3. Restaura los datos.**

```bash
podman cp ../dumps/ml_multivariate_db_2026-12-26.dump ml-experiments-db:/tmp/dump.dump
podman exec ml-experiments-db pg_restore -U postgres -d ml_multivariate_db \
  --data-only --disable-triggers --exit-on-error /tmp/dump.dump
podman exec ml-experiments-db rm /tmp/dump.dump
```

`--data-only` conserva el esquema creado por la aplicación. También restaura los contadores de los identificadores (seriales), de modo que los experimentos nuevos continúan la numeración sin chocar con los originales.

**4. Quita las columnas temporales.**

```bash
podman exec ml-experiments-db psql -U postgres -d ml_multivariate_db -c \
  "ALTER TABLE test DROP COLUMN hash, DROP COLUMN minmax_error, DROP COLUMN rms_error;"
```

**5. Verifica.** Los conteos deben coincidir con `dumps/conteos_windows.txt`:

```bash
podman exec ml-experiments-db psql -U postgres -d ml_multivariate_db -c \
  "SELECT 'dataset' t, count(*) FROM dataset UNION ALL SELECT 'dataset_record', count(*) FROM dataset_record
   UNION ALL SELECT 'test', count(*) FROM test UNION ALL SELECT 'ppmz', count(*) FROM ppmz
   UNION ALL SELECT 'individual', count(*) FROM individual UNION ALL SELECT 'term', count(*) FROM term
   UNION ALL SELECT 'forecast', count(*) FROM forecast UNION ALL SELECT 'tuple', count(*) FROM tuple;"
```

| Tabla | Filas |
|---|---|
| `dataset` | 17 |
| `dataset_record` | 3604 |
| `test` | 1140 |
| `ppmz` | 1140 |
| `individual` | 2280 |
| `term` | 20256 |
| `forecast` | 527 |
| `tuple` | 241680 |

Para comprobar los seriales, el `last_value` de cada secuencia debe ser igual al id máximo de su tabla (por ejemplo, `test_id_test_seq` = 2863):

```bash
podman exec ml-experiments-db psql -U postgres -d ml_multivariate_db -c \
  "SELECT (SELECT max(id_test) FROM test) AS max_id_test, last_value, is_called FROM test_id_test_seq;"
```

> No pruebes los seriales insertando filas, ni siquiera dentro de una transacción que luego revises: `nextval` no se revierte y dejaría huecos en la numeración.

Después abre http://localhost:4200 y los experimentos aparecerán en la aplicación.

Con el dump cargado, los `idDataset` e `idTest` de los `experimentos-parametros.xlsx` coinciden con los de la base (por ejemplo, el dataset `[01]` tiene `idDataset` 174 y sus 100 corridas tienen `idTest` 1724–1823), así que puedes cruzar cada fila del Excel con los resultados de la aplicación. Si en cambio quieres **repetir** las corridas, ve a [Ejecutar las corridas](#ejecutar-las-corridas): ahí debes registrar el dataset de nuevo y borrar `idTest`, `RMS_train` y `RMS_val`.

## Notas

- En los archivos `training-validation.csv` de Y+1, el objetivo de la última fila (31 jul) es el cierre del 1 de agosto, que pertenece al periodo de test.
- No abras y guardes los CSV con Excel: redondea las columnas con notación científica (por ejemplo, volúmenes de XRP) a 3 cifras significativas. Si hace falta, se regeneran recortando `original.csv` por fechas.
- `run_experiments.py` requiere el backend de la aplicación y su base de datos PostgreSQL. La URL de la API y la cadena de conexión están definidas al inicio del script.
