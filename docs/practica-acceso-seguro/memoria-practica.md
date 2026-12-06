# Memoria · Práctica de acceso seguro (decisiones)

Archivo propio de la práctica. No sustituye a `docs/memoria.md` del proyecto original.
Cada decisión indica de dónde sale: clase del profesor, decisión mía o prueba hecha (ver `bitacora.md`).

## Anexo A · Decisiones

| # | Decisión | Motivo | Origen |
|---|---|---|---|
| 1 | PostgreSQL nunca se expone a internet | Una base de datos abierta es un blanco de ataques; `ngrok tcp 5432` está prohibido | Clase 26/11 |
| 2 | Bastión en una EC2 de AWS | Es la única puerta de entrada y se puede vigilar | Pedido por el profesor |
| 3 | Una sola EC2 (opción A) | Más simple. La opción B (dos EC2) queda como ampliación | Decisión mía (sesión 3) |
| 4 | Security group: SSH solo desde mi IP (/32) | Reduce quién puede intentar entrar | Sesión 3 |
| 5 | Par de claves ed25519 creado en mi PC, solo la pública a AWS | La privada no sale de mi equipo | Clase 26/11 y sesión 3 |
| 6 | Verificar la huella ED25519 del servidor en la primera conexión | Para no conectarme a un servidor suplantado | Clase 26/11 y sesión 3 |
| 7 | PostgreSQL 17-alpine en el bastión, publicado solo en 127.0.0.1 | Misma versión que el proyecto; un pg_dump de versión más nueva puede no restaurarse en una más antigua | Sesión 3 |
| 8 | Acceso con túnel SSH (-L 5433:127.0.0.1:5432) | La base solo se alcanza a través del túnel cifrado | Sesión 3 |
| 9 | Usuario lector con dos capas (GRANT SELECT y default_transaction_read_only) | Mínimo privilegio; cada capa funciona por separado (probado) | Sesión 3 |
| 10 | Copia con pg_dump -Fc y cifrado GPG asimétrico | La clave privada nunca sale del bastión; solo viaja la pública | Sesión 3 |
| 11 | Contraseñas pedidas con read -s o getpass | No quedan escritas en comandos, scripts ni chat | Sesión 3 |
| 12 | Cuadro de mando descriptivo, sin KPIs ni objetivos, con M>=4 | Solo representar los datos que ya tenemos; el programa ya filtra M>=4 | Decisión mía (28/11) |
| 13 | Metabase en local, leyendo la base del bastión por el túnel con lector | Reutiliza lo hecho y no depende de la memoria de la EC2. Contra: solo se ve en mi PC y exige PC, túnel y lab encendidos | Clase 30/11 (da igual local o AWS) y decisión mía |
| 14 | Parar la instancia (Stop, nunca Terminate) al terminar | Stop conserva el disco; Terminate lo elimina. La IP cambia al arrancar | Sesión 3 |
| 15 | Nunca ejecutar docker compose down -v | Borra los volúmenes con los datos | Regla del proyecto |
| 16 | Metabase v0.65.7.4 con su propia base PostgreSQL (`metabase-db`), puerto 3000 solo en 127.0.0.1 | Metabase guarda usuarios, preguntas y dashboards en una base propia, distinta de la analizada; el puerto no se expone a la red | Sesión 5 (comprobado) |
| 17 | Metabase llega al túnel con `host.docker.internal:5433` | Docker Desktop en Windows ve el puerto del túnel abierto en el PC | Sesión 5 (probado con un contenedor psql y en Metabase) |
| 18 | Un modelo de Metabase en vez de una vista de PostgreSQL | `lector` es de solo lectura y no puede crear vistas; el modelo no toca la base | Decisión mía (sesión 5) |
| 19 | Histograma en SQL nativo con `generate_series` | El constructor dio «Types are incompatible» (causa sin confirmar) y faltaba el tramo vacío 8,0 | Sesión 5 |
| 20 | Top 10 en barras horizontales y gráficas en un solo azul | Nombres largos y todas las cifras visibles; el color distinto no debe sugerir categorías distintas | Sesiones 10 y 11 de clase y sesión 5 |
| 21 | Ajustes de visualización en la pregunta guardada, no en el editor de la tarjeta | El editor de la tarjeta convertía el Top 10 a barras verticales | Sesión 5 (comprobado) |
| 22 | Guardar el dashboard también como PDF en `metabase/` | Las preguntas y el dashboard viven en el volumen de Metabase, no en Git | Decisión mía (sesión 5) |
| 23 | Entrega del jueves 03/12: cuaderno Colab/Jupyter con KPIs, gráficas y resumen de datos (tablas) conectado a la base del proyecto | Apartado nuevo del profesor; es lo prioritario | Profesor, 01/12 |
| 24 | MCP con un agente: ampliación opcional, empezando por el de Metabase | El profesor lo planteó como ampliación; el de Metabase no obliga a dar escritura sobre la base real | Profesor y decisión mía (01/12) |
| 25 | No dar escritura a un agente sobre la base real; si hacen falta vistas, usuario aparte con permisos solo en un esquema propio | Mantener el mínimo privilegio de `lector` | Decisión mía (01/12), propuesta sin probar |
| 26 | Rotular los 3 indicadores como KPI sin objetivos inventados | El profesor usa la palabra KPI; no sabemos si exige objetivos | Decisión mía (01/12), por confirmar |
| 27 | Entrega por capas: página web pública + cuaderno HTML + enlace en directo opcional | No hay enunciado; así cubre «lo ve» y «lo ejecuta» | Decisión mía con Daniel (01/12) |
| 28 | Publicar el dashboard como HTML Plotly interactivo en Netlify | Un compañero lo hizo así y de segunda mano el profesor acepta cualquier técnica; el HTML se puede manipular (zoom, hover) | Información de segunda mano (01/12) |
| 29 | Jupyter y ngrok en contenedores, con login de Google y lista de correos (`policy.yml` fuera de Git, plantilla en Git) | Pedido del 26/11 y evita exponer nada sin login; los secretos no entran en el repositorio | Clase 26/11 y decisión mía (01/12) |
| 30 | Diseño del dashboard según las sesiones 10 y 11 (cuadrícula, pocos gráficos, valores sobre las barras, un solo azul) | Es el criterio de la propia asignatura | Sesiones 10 y 11 del profesor |
| 31 | Quitar la columna «Tipo» de la tabla de los 10 mayores | Los 10 son `mww` (comprobado), una columna sin variación no informa; queda en el subtítulo | Decisión mía a petición de Daniel (01/12) |
| 32 | No publicar el nombre real de la clave SSH ni el usuario en el cuaderno | Reduce pistas para un atacante; el profesor no los necesita | Decisión de Daniel (01/12) |
| 33 | Subir siempre la carpeta `entrega-web` completa al mismo proyecto de Netlify | Cada deploy sustituye el sitio entero; así la URL no cambia | Comprobado (01/12) |
| 34 | Escribir en el cuaderno objetivo y audiencia (divulgación; no es herramienta de alerta) | La rúbrica los pide por escrito; el objetivo es comparar la actividad reciente con 2025 | Rúbrica del profesor (03/12) y decisión mía, por confirmar |
| 35 | Escribir 5 conclusiones, la primera con la limitación de los datos en vivo | La rúbrica pide 3 o más; la comparación con 2025 es orientativa porque el sistema no estuvo encendido las 24 h | Rúbrica del profesor (03/12) |
| 36 | Publicar también el `.ipynb` en el mismo sitio de Netlify | Entrega pide «cuaderno ejecutado»; el enlace sirve el HTML y el `.ipynb` | Decisión mía con Daniel (03/12) |
| 37 | Plan de mejora hasta el 10/12 (Fase 8 del roadmap) | El profesor permite modificar para mejorar la nota | Profesor, según Daniel (03/12) |
| 38 | Filtros: un solo menú desplegable con 9 combinaciones (magnitud mínima 4/5/6 × todo el mundo / solo con país / solo en el mar) | Plotly no coordina dos menús; funciona en el HTML publicado sin base de datos | Decisión mía con Daniel (06/12); probado con datos de ejemplo y navegador |
| 39 | La comparación con 2025 se recalcula con el mismo filtro | Comparar lo equivalente; con referencia 0 se muestra la diferencia absoluta | Decisión mía (06/12) |
| 40 | Mapa de epicentros como sección aparte, solo periodo en vivo, independiente del menú | No contar entre los 7 elementos (duda sin resolver); 18.302 puntos de 2025 harían el mapa ilegible | Decisión mía con Daniel (06/12) |
| 41 | Mapa: tamaño = magnitud, color = profundidad en una sola gama azul (clases USGS 0–70, 70–300, ≥300 km) | La profundidad es un orden; la leyenda muestra el recuento por clase | Documentación USGS y decisión mía (06/12) |
| 42 | Conclusiones ampliadas a 6 (la nueva, sobre el mapa, comprobada con las coordenadas) | Rúbrica: 3 o más conclusiones apoyadas en el análisis | Rúbrica y datos (06/12) |
| 43 | `cuaderno.html` e `index.html` se generan convirtiendo las figuras de Plotly a HTML | El exportador de Jupyter deja en blanco el formato JSON de Plotly (comprobado) | Comprobado (06/12) |

## Pendiente de decidir o comprobar (no lo sé)
- Si las tarjetas de KPI cuentan para el máximo de 5-7 visualizaciones (condiciona el mapa) y cómo puntuará el profesor la interactividad.
- Cifra exacta del catálogo FDSN para 31/10-22/11 (M≥4) y qué parte de la diferencia con 2025 es captura incompleta (hoy: «setecientos y pico» frente a 495).
- Si al profesor le basta la página pública o quiere el enlace en directo, y su correo de Google.
- Si el plan gratuito de ngrok permite login de Google y si la URL se mantiene entre arranques del lab.
- Si Metabase enlaza CSVs en la versión que usemos (no probado).
- Última fecha real de los datos en vivo (22/11 o 23/11) y si `event_time` está en UTC.
- Qué pasa en Metabase al cerrar el túnel (no probado).
- Causa de la mediana diaria en vivo 23 frente a 43 en 2025.
- Si el profesor espera objetivos en los KPIs.
- Si ejecutará el cuaderno o solo lo leerá, y para qué quiere el PC encendido el jueves.
- Duración de la sesión del laboratorio de AWS Academy.
- Si Metabase 0.65 incluye el MCP con escritura (README de terceros; falta la documentación oficial) y si el login de Google de ngrok bloquea al cliente MCP.
