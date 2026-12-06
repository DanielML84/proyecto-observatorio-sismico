# Bitácora · Acceso seguro al cuadro de mando del Observatorio

Una entrada por sesión, la más reciente arriba.
Formato: qué se hizo · decisiones · problemas y solución · commits · dudas · siguiente paso.

---

## Sesión 9 · Domingo 06/12/2026 (tarde) · Fase 8: cuaderno mejorado de principio a fin

### Qué se hizo
1. **Punto 1 · Extracción:** conexión con SQLAlchemy (`create_engine`, `psycopg` 3), variables de entorno con `getpass` como alternativa, `lat` y `lon` en las consultas, Anexo A.2 sin `SELECT *`, `engine.dispose()` al final. Ejecutado por Daniel: mismas cifras que antes.
2. **Punto 2 · Limpieza:** informe de calidad (tipos, nulos, rangos, duplicados, valores raros) antes de preparar; variables derivadas `fecha`, `mes`, `rango_mag`, `rango_prof` y `pais_zona` («En el mar / sin país»); no se elimina ninguna fila; tablas resumen.
3. **Punto 3 · Diseño:** el cuaderno usa el estilo de la página publicada (título grande y centrado, letra mayor, valores sobre las barras, tramo 8,0 con 0, tabla sin «Tipo» con subtítulo «los 10 son de magnitud tipo mww», pie con la fuente). La tabla se ajustó a filas de 28 px para que no se corte la última fila.
4. **Punto 4 · Interactividad:** un menú desplegable con 9 combinaciones (magnitud mínima 4, 5 o 6 × todo el mundo, solo con país, solo en el mar). Cambia a la vez tarjetas, línea, países, histograma y tabla, y recalcula 2025 con el mismo filtro. Probado con datos de ejemplo y en un navegador real; funciona en el HTML sin base de datos.
5. **Punto 5 · Mapa de epicentros** (sección aparte, no cuenta entre los 7 elementos): tamaño = magnitud, color = profundidad (clases USGS), tooltips con lugar, fecha, magnitud y profundidad. Solo periodo en vivo (495 puntos: 317 superficiales, 128 intermedios, 50 profundos). No depende del menú.
6. **Punto 6 · Cierre:** conclusiones ampliadas a 6 (nuevo punto sobre el mapa: 64 % superficiales y 48 de los 50 profundos en el Pacífico occidental, comprobado con las coordenadas); lectura y límites actualizada; `analisis_lector_entrega.ipynb` sustituido por la versión final (con salidas guardadas, sin errores); `cuaderno.html` e `index.html` regenerados (cuadro interactivo + mapa).

### Decisiones
- Un solo menú de 9 opciones, no dos menús: Plotly no coordina dos menús entre sí. No hay filtro por país concreto ni por fechas (más combinaciones, más complejidad).
- Con M≥6 la tarjeta 3 pasa a «M≥6 por día». Con «solo en el mar» el gráfico de países sale vacío («ninguno»).
- El mapa va aparte de la cuadrícula por la duda de si las tarjetas cuentan para el máximo de 5–7 visualizaciones.
- Para `cuaderno.html` hay que convertir las figuras de Plotly a HTML antes de exportar: el exportador de Jupyter las deja en blanco.

### Problemas y solución
| Problema | Solución |
|---|---|
| El menú tapaba el título | Más margen superior y menú más abajo |
| Última fila de la tabla cortada | Filas de 28 px |
| Con filtros extremos la referencia de 2025 puede ser 0 | La variación pasa a diferencia absoluta |
| El mapa de fondo se descarga de internet (no pude verlo desde mi entorno) | Lo comprobó Daniel en su ordenador; en la página hace falta conexión |

### Dudas abiertas (no lo sé)
- Si cuentan como «visualizaciones» las tarjetas de KPI (condiciona el mapa).
- Cómo valorará el profesor la interactividad.
- La cifra exacta del catálogo FDSN para 31/10-22/11.

### Commits (de Daniel)
- Ver mensajes propuestos en la conversación; incluir `entrega-web/`, `analisis_lector_entrega.ipynb`, los cuadernos de trabajo `analisis_lector_fase8*.ipynb` y estos documentos. **No** `.env`, `policy.yml` ni `*_anterior_copia.html`.

### Siguiente paso
- Daniel sube `entrega-web` a Netlify (proyecto `unrivaled-chaja-08c584` → Deploys) y comprueba el enlace en incógnito con Ctrl+F5: el filtro y el mapa.
- Al terminar: `docker compose stop` (nunca `down -v`), cerrar el túnel (Ctrl+C) y Stop (no Terminate) de la EC2.

---

## Sesión 8 · Jueves 03/12/2026 y domingo 06/12/2026 · Rúbrica del profesor y plan de mejora

### Qué se hizo
1. **El profesor publicó la rúbrica** («Criterios de calificación», módulo Sistemas de Big Data 5074, RA2, 10 puntos). Entrega: cuaderno `.ipynb` ejecutado + cuadro de mando (en el cuaderno o exportado a HTML). Siete criterios: extracción (1,5), limpieza (2), objetivo/audiencia/KPIs (1,5), visualizaciones (1,5), diseño (1,5), interactividad (1) y documentación/conclusiones (1).
2. **Comparado el cuaderno entregado con la rúbrica.** Estimación mía (no es la nota): entre 6,5 y 8,25 sobre 10 con lo que había colgado. Faltaba: objetivo y audiencia por escrito, conclusiones, filtros, variables derivadas, «En el mar», mapa, contraseña desde variable de entorno y SQLAlchemy.
3. **Añadido al cuaderno** (solo celdas de texto, salidas guardadas intactas): objetivo y audiencia (público de divulgación y equipo; no es alerta ni protección civil), tabla de fases, decisiones de limpieza, y **5 conclusiones** con cifras recalculadas (88 % por debajo de M5, 145 eventos de M≥6, 22 de 23 días por debajo del rango habitual, 78 % sin país). También se quitó el nombre real de la clave SSH del `.ipynb`.
4. **Entrega:** el enlace público ya valía. El profesor dijo a Daniel que está bien y que **hasta el jueves 10/12 puede modificar lo que quiera para mejorar la nota**. Daniel estaba en clase sin su PC, así que la carpeta nueva se subió después (06/12).
5. **06/12:** copiados al PC `entrega-web/cuaderno.html`, `entrega-web/analisis_lector_entrega.ipynb` (nuevo, para que el enlace sirva también el `.ipynb`) y `analisis_lector_entrega.ipynb` actualizado. Comprobado: contienen «Objetivo y audiencia» y no tienen el nombre de la clave.
6. Esquema de la práctica (diagrama) y `defensa-practica-resumen.md` (versión resumida para estudiar).

### Decisiones
- La audiencia «divulgación» la propuse yo (la rúbrica la pone de ejemplo): **a confirmar por Daniel**.
- Plan de mejora hasta el 10/12 (Fase 8 del roadmap), de menos a más trabajo: 1 extracción, 2 limpieza, 5 diseño del cuaderno igual que la página publicada, 3 filtros, 4 mapa, 6 reejecutar y documentar.
- Para los filtros se propone Plotly con menús y deslizadores (funcionan en HTML exportado, sin núcleo de Jupyter). **Propuesta sin probar.**

### Problemas y solución
| Problema | Solución |
|---|---|
| El PC de Daniel estaba apagado y el cuaderno solo podía mejorarse en celdas de texto | Se añadió lo que no necesita base de datos y se dejó el resto para la Fase 8 |
| La rúbrica nombra `psycopg2` o SQLAlchemy y el cuaderno usa `psycopg` 3 (con el aviso de pandas ocultado) | Pasar a SQLAlchemy en la Fase 8 |
| El Anexo A.2 usa `SELECT *` (defecto citado en la rúbrica) | Cambiarlo por columnas concretas en la Fase 8 |
| El cuaderno tiene el estilo antiguo, distinto de la página publicada | Llevar el estilo nuevo al cuaderno (Fase 8) |

### Dudas abiertas (no lo sé)
- Si cuentan como «visualizaciones» las tarjetas de KPI (máximo 5-7 en la rúbrica); condiciona el mapa.
- La cifra exacta del catálogo FDSN para 31/10-22/11 (solo se recuerda «setecientos y pico» frente a 495).
- Cómo corregirá el profesor el apartado de interactividad y la nota mínima para aprobar.

### Commits
- Pendiente (lo hace Daniel). Mensaje propuesto: `Práctica acceso seguro: objetivo, audiencia y conclusiones en el cuaderno; entrega web actualizada; documentación`.
  Incluir `entrega-web/`, `analisis_lector_entrega.ipynb`, `jupyter/` (sin `.env` ni `policy.yml`) y los documentos. Fuera: `.env`, `policy.yml`, `index_anterior_copia.html` y `cuaderno_anterior_copia.html`.

### Siguiente paso
- Daniel sube `entrega-web` a Netlify y comprueba el enlace en incógnito (con Ctrl+F5).
- Levantar laboratorio, EC2 y túnel y empezar la Fase 8 por los puntos 1 y 2.

---

## Sesión 7 · Martes 01/12/2026 (tarde-noche) · Entrega web pública, Jupyter con ngrok y requisitos

### Qué se hizo
1. **Jupyter en Docker + ngrok** (carpeta `jupyter/`): `docker-compose.yml` comentado, `policy.example.yml` (plantilla), `policy.yml` real (fuera de Git), `.env.example`, `.gitignore`. ngrok en contenedor con dominio fijo y *Traffic Policy* (login de Google + lista de correos permitidos). Probado desde PC y móvil: el correo no autorizado recibe 403; con el correo de la lista entra y pide el token de Jupyter.
2. **Recopilatorio** `requisitos-profesor.md` (qué ha dicho el profesor, qué no, qué hemos decidido nosotros).
3. **Información de segunda mano** (un compañero habló con el profesor): quiere ver el dashboard completo, con la técnica que sea (HTML en Netlify, Streamlit…); no hace falta dejar nada encendido el jueves. El compañero entrega un HTML en Netlify y el cuaderno exportado a HTML. **No es información directa del profesor.** Daniel dice además que el profesor aceptó KPIs sin objetivos y la comparación con 2025 (también de palabra).
4. **Sesiones 10 y 11 del profesor** leídas en su web: cuadrícula con fila de KPIs, 2 gráficos y tabla; 5-7 visualizaciones; paleta de 3-5 colores; valores escritos sobre las barras; «un número sin contexto no significa nada»; la sesión 11 pide objetivo o umbral en cada KPI (el profesor dijo de palabra que no hace falta).
5. **Entrega web pública** en Netlify (proyecto `unrivaled-chaja-08c584`, sitio público): `entrega-web/index.html` (dashboard Plotly interactivo, ~4,8 MB) y `entrega-web/cuaderno.html` (cuaderno exportado con salidas). Verificado por Daniel en incógnito.
6. **Rediseño del dashboard** tras revisar las capturas: título centrado y grande, letra mayor, valores sobre las barras del histograma y del top 10 (con el tramo 8,0 a cero), columna «Tipo» eliminada (los 10 mayores son todos `mww`, comprobado con un `assert` y anotado en el subtítulo), tabla y pie ajustados. Se probó a 1500 y 1920 px de ancho.
7. **Seguridad del cuaderno público:** se quitó el nombre real de la clave SSH y el usuario del comando del túnel (ahora `<clave>`, `<usuario>`, `<IP-del-bastion>`). La IP real nunca llegó a publicarse (ya era `<IP>`).
8. Redesplegado en el mismo proyecto de Netlify (la dirección no cambia).

### Decisiones
- Entrega **por capas**: web pública (lo seguro) + cuaderno HTML + enlace en directo (Jupyter + ngrok) solo si el profesor lo pide.
- Un deploy de Netlify sustituye todo el sitio: se sube siempre la carpeta `entrega-web` completa.
- Las copias antiguas (`index_anterior_copia.html`, `cuaderno_anterior_copia.html`) quedan **fuera** de `entrega-web` y **no se suben ni se commitean** (la del cuaderno contiene el nombre de la clave).
- No se cambia el plan acordado por iniciativa propia; lo extra se propone como opcional.

### Problemas y solución
| Problema | Solución |
|---|---|
| Los logs del contenedor ngrok salen vacíos | No es un error: ngrok no escribe en la salida de Docker. Se comprueba abriendo el enlace |
| 403 al entrar por ngrok | El correo de Google usado no estaba en la lista. Se añadió en `policy.yml` y se reinició el contenedor |
| Netlify: «This site is private» tras subir | Pulsar **Make public** |
| `device_commit_files` rechazaba la ruta | Copiar antes el archivo a `/mnt/user-data/outputs/` |
| Gráfica Plotly con datos codificados (`bdata`) dio error de tipo | Decodificar con base64 + numpy antes de editar |
| En la página a 1500 px la tabla se partía y el pie se montaba sobre el eje | Tabla más ancha con letra menor y pie más abajo; comprobado con capturas |

### Dudas abiertas (no lo sé)
- **Mediana en vivo 23 frente a 43 en 2025.** Daniel comprobó la cuenta del catálogo FDSN para el mismo periodo (31/10-22/11, M≥4): salió «setecientos y pico» (cifra exacta sin anotar) frente a **495** en nuestra base. Si es así, nuestra base tiene aproximadamente entre el 62 % y el 71 % de los eventos del catálogo en ese periodo, mucho más que el ~11 % que medimos el 31/10. **Explicación más probable (dicha por Daniel, no medida):** el sistema solo estuvo encendido durante un periodo antes de la entrega, a ratos cada día, y luego se paró; el feed solo trae las últimas 24 h, así que lo que ocurre con el sistema apagado no se captura. Pendiente: anotar la cifra exacta y comparar día a día para confirmarlo.
- Una parte de la diferencia con 2025 podría ser un artefacto de captura incompleta. Con 700-800 eventos serían unos 30-35 por día frente a 43 (cálculo aproximado mío), no 23.
- ¿Basta con la página pública o el profesor quiere el enlace en directo? (de segunda mano: basta la página)
- Correo de Google del profesor (solo si pide el enlace en directo).
- Duración de la sesión del laboratorio de AWS Academy.

### Commits
- Pendiente (lo hace Daniel). Incluir `entrega-web/`, `jupyter/` (sin `.env` ni `policy.yml`), `requisitos-profesor.md`, `analisis_lector_entrega.ipynb` y los cuatro documentos actualizados. Fuera: `.env`, `policy.yml`, `*_anterior_copia.html`.
  Mensaje: `Práctica acceso seguro: entrega web (dashboard + cuaderno), Jupyter con ngrok y requisitos del profesor`.

### Siguiente paso
- Anotar la cifra exacta del catálogo y decidir con Daniel cómo contarlo en la defensa (limitación de los datos en vivo).
- Estudiar las gráficas una a una (Top 10 países, histograma, tabla de los 10 mayores).
- Jueves: si piden el enlace en directo, arrancar `docker compose --profile ngrok up -d`; al terminar, `docker compose stop`, cambiar `JUPYTER_TOKEN` y Stop (no Terminate) de la EC2.

---

## Sesión 6 · Martes 01/12/2026 · Requisitos de la entrega del jueves y MCP

### Qué se hizo
1. Se envió a Daniel, para estudiar, `informe-estudio-practica-metabase.pdf` e `informe-practica-acceso-seguro.pdf` (escritos antes de montar Metabase) y el PDF del dashboard.
2. **Apartado nuevo del profesor:** entregar un cuaderno Colab/Jupyter que se conecte a la base del proyecto y muestre un cuadro de mandos con KPIs, gráficas y resumen de datos (tablas, etc.). **La entrega es el jueves 03/12/2026.**
3. Comparado con `analisis_lector.ipynb`: conexión (sí, por el túnel con `lector`), gráficas (sí), tablas y resumen (sí) y KPIs (3 indicadores, sin objetivos por decisión de Daniel del 28/11). Pendiente revisar el cuaderno celda por celda.
4. El profesor pidió **dejar el ordenador encendido el jueves**. Daniel recuerda que lo único que debe entregar es el cuaderno para que el profesor lo lea; el motivo de dejar el PC encendido está por confirmar.
5. **Idea del profesor (ampliación, no obligatoria):** conectar un MCP a un agente para pedirle que manipule cosas (crear vistas, etc.). Consultada la documentación: Metabase incluye un servidor MCP integrado con OAuth 2.0 y funciones de IA activables; hay varios MCP de PostgreSQL con modo de solo lectura.

### Decisiones
- **El jueves es lo prioritario**; el MCP queda como ampliación, empezando por el de Metabase.
- No dar permisos de escritura a un agente sobre la base real: `lector` sigue siendo de solo lectura. Si hay que crear vistas de PostgreSQL: usuario aparte con permiso solo sobre un esquema propio (propuesta sin probar).
- Los 3 indicadores se rotularán como KPI, sin objetivos inventados, hasta que el profesor diga lo contrario.

### Problemas y solución
| Problema | Solución |
|---|---|
| Malentendí «actualiza los datos»: lo interpreté como reactivar la captura en vivo, y Daniel levantó el proyecto sin necesidad | Era actualizar la documentación. Parar con `docker compose stop` (sin `-v`) |

### Dudas abiertas (no lo sé)
- ¿Espera el profesor objetivos para los KPIs?
- ¿Va a ejecutar el cuaderno o solo a leerlo? Colab no vería el túnel `localhost:5433`.
- ¿Para qué quiere el PC encendido el jueves?
- Duración de la sesión del laboratorio de AWS Academy.
- Si la versión 0.65 de Metabase incluye el MCP con escritura: lo afirma un README de terceros, falta comprobarlo en la documentación oficial.
- Si el login de Google de ngrok bloquea al cliente MCP: sin probar.

### Commits
- Ninguno pendiente de ayer (`git status` limpio). Pendientes de hoy: `bitacora.md`, `roadmap.md`, `memoria-practica.md` y `defensa-practica.md`.
  Mensaje sugerido: `Práctica acceso seguro: requisitos de la entrega del jueves y plan del MCP`.

### Siguiente paso
- Revisar `analisis_lector.ipynb` frente al enunciado (Fase 7), dejarlo ejecutado y sin secretos, y preparar el plan B.
- Pedir al profesor: si ejecuta o lee, si espera objetivos en los KPIs y, solo si hace falta acceso en vivo, su correo de Google.

---

## Sesión 5 · Lunes 30/11/2026 (tarde-noche) · Metabase local y dashboard terminado

### Qué se hizo
1. En el PC de casa: laboratorio e instancia arrancados, IP nueva, huella ED25519 reconocida en `known_hosts` y túnel `-L 5433:127.0.0.1:5432` abierto (`Test-NetConnection` → `TcpTestSucceeded True`).
2. Carpeta `docs/practica-acceso-seguro/metabase/` con `docker-compose.yml` comentado línea a línea y `.env.example`:
   servicio `metabase-db` (postgres:17-alpine, sin puertos, volumen `metabase-db-data`, healthcheck) y servicio `metabase`
   (`metabase/metabase:latest`, puerto publicado solo en `127.0.0.1:3000`). La contraseña va en `.env`, que está en `.gitignore` (comprobado con `git check-ignore`).
3. Metabase **v0.65.7.4** levantado con `docker compose up -d`; asistente inicial y conexión a la base del bastión con `lector`
   (host `host.docker.internal`, puerto 5433; ruta comprobada antes con un contenedor `psql` desechable: `current_user = lector`).
4. Comprobaciones: 7 tablas visibles; `evento_actual` con 23.772 filas; con el filtro M≥4 y sin las filas `prueba` salen 18.830.
5. **Modelo** «Eventos M≥4» (SQL nativo con `LEFT JOIN pais`, M≥4, sin `prueba%`, columna `periodo` En vivo / Histórico 2025 y país «Sin país asignado»).
6. **8 preguntas guardadas** y contrastadas con el cuaderno: línea «Terremotos M≥4 por día (en vivo)» (valores idénticos), «Top 10 países 2025» (mismo orden),
   histograma de magnitudes (SQL con `generate_series`, cuentas 9.743 / 6.430 / 1.615 / 369 / 100 / 29 / 9 / 6 / 0 / 1), «10 mayores terremotos»
   (idénticos salvo el orden de los empates), tres números (6,9 · 23 · 4,65) y tabla «Comparación en vivo frente a 2025»
   (mediana diaria 23 / 43 / −47 %; mayor terremoto 6,9 / 8,8 / −1,9; M≥5 por día 4,65 / 5,83 / −20 %).
7. **Dashboard «Observatorio de actividad sísmica»**, de arriba abajo: 3 números → comparación → línea + top 10 → histograma → tabla de los 10 mayores → nota explicativa.
   Un solo azul, ejes y columnas en español, cifra sobre las barras. Exportado a PDF: `metabase/dashboard-observatorio-sismico.pdf` (evidencia para el README y el vídeo).
   El enlace local es `http://localhost:3000/dashboard/2-observatorio-de-actividad-sismica` (solo funciona en mi PC).

### Decisiones
- Metabase en local, leyendo la base del bastión por el túnel con `lector` (opción 2 de la sesión 4); sin cambios.
- Un **modelo** de Metabase en vez de una vista de PostgreSQL, porque `lector` es de solo lectura y no puede crear vistas.
- Histograma en **SQL nativo** (el constructor de preguntas daba «Types are incompatible» con `floor([Mag]*2)/2`; causa sin confirmar) con `generate_series` para que salga el tramo vacío 8,0.
- Top 10 en barras **horizontales** (Row): los nombres de país son largos y así caben todas las cifras.
- Principios de las sesiones 10 y 11: lectura en Z, pocas gráficas, color con significado (un solo tono), barras desde cero, contexto en cada número.
- Los ajustes de visualización se hacen **en la pregunta guardada** (Replace original question), no en el editor de la tarjeta del dashboard.

### Problemas y solución
| Problema | Solución |
|---|---|
| «Password is incorrect» al conectar Metabase | No era la contraseña: el nombre de usuario estaba mal (`lector`). Antes se había verificado la ruta con un contenedor `psql` |
| `.env.example` renombrado a `.env` y sobrescrito | Recreado `.env.example`; el `.env` real está ignorado por Git y no se comparte |
| El menú New de esta versión no ofrece «Model» | Guardar la pregunta y, desde «…», «Turn this into a model» |
| Dos preguntas con filtro «contiene» en vez de «es» y un duplicado incompleto | Corregir a «es / no es»; el duplicado, a la papelera y renombrar la pregunta de la línea |
| `floor([Mag]*2)/2` → «Types are incompatible»; luego faltaba el tramo 8,0 | SQL nativo con `generate_series` y `LEFT JOIN` |
| 9 pestañas en el dashboard (usé el + de las pestañas en vez del de tarjetas) | Borrar las vacías; el + de arriba añade tarjetas |
| «Other (2)» en el Top 10 | Metabase agrupa categorías cuando la tarjeta es baja; se hizo más alta |
| El editor de la tarjeta convertía el Top 10 a barras verticales (etiquetas inclinadas y cifras ocultas) | Quitar y volver a añadir la tarjeta y ajustar todo en la pregunta guardada |

### Dudas abiertas (no lo sé)
- **Mediana 23 frente a 43:** ¿actividad real, huecos de ingesta o límite del feed? Comparar un mismo día en el feed y en la descarga mensual de USGS.
- El dashboard y la nota dicen que «en vivo» llega hasta el 22/11 y las notas anteriores hablaban del 23/11: comprobar la última fecha real en la base.
- Si la hora de `event_time` es UTC: coincide con el registro público del terremoto de Kamchatka (29/07/2025, 23:24), pero no está verificado en la base.
- Si Metabase enlaza CSVs en esta versión (no probado).
- Ver el dashboard desde otro ordenador (ngrok/login de Google): no probado; el plan gratuito y la URL estable por confirmar.
- Qué pasa en Metabase al cerrar el túnel: no probado.

### Commits
- Pendientes (los hace Daniel; **nunca** `.env`): `metabase/docker-compose.yml`, `metabase/.env.example`, `metabase/dashboard-observatorio-sismico.pdf`,
  `bitacora.md`, `roadmap.md`, `memoria-practica.md`, `defensa-practica.md` y, si aún no se hizo, `analisis_lector.ipynb` y los dos informes PDF.
  Mensaje sugerido: `Práctica acceso seguro: Metabase local con dashboard del observatorio y documentación`.
- Las preguntas y el dashboard viven en el volumen de Metabase, no en Git; por eso se guarda el PDF.

### Siguiente paso
- Apagar todo: cerrar el túnel (Ctrl+C), `docker compose stop` en `docs\practica-acceso-seguro\metabase` (nunca `down -v`), Stop de la instancia EC2 y, si se quiere, End Lab.
- Después: investigar la mediana 23 frente a 43, probar el enlace de CSV y repasar la defensa.

---

## Sesión 4 · Sábado 28/11 (tarde) y lunes 30/11/2026 · Cuadro de mando en el cuaderno y giro a Metabase

### Qué se hizo
1. Cuaderno `analisis_lector.ipynb` rehecho (25 celdas): conexión como `lector` por el túnel, cuadro de mando descriptivo con Plotly
   (3 indicadores, serie diaria en vivo frente a 2025 con banda P10–P90, top 10 de países, histograma de magnitudes, tabla de los
   10 mayores) y un **Anexo A** de exploración y calidad del dato (no son KPIs). Todo con **M≥4**, igual que el programa.
2. Ejecutado por Daniel contra la base real. Resumen impreso: mediana diaria M≥4 en vivo **23** frente a **43** en 2025 (rango P10–P90: 31–68);
   mayor terremoto en vivo **M6.9** (22 km WNW de Ondores, Perú) frente a **M8.8** en 2025; M≥5 por día **4,65** en vivo (107 eventos en 23 días)
   frente a **5,83** en 2025 (2129 eventos); **78 %** de 2025 sin país asignado (la mayoría ocurre en el mar).
3. Informes en PDF para estudiar y explicar al profesor: `informe-practica-acceso-seguro.pdf` e `informe-estudio-practica-metabase.pdf`
   (este último con conceptos, plan y 10 preguntas de repaso con respuesta modelo).
4. Limpieza comprobada: en `C:\Users\Usuario\copias-bd` solo quedan `observatorio.dump.asym.gpg` y `bastion-publica.asc` (los volcados sin cifrar ya no existen).
   Instancia parada con Stop (no Terminate) y laboratorio cerrado al acabar el 28/11.
5. **30/11, el profesor en clase:** montar **Metabase** en un contenedor, conectarlo a la base de datos real, crear vistas/tablas personalizadas
   a partir de sus campos y construir cuadros de mando; también se pueden enlazar CSVs aparte. Dijo que da igual montarlo en local o en AWS.

### Decisiones
- **Cuadro de mando descriptivo, sin KPIs ni objetivos** (decisión de Daniel): solo representar los datos que ya tenemos (mayores terremotos, comparación con 2025).
- Datos filtrados a M≥4 (el programa ya usa ese filtro). Se excluyen las 3 filas `prueba-faq12`.
- **Metabase en local** (Docker Desktop, en el PC de casa), leyendo la base del bastión por el túnel SSH con el usuario `lector` (opción 2).
  Motivo: reutiliza lo hecho y no depende de la memoria de la EC2. Contra: solo se ve en el PC y requiere PC, túnel y lab encendidos.
- Una sola EC2 (opción A), sin cambios.

### Problemas y solución
| Problema | Solución |
|---|---|
| Propuse KPIs con objetivos y semáforo sin que fuera lo que Daniel quería | Descartados; se rehízo como cuadro descriptivo |
| VS Code mantenía el cuaderno antiguo | Cerrar la pestaña sin guardar y reabrir; en disco estaba intacto |
| En el render de prueba la tabla se cortaba (8 de 10 filas) | Ajustar alturas y filas del subplot; comprobado |

### Dudas abiertas (no lo sé)
- **Mediana 23 frente a 43:** ¿actividad real, huecos de ingesta o límite del feed? Pendiente de comparar un mismo día en el feed y en la descarga mensual de USGS.
- ¿Llega Metabase, desde Docker en Windows, al túnel con `host.docker.internal`? Por probar.
- ¿Permite Metabase enlazar CSVs en la versión que usemos? No se pudo confirmar.
- ¿El plan gratuito de ngrok permite login de Google, y se mantiene la URL entre arranques del lab?
- Los datos en vivo llegan hasta el 23/11 (sistema apagado).

### Commits
- Pendientes (los hace Daniel): `analisis_lector.ipynb`, los dos PDF, `bitacora.md` y `roadmap.md`.
  Mensaje sugerido: `Práctica acceso seguro: cuadro de mando descriptivo en el cuaderno, informes y plan de Metabase`.

### Siguiente paso
- En el PC de casa: arrancar lab e instancia, abrir el túnel y, con Docker Desktop, levantar Metabase y su base propia (plan en la Fase 6 del roadmap).

---

## Sesión 3 · Sábado 28/11/2026 · Bastión funcionando: túnel, solo lectura y copia cifrada

### Qué se hizo
1. Par de claves `ed25519` en mi PC (`ssh-keygen`, con passphrase) e importación de la pública en AWS (`bastion-observatorio`).
2. Grupo de seguridad `bastion-sg`: SSH (22) solo desde mi IP (/32).
3. EC2 `bastion-observatorio` (t3.micro, Amazon Linux 2023, us-east-1) con esa clave y ese grupo.
4. Primera conexión por SSH: **huella ED25519 del servidor comprobada** contra el registro del sistema de AWS (Actions → Monitor and
   troubleshoot → Get system log) antes de escribir `yes`. Quedó guardada en `known_hosts`.
5. Docker en el bastión y PostgreSQL con `-p 127.0.0.1:5432:5432` (`ss -tlnp` muestra `127.0.0.1:5432`, no `0.0.0.0`).
6. Túnel desde el PC: `ssh -i ~/.ssh/bastion-observatorio -L 5433:127.0.0.1:5432 ec2-user@<IP> -N`; prueba con
   `Test-NetConnection localhost -Port 5433` y con `prueba_conexion.py` (`psycopg`).
7. Usuario `lector` de solo lectura con **dos capas**: `GRANT SELECT` (permisos) y `default_transaction_read_only = on` (sesión).
   Prueba con `prueba_lector.py`: lee; `INSERT` y `DROP` bloqueados; y tras desactivar el modo solo lectura de la sesión,
   `INSERT` sigue bloqueado por `permission denied` → las dos capas funcionan por separado.
8. Copia de la base real: `pg_dump -Fc --no-owner --no-privileges` dentro del contenedor local → `docker compose cp` a
   `C:\Users\Usuario\copias-bd` (fuera del repositorio) → cifrado con GPG.
9. Cifrado **asimétrico**: par GPG creado en el bastión (ed25519 + subclave cv25519), clave pública exportada y traída con `scp`,
   huella comparada en ambos extremos (`F050 C517 ... 8A24`), copia cifrada con la pública, subida con `scp`. En el PC el
   descifrado falla (`No secret key`); en el bastión se descifra y restaura con una sola orden:
   `gpg --decrypt ... | docker exec -i postgres-observatorio pg_restore -U postgres -d observatorio --no-owner --no-privileges`.
10. Comprobación: `evento_actual` 23772, `evento_version` 28059, `cuarentena` 143 (iguales que en local; base de 50 MB, copia de 4,7 MB).
    `consulta_lector.py` lee 23772 eventos reales como `lector` y el `DELETE` queda bloqueado.

### Decisiones
- **Opción A:** una sola EC2 con bastión y PostgreSQL (Docker, solo en 127.0.0.1). La opción B (dos EC2) queda como ampliación.
- PostgreSQL **17-alpine** también en el bastión, igual que el proyecto (un `pg_dump` de una versión más nueva puede no restaurarse en una más antigua).
- Puerto local del túnel 5433, para no chocar con un PostgreSQL local en 5432.
- Cifrado asimétrico: la clave privada GPG nunca sale del bastión; solo viaja la pública (mismo principio que SSH).
- La copia vive fuera del repositorio (`~/copias-bd`) para no subirla a Git por error.
- Contraseñas: se piden con `read -s` o `getpass`, nunca escritas en comandos, scripts ni en el chat.

### Problemas y solución
| Problema | Solución |
|---|---|
| En «Source» de la regla escribí «My IP» como texto: error «CIDR block...» | Elegir «My IP» en la lista desplegable (rellena `x.x.x.x/32`) o escribir la IP con `/32` |
| `ssh` avisó de que no encontraba la clave (`C:\Users\Usuario\bastion-observatorio`) | Faltaba `.ssh\` en la ruta: `$HOME\.ssh\bastion-observatorio` |
| Lo que pedía `scp` no era la contraseña que tecleé (la del GPG) | Distinguir las contraseñas (tabla de abajo). Fallar no bloquea nada |
| Local: PostgreSQL 17; bastión: 16 | Borrar contenedor y volumen del bastión y recrear con `postgres:17-alpine`; volver a crear `lector` |
| Tras recrear, `lector` no existía (se saltó el paso) | Repetir el `CREATE ROLE`; comprobar con `\du lector` |
| `findstr` no encontraba `docker-compose.yml` | `docker compose config \| findstr /i "POSTGRES_DB POSTGRES_USER"` |
| GPG: `Wrong key usage` con `ed25519 encr` | ed25519 solo firma; usar `default default` (crea la subclave `cv25519` de cifrado) |
| GPG: `No agent running` (paquete mínimo) | `sudo dnf swap -y gnupg2-minimal gnupg2-full` |
| GPG: `Timeout` al pedir la contraseña; pegué el comando varias veces | Ctrl+C, `clear`, comandos de uno en uno y contraseña tecleada a mano y rápida |

### Las contraseñas (sin escribir su valor)
| # | Contraseña | Quién la pide |
|---|---|---|
| 1 | Clave SSH `bastion-observatorio` | `ssh`, `scp`, túnel (PC) |
| 2 | Usuario `postgres` (admin) del bastión | `psql`, restauración |
| 3 | Usuario `lector` | `prueba_lector.py`, `consulta_lector.py` |
| 4 | Clave privada GPG (bastión) | `gpg --decrypt` en el bastión |
| 5 | Cifrado simétrico del `.gpg` de prueba | `gpg` en el PC (solo ese archivo) |

### Archivos de la sesión (en `docs/practica-acceso-seguro/`)
- `prueba_conexion.py` (conexión como `postgres`), `prueba_lector.py` (4 pruebas de permisos), `consulta_lector.py` (datos reales + `DELETE` bloqueado).

### Commits
- Pendientes (los hace Daniel). Mensaje sugerido: `Práctica acceso seguro: bastión EC2, túnel SSH, usuario de solo lectura y restauración con GPG`.
- Comprobar que **no** entra nada de `C:\Users\Usuario\copias-bd` ni claves (`.ssh`, `.gnupg`) en Git.

### Dudas abiertas
- ¿Basta una EC2 o el profesor quiere dos? ¿El cifrado asimétrico es lo esperado?
- Límite de instancias del Readme (sin leer). ¿Colab? ¿Una URL de ngrok para todo?

### Siguiente paso
- Limpieza (`observatorio.dump` sin cifrar y `.gpg` simétrico del PC) y **parar la instancia** en AWS (la IP cambiará al arrancar).
- Después: Fase 3 (contenedor Jupyter con `lector`), Fase 2 (puerta única con login de Google) y Fase 1 (cuadro de mando).

---

## Sesión 2 · Viernes 27/11/2026 · Reconocimiento de AWS (solo mirar, sin crear nada)

### Qué se hizo
- Cuenta: AWS Academy Learner Lab. Presupuesto 50 $ (gastado 0 $). Sesión de 4 h máximo (se reinicia con Start Lab).
- Región `us-east-1` (N. Virginia). Restricción del Readme: solo `us-east-1` y `us-west-2`.
- Readme (instrucciones del 2025-06-24): superar un límite de servicio puede desactivar la cuenta y borrar recursos.
  Instancias permitidas (apartado Auto Scaling): nano, micro, small, medium y large.
- Consola de EC2: 0 instancias, 0 volúmenes, 0 IP elásticas, 1 grupo de seguridad (`default`), coste 0,00 $.
- Pares de claves: solo `vockey` (RSA, creado el 16/11). El laboratorio también da su PEM/PPK en AWS Details.
- `Actions` ofrece **Import key pair** → se sigue el plan original: crear el par en mi PC e importar solo la pública.

### Decisiones
- Crear el par con `ssh-keygen` en mi PC (en `~/.ssh`, fuera del repositorio), con passphrase.
- Huellas: la de la tabla de Key Pairs es la del par de claves; la del servidor SSH es la que se acepta en la primera conexión.

### Problemas
- Entré en CloudWatch en vez de EC2 (el buscador llevó a «EC2 Resource Health», que es de CloudWatch).
  Solución: buscar el servicio «EC2 · Virtual Servers in the Cloud» o ir a Compute → EC2.

### Dudas abiertas
- Límite de instancias a la vez (apartado Amazon EC2 del Readme, falta leerlo).
- ¿`ed25519` se acepta en Import key pair? Si no, RSA.
- ¿Una EC2 o dos (bastión + datos)?

### Commits
- Ninguno.

### Siguiente paso
- `ssh -V`, crear el par con `ssh-keygen`, importar el `.pub` en AWS.

---

## Sesión 1 · Jueves 26/11/2026 (en clase) · Plan aprobado

### Qué se hizo
- El profesor explicó en la pizarra cómo acceder a una base de datos de forma segura (motivo: ataques de agentes piratas).
  No hay enunciado: quiere ver cómo nos buscamos la vida.
- Lo que Daniel retuvo: Docker + `ngrok http`; Jupyter en Docker (8888); `ngrok tcp 5432` prohibido; AWS EC2 → bastión →
  Docker con PostgreSQL; par de claves SSH; `psycopg` para Colab; PGP tools para generar claves y cifrar.
- **Huella digital** (según el profesor): firma usada en las comunicaciones SSH → la huella del servidor que se comprueba
  en la primera conexión.
- Estudio de opciones (Claude): el cuadro de mando no necesita abrir nada nuevo porque usa la API; lo que falta es el login
  y el acceso para analizar datos.
- «Manipular» = analizar los datos con código (opción b, según Daniel).

### Decisiones
- **Aprobado por el profesor:** PostgreSQL en el PC dentro de Docker sin puertos; una sola puerta `ngrok http` con login de
  Google; detrás, cada uno en su contenedor, panel con cuadro de mando, API de solo lectura y Jupyter con usuario de solo lectura.
- El panel pasará de Netlify a un contenedor, para quedar detrás de la misma puerta.
- **El profesor quiere además el bastión en AWS** para practicar y conocerlo.
- Se trabaja sobre el repositorio del Observatorio (rama nueva) y en esta misma conversación.

### Problemas
- Ninguno técnico todavía.

### Dudas abiertas
- Créditos y límites de la cuenta de AWS del máster.
- Bastión y base de datos: ¿una EC2 o dos?
- ¿Una sola URL de ngrok para panel, API y Jupyter?

### Commits
- Ninguno todavía.

### Siguiente paso
- En casa, con la carpeta conectada: rama nueva y Fase 1 (fichas SMART de los KPIs).
- Daniel: entrar en la cuenta de AWS del máster y ver qué créditos y servicios tiene.
