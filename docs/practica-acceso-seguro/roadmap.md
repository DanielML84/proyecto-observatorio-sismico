# Roadmap · Acceso seguro al cuadro de mando del Observatorio

**Objetivo:** ver el cuadro de mando y analizar los datos con código desde cualquier sitio, sin exponer la base de datos.
**Plan aprobado por el profesor (26/11/2026):** una sola puerta (`ngrok http` + login de Google); detrás, cada uno en su
contenedor: panel (cuadro de mando), API de solo lectura y Jupyter con usuario de solo lectura. PostgreSQL sin puertos.
**Además, el profesor pide el bastión en AWS** para practicar y conocerlo.
Sin enunciado escrito: el profesor quiere ver cómo nos buscamos la vida.
**30/11:** el profesor pide además **Metabase** en un contenedor, conectado a la base real, para crear cuadros de mando (da igual local o AWS). Hecho en local, por el túnel (Fase 6); dashboard terminado el 30/11.

Leyenda: `[ ]` pendiente · `[~]` en curso · `[x]` hecho · `[-]` descartado · ⚑ = hacer commit al terminar (lo hace Daniel)

---

## Fase 0 · Preparación
- [x] Esquema y plan presentados al profesor → aprobados (26/11)
- [ ] Rama nueva en el repositorio del Observatorio (`git checkout -b cuadro-de-mando`)
- [ ] Comprobar `.gitignore`: `.env`, `*.pem`, claves y backups fuera de Git ⚑

## Fase 1 · Cuadro de mando (sesiones 10 y 11)
- [x] Cuadro de mando **descriptivo** en el cuaderno `analisis_lector.ipynb`, sin KPIs ni objetivos (decisión de Daniel, 28/11) ⚑
- [-] ~~Fichas SMART de los KPIs~~ descartado el 28/11 (no hay objetivos)
- [ ] Endpoint o campos nuevos en la API si hacen falta ⚑
- [-] ~~Fila de KPIs en Angular con semáforo~~ descartado el 28/11 (no hay objetivos)
- [ ] Reordenar el panel con el layout de la sesión 10 (KPIs arriba, gráficos, tabla abajo) ⚑
- [ ] 2 visualizaciones nuevas + interactividad ⚑

## Fase 2 · Puerta única con login
- [ ] Contenedor `panel` (Angular compilado servido desde Docker) ⚑
- [ ] Repartir por rutas en una sola URL (`/`, `/api`, `/jupyter`) — por comprobar si hace falta un proxy
- [ ] Login de Google en ngrok (Traffic Policy, OAuth) solo para los correos de la lista ⚑
- [ ] Comprobar: sin login → rechazado; con login → panel y API funcionan

## Fase 3 · Jupyter
- [ ] Contenedor `jupyter` en la red de Docker, sin puerto publicado a internet ⚑
- [x] Usuario de PostgreSQL de solo lectura `lector` (`GRANT SELECT` + sesión en solo lectura) creado en el bastión (28/11) ⚑
- [x] Notebook con `psycopg` + pandas + Plotly (`analisis_lector.ipynb`, ejecutado el 28/11) ⚑
- [x] Comprobar: `lector` no puede `INSERT`, `DROP` ni `DELETE` (probado con `psycopg` por el túnel; `permission denied` y `read-only transaction`)

## Fase 4 · Bastión en AWS (práctica pedida por el profesor)
- [x] Revisar la cuenta de AWS del máster: 50 $, `us-east-1`, 0 instancias, `vockey` (27/11)
- [ ] Leer el apartado Amazon EC2 del Readme: límite de instancias a la vez (pendiente; solo se ha lanzado 1)
- [x] 1. Par de claves `ed25519` creado en MI PC (`ssh-keygen`, en `~/.ssh`, con passphrase); la privada no sale del PC (28/11)
- [x] 2. Importada SOLO la clave pública en AWS como `bastion-observatorio` (AWS acepta `ed25519`) (28/11)
- [x] 3. Grupo de seguridad `bastion-sg`: puerto 22 solo desde mi IP (/32). **Opción A elegida: una sola EC2** (bastión + PostgreSQL); la B (dos EC2) queda como ampliación
- [x] 4. EC2 `bastion-observatorio` (t3.micro, Amazon Linux 2023, us-east-1) con esa clave y ese grupo. La IP pública cambia al parar/arrancar
- [x] 5. Primera conexión: huella ED25519 del servidor comprobada con el registro del sistema de AWS y aceptada ⚑ (evidencia)
- [x] 6. PostgreSQL 17 (misma versión que el proyecto) en Docker con `-p 127.0.0.1:5432:5432`; `pg_dump -Fc` en el PC → cifrado con GPG **asimétrico** (par creado en el bastión, solo la pública viaja) → `scp` → descifrado y `pg_restore` en una sola orden. Comprobado: 23772 / 28059 / 143 filas ⚑ (evidencia)
- [x] 7. Túnel `ssh -L 5433:127.0.0.1:5432` y conexión con `psycopg` desde el PC ⚑ (evidencia)
- [ ] 8. (Opcional) VSCode Remote-SSH y pgAdmin por el túnel
- [x] 9. Instancia parada (Stop) y lab cerrado el 28/11. **Repetir cada vez que se termine de trabajar**
- [x] 10. Limpieza comprobada: en `copias-bd` solo quedan `observatorio.dump.asym.gpg` y `bastion-publica.asc`

## Fase 6 · Metabase (pedido por el profesor el 30/11)
- [x] 1. En el PC de casa: lab e instancia arrancados, IP nueva y túnel SSH abierto (30/11)
- [x] 2. Docker Desktop: contenedor con la base propia de Metabase y contenedor Metabase v0.65.7.4 (puerto 3000 solo en local) ⚑
- [x] 3. Asistente inicial y conexión a la base del bastión con `lector` por `host.docker.internal:5433` (comprobado)
- [x] 4. Modelo «Eventos M≥4» y 8 preguntas guardadas, contrastadas con el cuaderno ⚑ (viven en el volumen de Metabase, no en Git)
- [x] 4b. Dashboard «Observatorio de actividad sísmica» (layout en Z, un solo azul, ejes en español, nota explicativa) y PDF exportado ⚑
- [x] 5. Probar el enlace con CSVs (por confirmar que se puede)  → **hecho 06/12: sección aparte, 495 puntos del periodo en vivo**
- [x] 6. (Opcional) ngrok para verlo desde otro ordenador: requiere PC, túnel y lab encendidos  → **hecho 06/12 (cuaderno, conclusiones, `cuaderno.html`, `index.html`); falta subir a Netlify**
- [ ] 6b. **Daniel:** subir `entrega-web` a Netlify (mismo proyecto) y comprobar el enlace en incógnito ⚑
- [x] 7. Al acabar cada sesión: cerrar túnel, `docker compose stop` (nunca `down -v`) y parar la instancia (30/11: pendiente de hacer al terminar)  → **hecho 06/12**

## Fase 7 · Entrega del jueves 03/12 (el cuaderno) — PRIORIDAD
Apartado nuevo del profesor (01/12): *entregar un cuaderno Colab/Jupyter que se conecte a la base de datos del proyecto y muestre un cuadro de mandos con KPIs, gráficas y resumen de datos (tablas, etc.)*. Lo del jueves es seguro. El profesor pidió dejar el ordenador encendido ese día (motivo por confirmar).
- [x] 1. Revisar `analisis_lector.ipynb` frente al enunciado: conexión a la base, KPIs, gráficas, tablas y resumen
- [~] 2. Rotular los 3 indicadores como **KPI** (sin objetivos inventados). Según Daniel, el profesor dijo de palabra que no pasa nada sin objetivos (sin confirmar por escrito) ⚑
- [x] 3. Contraseña pedida con `getpass`, sin secretos en celdas ni en las salidas ⚑
- [x] 4. Cuaderno **ejecutado y con las salidas guardadas** (`analisis_lector_entrega.ipynb`, 25 celdas) (para que se pueda leer sin ejecutarlo) ⚑
- [x] 5. Decidido: entrega por capas (web pública + cuaderno HTML + enlace en directo opcional). Antes: decidir si el profesor lo **lee** o lo **ejecuta**. Si lo ejecuta: Jupyter en Docker + ngrok con login de Google (Fase 2 y 3)
- [x] 6. Pedir al profesor su correo de Google (solo si hace falta el acceso en vivo)  → **hecho 06/12 (cuaderno, conclusiones, `cuaderno.html`, `index.html`); falta subir a Netlify**
- [ ] 6b. **Daniel:** subir `entrega-web` a Netlify (mismo proyecto) y comprobar el enlace en incógnito ⚑
- [x] 7. Plan B: PDF del dashboard (`metabase/dashboard-observatorio-sismico.pdf`) e informes para estudiar
- [ ] 8. Si se deja el PC encendido el jueves: sin suspensión, laboratorio activo (mirar el contador de tiempo), túnel abierto, contenedores en marcha
- [ ] 9. Repasar `defensa-practica.md`
- [x] 10. Jupyter en Docker + ngrok con login de Google (carpeta `jupyter/`), probado en PC y móvil ⚑
- [x] 11. Entrega web pública en Netlify: `entrega-web/index.html` (dashboard) y `cuaderno.html` (cuaderno con salidas), verificada en incógnito ⚑
- [x] 12. Dashboard rediseñado (título, letra, valores sobre las barras, sin columna «Tipo») y redesplegado en la misma dirección
- [x] 13. Quitado el nombre de la clave SSH del cuaderno público
- [ ] 14. Comparar nuestros eventos con el catálogo FDSN día a día (catálogo «setecientos y pico» frente a 495 en la base; anotar la cifra exacta) y decidir cómo explicarlo
- [ ] 15. Si el profesor pide el enlace en directo: añadir su correo a `policy.yml` y reiniciar ngrok
- [ ] 16. Tras la entrega: cambiar `JUPYTER_TOKEN`, `docker compose stop` (nunca `down -v`), Stop de la EC2

## Fase 8 · Mejora de nota según la rúbrica (hasta el jueves 10/12/2026)
El profesor publicó la rúbrica el 03/12 (7 criterios, 10 puntos) y dijo a Daniel que puede modificar lo que quiera hasta el jueves 10/12. Necesita laboratorio de AWS, EC2 en Start, túnel SSH y Docker.
- [x] 0. Objetivo, audiencia, fases y conclusiones en el cuaderno (celdas de texto) y nombre de la clave fuera del `.ipynb` ⚑
- [x] 1. **Extracción:** SQLAlchemy (`create_engine`, `engine.dispose()`), contraseña desde variable de entorno (con `getpass` como alternativa), traer `lat` y `lon`, quitar el `SELECT *` del Anexo A.2 ⚑  → **hecho 06/12**
- [x] 2. **Limpieza:** calidad antes de limpiar en el flujo principal (tipos, nulos, rangos, duplicados de `event_id`), fechas a tipo fecha, mes, rango de magnitud y de profundidad, «En el mar» en lugar de país vacío, un DataFrame agregado por visualización ⚑  → **hecho 06/12**
- [x] 3. **Diseño del cuaderno** igual que la página publicada (título centrado, letra mayor, valores sobre las barras, sin columna «Tipo») ⚑  → **hecho 06/12**
- [x] 4. **Interactividad:** filtros de periodo, magnitud y país o mar que actualicen todo el cuadro; tooltips con lugar, fecha, magnitud y profundidad (propuesta: Plotly con menús y deslizadores, sin probar) ⚑  → **hecho 06/12: menú de 9 combinaciones (magnitud mínima × zona) y tooltips en el mapa; sin filtro por país concreto ni por fechas**
- [x] 5. **Mapa** con `lat` y `lon` (decidir antes si las tarjetas cuentan para el máximo de 7 visualizaciones) ⚑  → **hecho 06/12: sección aparte, 495 puntos del periodo en vivo**
- [x] 6. Volver a ejecutar el cuaderno de principio a fin en un núcleo limpio, actualizar conclusiones, exportar `cuaderno.html` y redesplegar en Netlify (mismo proyecto) ⚑  → **hecho 06/12 (cuaderno, conclusiones, `cuaderno.html`, `index.html`); falta subir a Netlify**
- [ ] 6b. **Daniel:** subir `entrega-web` a Netlify (mismo proyecto) y comprobar el enlace en incógnito ⚑
- [x] 7. Actualizar `defensa-practica.md` con lo nuevo y repasarla  → **hecho 06/12**
- [ ] 8. Al terminar cada sesión: `docker compose stop`, cerrar túnel, Stop (no Terminate) de la EC2

## Ampliación opcional · MCP con un agente (idea del profesor, 01/12; NO obligatorio)
- [ ] MCP **de Metabase** primero: crea preguntas, modelos y dashboards sin tocar la base real (`lector` sigue siendo de solo lectura). Comprobar en la documentación oficial que la versión 0.65 lo incluye y activar las funciones de IA
- [ ] MCP de PostgreSQL solo en modo solo lectura. Si hay que crear vistas reales: usuario aparte con `CREATE` solo en un esquema propio, nunca sobre `evento_actual` (propuesta sin probar)
- [ ] Ojo: el login de Google de ngrok probablemente bloquea al cliente MCP (OAuth). Sin probar

## Fase 5 · Pruebas de seguridad y documentación
- [ ] El 5432 no responde desde fuera (ni en el PC ni en AWS)
- [ ] README: esquema, decisiones, pasos del bastión en orden y evidencias ⚑
- [ ] Bitácora y roadmap al día

---

## Dudas abiertas
- ¿Espera el profesor **objetivos** para los KPIs o basta con indicadores? (el enunciado, tal como lo tengo, no lo dice)
- ¿Va a **ejecutar** el cuaderno el jueves o solo a leerlo? Si lo ejecuta, Colab no ve el túnel (`localhost:5433`) y habría que montar Jupyter + ngrok.
- ¿Para qué quiere el profesor el ordenador encendido el jueves? (por confirmar)
- Duración de la sesión del laboratorio de AWS Academy (mirar el contador). Si se agota, el túnel se corta y la IP cambia.
- ¿Una EC2 (opción A, hecha) o dos (bastión público + base de datos privada)? Preguntar al profesor si exige dos. Coste/permiso de NAT por comprobar.
- Cifrado de la copia: se hizo asimétrico (par GPG en el bastión). ¿Es lo que el profesor espera? (Daniel cree que sí).
- ¿El plan gratuito de ngrok permite una sola URL para panel, API y Jupyter?
- Límite de instancias a la vez (apartado Amazon EC2 del Readme, sin leer).
- Mediana diaria en vivo 23 frente a 43 en 2025: el catálogo FDSN da «setecientos y pico» eventos para el periodo frente a 495 en nuestra base (01/12), así que parte de la diferencia parece captura incompleta. Causa exacta: no lo sé. Falta la cifra exacta y la comparación día a día.
- ¿Enlaza Metabase CSVs en nuestra versión? (el túnel con `host.docker.internal` ya está comprobado)
- ~~La última fecha real de los datos en vivo~~ Resuelto: el último día completo es el 22/11; el 23/11 está incompleto y se excluye.
- ¿Es UTC la hora de `event_time`? No verificado en la base.
- ¿Cómo se pasa a Colab? (la IP de Colab cambia; haría falta el túnel SSH desde el cuaderno; sin probar).
