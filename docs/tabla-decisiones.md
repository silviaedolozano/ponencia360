# Decisiones de la tabla

## ¿Qué datos voy a tabular? (ejemplo: "Ventas mensuales por región")

Voy a crear una tabla de convocatorias de congresos. La tabla permitirá ver y comparar el plazo de presentación de propuestas así como los datos de los eventos.

## ¿Cuáles son encabezados de fila? (ejemplo: "Región: Madrid, Barcelona, Valencia")

En cada fila voy a poner una convocatoria que voy a identificar con el nombre del congreso

## ¿Cuáles son encabezados de columna? (ejemplo: "Mes: Enero, Febrero, Marzo")

Las columnas de la tabla harán referencia a la información del congreso: Nombre del evento, fecha, fin de la convocatoria, modalidad, ubicacion y estado. 

## ¿Hay totales? (ejemplo: "Fila de TOTAL al pie")

La tabla tendrá al final el numero total de las convocatorias mostradas y la cantidad de convocatorias abiertas

## Decisión técnica significativa

Decidí utilizar `scope="row"` en la primera celda de cada fila porque el nombre del congreso identifica todos los datos de esa fila. 

Así, un lector de pantalla puede relacionar cada fecha, modalidad, ubicación y estado con su congreso correspondiente.

## Error encontrado y corrección com la IA

El pie de página aparecía antes de la tabla aunque en el código estaba escrito después y yo no estaba siendo capaz de encontrar el fallo. He pedido ayuda a Chatgpt para poder ver donde estaba mi error en el codigo: El problema era que faltaba la etiqueta de cierre `</table>`. Al añadirla antes de `</main>`, el navegador volvió a mostrar los elementos en el orden correcto.

## Registro de versiones
Versión 1 realizada el dia 10 de noviembre 2026
Versión final 17 de noviembre 2026
Grabación del video y entrega 22 de diciembre 2026

