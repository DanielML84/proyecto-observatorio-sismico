# Defensa · Práctica de acceso seguro (preguntas y respuestas modelo)

Archivo propio de la práctica. No sustituye a `docs/defensa.md` del proyecto original.
Regla: si no lo sé, lo digo («no lo sé todavía») y explico cómo lo comprobaría.

## Seguridad y bastión
**1. ¿Por qué no abriste el puerto 5432 en el security group?**
Porque la base de datos solo debe alcanzarse por el túnel SSH. Un puerto cerrado reduce lo que un atacante puede probar.

**2. ¿Qué diferencia hay entre la clave SSH y la huella del host?**
La clave me identifica a mí ante el servidor. La huella identifica al servidor ante mí, y la verifico para no conectarme a uno falso.

**3. ¿Por qué solo tu IP en el puerto 22?**
Porque así solo yo puedo siquiera intentar la conexión. Contra: si cambio de red, tengo que actualizar la regla.

**4. ¿Qué es un bastión?**
Un servidor intermedio y vigilado, que es la única puerta hacia lo que hay detrás.

**5. ¿Por qué PostgreSQL escucha en 127.0.0.1?**
Porque solo responde a la propia máquina; desde fuera hay que pasar por el túnel.

## Usuario y copia
**6. ¿Por qué usas lector y no postgres?**
Mínimo privilegio: si algo falla o alguien se equivoca, no puede modificar ni borrar datos. Tiene dos capas, permisos de tabla y modo de solo lectura, y probé que cada una bloquea por separado.

**7. ¿Por qué GPG asimétrico?**
Porque la clave de descifrado no viaja nunca: solo viaja la pública, y solo el bastión puede abrir la copia.

**8. ¿Cómo sabes que la copia restaurada es fiel?**
Comparé los recuentos con la base local: 23.772, 28.059 y 143 filas. Lo que no he hecho es una comparación fila a fila.

## Metabase
**9. ¿Qué es Metabase?**
Una herramienta de cuadros de mando con interfaz visual, sin escribir código Python.

**10. ¿Por qué necesita dos bases de datos?**
Una propia, donde guarda usuarios, preguntas y dashboards, y otra que es la que se analiza.

**11. ¿Por qué lo montaste en local y no en AWS?**
El profesor dijo que da igual. En local reutilizo el túnel y el usuario lector y no dependo de la memoria de la EC2. A cambio, solo se ve en mi PC mientras PC, túnel y lab estén encendidos.

**12. ¿Qué pasa si cierras el túnel?**
Metabase pierde la conexión con la base del bastión y no puede consultar datos, porque lee por el túnel. No lo he probado todavía; lo comprobaría cerrando el túnel y recargando una pregunta.

**13. ¿Metabase o el cuaderno?**
Metabase es visual y fácil de compartir. El cuaderno da más control y es reproducible con código.

## Datos
**14. ¿Por qué la mediana en vivo es 23 y en 2025 fue 43?**
No lo sé todavía. Tengo hipótesis sin comprobar (actividad real, huecos de ingesta o límite del feed). Lo investigaría comparando un mismo día en el feed y en la descarga mensual de USGS.

**15. ¿Por qué el 78 % de 2025 no tiene país asignado?**
Porque la mayoría de los terremotos ocurre en el mar, y el país solo se asigna cuando cae dentro de uno.

**16. ¿Por qué los datos en vivo acaban el 23/11?**
Porque el sistema de captura estuvo apagado desde entonces.

## Operación
**17. ¿Por qué Stop y no Terminate?**
Stop apaga la instancia y conserva el disco; Terminate la elimina con todo lo que contiene. La IP pública cambia al arrancar de nuevo.

## Metabase en la práctica (sesión 5)
**18. ¿Cómo llega Metabase, dentro de Docker, a una base que está en AWS?**
Por el túnel SSH que abro en mi PC (`-L 5433`). Desde el contenedor uso `host.docker.internal:5433`, que apunta al PC. Lo comprobé antes con un contenedor `psql` desechable.

**19. ¿Por qué falló la primera conexión y cómo lo resolviste?**
Metabase decía «password incorrect», pero el fallo era el nombre de usuario (`lector`). Verifiqué la ruta y la contraseña por separado antes de tocar nada más.

**20. ¿Por qué un modelo y no una vista de PostgreSQL?**
Porque `lector` es de solo lectura y no puede crear vistas. El modelo de Metabase se guarda en su base propia y no modifica la base de datos analizada.

**21. ¿Cómo sabes que los números de Metabase son correctos?**
Los comparé con el cuaderno: la serie diaria coincide, el top 10 de países sale en el mismo orden, los tres números (23, 6,9 y 4,65) coinciden y la tabla de los 10 mayores es igual salvo el orden de los empates. No he hecho una comparación fila a fila.

**22. ¿Por qué el Top 10 es de barras horizontales?**
Los nombres de país son largos; en horizontal caben enteros y se ven todas las cifras. En vertical los nombres salían inclinados y se ocultaban cifras.

**23. ¿Qué criterios de diseño aplicaste al dashboard?**
Lectura en Z (números arriba, detalle abajo), pocas gráficas, un solo color para no sugerir categorías, barras desde cero, ejes y columnas en español y una nota que dice qué cubren los datos. Salen de las sesiones 10 y 11.

**24. ¿Qué limitaciones tienen los datos del dashboard?**
El periodo «en vivo» es corto (hasta el 22/11 según el dashboard; por confirmar si la base llega al 23/11) porque el sistema estuvo apagado, así que «M≥5 por día» se basa en pocos días. Además, la mediana en vivo (23) es menor que la de 2025 (43) y no sé aún por qué.

**25. ¿Dónde está guardado el dashboard?**
En el volumen de la base propia de Metabase en mi PC, no en Git. Por eso guardé una exportación en PDF en la carpeta `metabase/`. Para usarlo hacen falta PC, túnel y laboratorio encendidos.

## Cuaderno y MCP (sesión 6)
**26. ¿Qué muestra tu cuaderno y cómo se conecta a la base?**
Se conecta a PostgreSQL como `lector` (solo lectura) por el túnel SSH y muestra un cuadro de mando con indicadores, gráficas (serie diaria, top 10 de países, histograma) y tablas (los 10 mayores y un resumen de calidad del dato). La contraseña se pide con `getpass`, no está escrita en el código.

**27. ¿Qué es un MCP y para qué sirve aquí?**
Es un conector que permite a un agente de IA usar una herramienta con órdenes en lenguaje natural. Aquí serviría para pedirle que cree preguntas, modelos o dashboards. No lo he implantado todavía: es una ampliación.

**28. ¿Por qué no le darías a un agente permisos de escritura sobre la base real?**
Porque rompe el mínimo privilegio: hoy `lector` no puede escribir ni borrar. Con el MCP de Metabase el agente crea modelos y dashboards en la base propia de Metabase, sin tocar la base de datos analizada. Si hicieran falta vistas de PostgreSQL, usaría un usuario aparte con permiso solo en un esquema propio (propuesta sin probar).

**29. ¿Por qué hablas de KPIs sin objetivos?**
Son indicadores clave del periodo (mediana diaria, mayor terremoto, M≥5 por día), pero no he inventado metas porque no tengo un criterio que las justifique. Si hace falta fijar objetivos, necesito que se definan con una referencia.

## Entrega web y datos (sesión 7)
**30. ¿Cómo has entregado el cuadro de mando y por qué así?**
Como una página web pública (Netlify) con el dashboard interactivo y otra con el cuaderno exportado a HTML. Además dejé preparado un enlace en directo (Jupyter + ngrok con login de Google) por si lo piden. Así cubro que lo vea sin instalar nada y que pueda comprobar cómo se conecta a la base.

**31. ¿Cómo protegiste el acceso en directo?**
ngrok va en un contenedor con una política que exige login de Google y solo deja pasar a los correos de una lista (otro correo recibe 403); además Jupyter pide un token. El archivo con los correos y el token no están en Git.

**32. ¿Por qué quitaste el nombre de la clave SSH del cuaderno público?**
La página es pública. Sin la clave privada no se entra, pero el nombre de la clave y el usuario dan pistas que el profesor no necesita para evaluar. Lo dejé genérico (`<clave>`, `<usuario>`).

**33. ¿Por qué mediana y no media para el KPI diario?**
La mediana no se distorsiona con días raros (un día con una réplica grande). Pero el resultado 23 frente a 43 depende de que nuestros datos en vivo estén completos, y eso tiene una limitación (ver pregunta 34).

**34. En vivo tienes 23 al día y en 2025 había 43. ¿Es real?**
Con cuidado: no lo sé del todo. Comparé nuestra base con el catálogo oficial de USGS para el mismo periodo y salen unos «setecientos y pico» eventos frente a 495 en la base, así que una parte importante parece captura incompleta, no menos terremotos. Con esa cifra la diferencia con 2025 sería menor (unos 30-35 al día, cálculo aproximado). La explicación más probable es que el sistema no estuvo encendido las 24 h: lo tuve en marcha a ratos cada día antes de la entrega, y el feed en vivo solo ofrece las últimas 24 horas. No lo he medido día a día. (Completar con la cifra exacta.)

**35. ¿Qué es «comparar con el catálogo»?**
USGS tiene dos fuentes: el feed en vivo (rápido, a veces incompleto) y el catálogo revisado (el histórico de 2025 sale de ahí). Contar los eventos del catálogo para mis fechas y compararlos con mi base me dice cuánto me falta.

**36. ¿Por qué los días sin terremotos cuentan como cero?**
Si solo contara los días con eventos, la media saldría inflada. Con M≥4 es raro que no haya ninguno, pero el cálculo debe incluirlos.

**37. ¿Por qué no hay columna «Tipo» en la tabla de los 10 mayores?**
Porque los 10 son de tipo `mww` (magnitud de momento): una columna igual en todas las filas no informa. Lo dejé escrito en el subtítulo de la tabla.

**38. ¿Por qué hay solo tres KPI y sin objetivos?**
Son indicadores descriptivos del periodo. La sesión 11 recomienda objetivo o umbral; según tengo entendido, el profesor dijo de palabra que no hacía falta, pero no lo tengo por escrito. No he inventado metas sin una referencia que las justifique.

## Rúbrica y mejoras (sesión 8)
**39. ¿Cómo cumple tu cuaderno la rúbrica del profesor?**
Se conecta a la base con un usuario de solo lectura, cruza con países con `LEFT JOIN` para no perder el 78 % sin país, calcula 3 KPIs con contexto (2025), dibuja línea, barras ordenadas, histograma y tabla, está documentado por fases y termina con 5 conclusiones. Lo que me falta y voy a mejorar: filtros, mapa, variables derivadas y «En el mar», y leer la contraseña de una variable de entorno.

**40. ¿Para quién es el cuadro de mando?**
Para divulgación (público interesado y el equipo del observatorio). No es una herramienta de alerta ni de protección civil y no predice terremotos.

**41. ¿Qué conclusiones sacas?**
(1) El periodo en vivo parece más tranquilo que 2025 (mediana 23 frente a 43), pero es orientativo porque el sistema no estuvo encendido las 24 h. (2) Los grandes terremotos son raros y con pocos días no se pueden comparar (M6,9 frente a M8,8; M≥5 a 4,65 frente a 5,83 por día). (3) El 88 % de los M≥4 de 2025 fueron M4,0-4,9 y solo 145 llegaron a M≥6. (4) El ranking por países solo cuenta los que tienen país (78 % sin país). (5) En el mapa, el 64 % de los epicentros son superficiales y 48 de los 50 profundos están en el Pacífico occidental. (6) Mejora: dejar el sistema encendido y ampliar filtros (país, fechas) y el mapa con 2025.

**42. ¿Qué mejorarías si tuvieras más tiempo?**
Ya están los filtros, el mapa, las variables derivadas, SQLAlchemy y la contraseña por variable de entorno. Faltaría: filtro por país concreto y por rango de fechas, el mapa también con 2025, y capturar datos de forma continua (el sistema no estuvo encendido las 24 h).

**43. ¿Cómo funciona la interactividad?**
Un menú desplegable con 9 combinaciones: magnitud mínima (4, 5 o 6) y zona (todo el mundo, solo con país, solo en el mar). Plotly dibuja todas las combinaciones y solo deja visible la elegida, así que funciona en el HTML publicado sin base de datos. Al elegir, cambian las tarjetas, la línea, los países, el histograma y la tabla, y 2025 se recalcula con el mismo filtro. En el mapa, el tooltip enseña lugar, fecha, magnitud y profundidad.

**44. ¿Por qué un solo menú y no dos?**
Plotly no permite que dos menús se coordinen entre sí: cada botón define qué se ve. Con un menú de 9 combinaciones no se rompe nada.

**45. ¿Qué enseña el mapa?**
Los 495 terremotos M≥4 del periodo en vivo: 317 superficiales (64 %), 128 intermedios y 50 profundos. Se concentran en el borde del Pacífico y el sudeste asiático, y 48 de los 50 profundos están en el Pacífico occidental. Es una foto de 23 días: no predice dónde ocurrirán los próximos. No depende del menú.

**46. ¿Por qué `cuaderno.html` no sale en blanco?**
El exportador de Jupyter no dibuja el formato JSON de Plotly; antes de exportar convertimos cada figura a HTML con la librería incluida. El mapa de fondo se descarga de internet al abrirlo.

