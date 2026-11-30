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
Metabase pierde la conexión con la base del bastión y no puede consultar datos. Lo comprobaré al probarlo.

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
