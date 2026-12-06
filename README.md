# Observatorio de actividad sísmica

Sistema de datos de extremo a extremo que recoge terremotos de todo el mundo casi en tiempo real, los valida, los guarda en una base de datos, los sirve con una API y los muestra en un panel web y en un cuadro de mando analítico. Se compara siempre con un año completo de referencia.

> Proyecto del Curso de Especialización en IA y Big Data (CPIFP Alan Turing, Málaga) · Autor: **Daniel Meléndez Loreto**.
> ¿Evalúas el módulo? El informe completo, ordenado según la rúbrica, está en [`INFORME-EVALUACION.md`](INFORME-EVALUACION.md).

## Qué problema resuelve

Responde a una pregunta concreta: **¿dónde se está registrando actividad sísmica y cómo se compara con un periodo histórico equivalente?** Para ello integra tres fuentes (el feed en vivo de USGS, el histórico completo de 2025 con 18.302 terremotos de magnitud 4 o más y un catálogo de 177 países) y deja claro, en cada cifra, con qué se compara y qué limitaciones tiene.

## Demo

| Qué | Dónde |
|---|---|
| Cuadro de mando analítico, interactivo (filtros y mapa) | https://danielml84.github.io/proyecto-observatorio-sismico/ |
| Cuaderno ejecutado, para leer | https://danielml84.github.io/proyecto-observatorio-sismico/cuaderno.html |
| Panel web con datos reales (Angular) | https://adorable-zabaione-a69bde.netlify.app/ |
| Vídeo de 5 minutos | https://youtu.be/FvaT1kmd_wQ |

> **Estado:** las páginas son una **copia del 06/12/2026**. La base de datos y la API en vivo no están encendidas de forma permanente. El cuadro de mando y el cuaderno tienen además una copia en Netlify: [cuadro de mando](https://unrivaled-chaja-08c584.netlify.app/) · [cuaderno](https://unrivaled-chaja-08c584.netlify.app/cuaderno.html).

| Panel web | Cuadro de mando analítico |
|---|---|
| ![Panel con datos reales](docs/evidencias/fase9-bloque1-normal.png) | ![Cuadro de mando](docs/practica-acceso-seguro/imagenes/cuadro-de-mando.png) |

![Mapa de epicentros del periodo en vivo](docs/practica-acceso-seguro/imagenes/mapa-epicentros.png)

## Arquitectura

```mermaid
flowchart LR
    A["USGS feed GeoJSON<br/>(cada 60 s)"] --> B["Productor<br/>Python"]
    B --> C[("Kafka")]
    C --> D["Consumidor Python<br/>validación e idempotencia"]
    H["USGS histórico 2025<br/>(API FDSN)"] --> E
    D --> E[("PostgreSQL")]
    E --> F["API<br/>FastAPI"]
    F --> G["Panel<br/>Angular + Leaflet"]
    E -. "túnel SSH · usuario de solo lectura" .-> I["Cuaderno Jupyter + Plotly<br/>Metabase"]
```

## Qué incluye

**1. Sistema de datos en tiempo real**
- Productor en Python que consulta el feed cada 60 s y publica solo lo nuevo o revisado, con reintentos ante errores de red.
- Cola Kafka (KRaft) y consumidor **idempotente**: el mismo mensaje dos veces no duplica datos, y una versión antigua tardía no pisa a una más nueva.
- PostgreSQL con tabla de hechos, dimensiones e historial de versiones; el país se asigna por punto en polígono.
- API REST con FastAPI (filtros, paginación, estadísticas y estado del sistema) y panel Angular con mapa, tabla y gráficos.

**2. Calidad del dato y pruebas**
- Reglas de validación en el consumidor; lo que falla va a una tabla de **cuarentena** con su motivo y el mensaje original.
- Las 6 dimensiones de calidad medidas con SQL, con tabla de antes y después de cada acción.
- 11 pruebas de aceptación ejecutadas, con datos sintéticos siempre marcados (`PRUEBA-…`) y reproducción histórica acelerada.

**3. Acceso seguro y analítica**
- Copia de la base de datos en un servidor intermedio (bastión) en AWS EC2, restaurada desde un volcado **cifrado con GPG** (cifrado asimétrico) y accesible solo por **túnel SSH** con clave y con un usuario de **solo lectura**.
- Cuaderno Jupyter (SQLAlchemy, pandas, Plotly) con KPIs frente a 2025, filtros interactivos por magnitud y zona, y un mapa de epicentros; Metabase para el cuadro de mando sin código.

## Resultados

1. **El pico de julio y agosto de 2025 se concentra en Kamchatka**, tras el terremoto de magnitud 8,8 del 29/07/2025. Por eso la media diaria de 2025 (50,14) está inflada; sin esa zona baja a 39,25.
2. **Sin filtro de magnitud, el recuento por país mide sobre todo dónde hay más sensores:** el 75,1 % de los terremotos sin filtro caen en EE. UU., frente al 3,3 % con magnitud 4 o más.
3. **En las 24 h analizadas, el recuento está en la parte baja del rango de 2025, pero no es excepcional** (mediana de 43 por día; el feed en vivo quedó corto en 3 de 28 frente al catálogo oficial).
4. **En el cuaderno, del 31/10 al 22/11/2026:** mediana de 23 terremotos al día frente a 43 en 2025, y el mayor fue de magnitud 6,9 (Perú) frente a 8,8. Es una comparación orientativa: el sistema no estuvo encendido las 24 h.

Ninguna es una predicción ni una evaluación de riesgo. El detalle con cifras, filtros y limitaciones está en [`docs/memoria.md`](docs/memoria.md).

## Decisiones técnicas medidas

Mediciones en el equipo del autor, mediana de 5 repeticiones ([`medir.py`](backend/src/medir.py)):

| Decisión | Mejora medida |
|---|---|
| Diccionario en el productor en vez de lista para buscar versiones publicadas | ≈23.000× |
| Índice en PostgreSQL para buscar por id (hasta 3 millones de filas) | ≈2.000× |
| Índice espacial (STRtree) para asignar el país | ≈8× |

Coste estimado de mantener el sistema: ≈46 € al mes (hardware, electricidad y mantenimiento; hay supuestos declarados en la memoria).

## Limitaciones conocidas

- La exactitud de los datos no es verificable; solo se contrastaron recuentos con el catálogo de USGS.
- Una parada de más de 24 h deja un hueco que el sistema no detecta solo.
- El feed en tiempo real no es completo al instante (25 en el feed, 27 en la base y 28 en el catálogo en una comprobación).
- Las fronteras están simplificadas (escala 1:110M): un terremoto costero puede quedar sin país.
- Las mediciones son de un solo equipo y la cifra para 100 millones de registros es una extrapolación lineal, no una medida.

## Cómo se ha construido

Con ayuda de IA (Claude, de Anthropic) como herramienta: el autor decide, comprueba y hace los commits; la IA explica, propone y genera. Cada decisión queda documentada en el [Anexo A de la memoria](docs/memoria.md) y el proceso, en la [bitácora](docs/bitacora.md). El panel parte de una base proporcionada en el curso y se amplió; el resto es desarrollo propio.

## Cómo ejecutarlo

1. Copia `.env.example` a `.env` y cambia la contraseña (el `.env` real no se sube a Git).
2. Desde la raíz: `docker compose up -d` levanta Kafka, PostgreSQL, productor, consumidor y API. La API queda en http://localhost:8000 (documentación en `/docs`).
3. Panel: en `frontend/`, `npm start` y abre http://localhost:4200.

Versiones, carga del histórico, túnel y pruebas, paso a paso: [`INFORME-EVALUACION.md`](INFORME-EVALUACION.md#1-requisitos-y-versiones).

## Estructura

| Ruta | Contenido |
|---|---|
| `backend/` | Productor, consumidor, validación, geografía, API, mediciones y pruebas (Python) |
| `sql/` | Esquema de PostgreSQL |
| `frontend/` | Panel Angular + Leaflet |
| `analisis/` | Notebook de exploración y consultas de calidad |
| `docs/practica-acceso-seguro/` | Cuaderno de análisis, cuadro de mando publicado, bastión AWS, Jupyter y Metabase |
| `docs/` | Memoria, bitácora, roadmap y evidencias |

## Tecnologías

Python 3.12 · Apache Kafka 4 · PostgreSQL 17 · FastAPI · Angular 20 · Leaflet · Docker Compose · AWS EC2 · SSH · GPG · ngrok · Netlify · Jupyter · pandas · SQLAlchemy · Plotly · Metabase.

## Fuentes y licencias

Datos sísmicos: USGS Earthquake Hazards Program (feed GeoJSON y API FDSN). Fronteras: Natural Earth (dominio público). Mapa base: © OpenStreetMap contributors.
