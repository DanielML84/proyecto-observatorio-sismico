# Recopilatorio · Qué ha pedido el profesor (práctica de acceso seguro)

**Aviso importante:** no existe enunciado escrito. Todo lo de abajo es lo que Daniel ha ido contando que dijo el profesor
(en clase o en la plataforma). Son palabras de Daniel, no del profesor, salvo donde se cita el título exacto del apartado de entrega.
Última revisión: martes 01/12/2026.

Leyenda: 🟢 lo dijo el profesor (según Daniel) · 🔵 decisión nuestra · ❓ no lo sé

---

## 1. Cronología de lo que dijo el profesor

| Fecha | Qué dijo (según Daniel) | Tipo |
|---|---|---|
| 26/11 (clase) | Explicó en la pizarra cómo acceder a una base de datos de forma segura (motivo: ataques). **No hay enunciado**: quiere ver cómo nos buscamos la vida | 🟢 |
| 26/11 | Lo que Daniel retuvo: Docker + `ngrok http`; Jupyter en Docker (puerto 8888); `ngrok tcp 5432` **prohibido**; AWS EC2 → bastión → Docker con PostgreSQL; par de claves SSH; `psycopg` para Colab; herramientas PGP para generar claves y cifrar | 🟢 |
| 26/11 | La **huella digital** es la firma usada en SSH: se comprueba la del servidor en la primera conexión | 🟢 |
| 26/11 | **Aprobó el plan:** PostgreSQL en el PC dentro de Docker sin puertos; una sola puerta `ngrok http` con login de Google; detrás, cada uno en su contenedor: panel con cuadro de mando, API de solo lectura y Jupyter con usuario de solo lectura | 🟢 |
| 26/11 | Quiere **además el bastión en AWS** para practicar y conocerlo | 🟢 |
| 30/11 (clase) | Montar **Metabase** en un contenedor, conectarlo a la base real, crear vistas/tablas personalizadas y cuadros de mando. Se pueden enlazar CSVs aparte. **Da igual local o AWS** | 🟢 |
| 01/12 (plataforma) | Apartado de entrega, título exacto: *«Entrega un cuaderno Colab/Jupyter que se conecte a tu base de datos del proyecto de observatorio de terremotos y muestre un cuadro de mandos con KPI's, gráficas y resumen de datos (tablas, etc...)»* | 🟢 |
| 01/12 | **Entrega: jueves 03/12/2026** | 🟢 |
| 01/12 | Dijo que **dejemos el ordenador encendido el jueves** | 🟢 |
| 01/12 | Se podría conectar un **MCP con un agente** para pedirle que manipule cosas (crear vistas, etc.). Daniel: es **ampliación**, lo del jueves es lo seguro | 🟢 |
| 01/12 | Ha habilitado un **sitio para poner el enlace**, que estará activo el jueves | 🟢 |
| 01/12 | Daniel le ha escrito pidiéndole el correo de Google con el que entrará (**sin respuesta aún**) | ❓ |

## 2. Cómo lo ha entendido Daniel (interpretación suya, no confirmada)

- El profesor **no ejecutará** el cuaderno, **solo quiere verlo**.
- Quiere **pulsar un enlace y que aparezca el cuadro de mandos**; si además pudiera manipular algo, mejor.
- Motivo probable de dejar el PC encendido: que el enlace funcione en directo. **Sin confirmar.**

## 3. Lo que NO ha dicho el profesor (y hemos tenido que decidir nosotros)

| Tema | Qué hemos hecho | Riesgo |
|---|---|---|
| ¿KPIs con objetivos? | 3 indicadores rotulados como KPI **sin objetivos** (decisión del 28/11, mantenida el 01/12) | ❓ Puede esperar objetivos |
| ¿Un EC2 o dos? | Una sola (opción A) | ❓ |
| ¿Cifrado asimétrico es lo esperado? | GPG asimétrico | ❓ |
| ¿Ejecuta o solo lee? | Plan doble: enlace en directo (Jupyter + ngrok + Google) y plan B (PDF + cuaderno con salidas guardadas) | Bajo: cubre las dos |
| «Puerta única» con panel + API + Jupyter | Solo está Jupyter detrás de ngrok. Panel y API en contenedor: **no hecho** | ❓ No sé si lo espera el jueves |
| ¿Metabase visible para el profesor? | Hecho en local + PDF del dashboard. Detrás de ngrok: pendiente | ❓ El plan gratuito de ngrok tiene una sola dirección |
| Criterios de nota | Ninguno publicado | ❓ |

## 4. Estado de lo entregable del jueves (a 01/12 por la tarde)

| Pieza | Estado |
|---|---|
| Cuaderno con KPIs, gráficas, tablas y resumen, conectado a la base (usuario `lector`) | ✅ Hecho y revisado (25 celdas, salidas guardadas, sin secretos) |
| Cuaderno visible por enlace (Jupyter en Docker + ngrok + login de Google + token) | ✅ Probado desde otro dispositivo. Falta añadir el correo del profesor |
| Plan B (PDF del dashboard + cuaderno con salidas) | ✅ Existe |
| Metabase local + dashboard | ✅ Hecho (solo visible en el PC de Daniel) |
| MCP con agente | ⬜ Opcional, no empezado |

## 5. Preguntas que solo el profesor puede contestar (en orden de importancia)

1. ¿Espera **objetivos** en los KPIs, o basta con indicadores descriptivos?
2. ¿Va a **abrir el enlace en directo** o solo mirar un archivo? ¿Para qué quiere el PC encendido?
3. ¿Qué **correo de Google** usará? (ya preguntado)
4. ¿Se espera también el **panel y la API detrás de ngrok** (plan del 26/11), o con el cuaderno basta?
5. ¿Hay **criterios de evaluación** para esta práctica?

## 6. Datos que conviene tener claros antes de la defensa

- Periodo en vivo con días completos: 31/10 → 22/11/2026 (el 23/11 está incompleto y se excluye).
- Mediana diaria M≥4: **23** en vivo frente a **43** en 2025. **No sé la causa.**
- El **78 %** de los terremotos de 2025 no tiene país asignado (la mayoría ocurre en el mar).
- Base real: 23.772 eventos; 18.830 con M≥4 sin datos de prueba.
