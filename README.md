# Ponencia360

Ponencia360 es una página web destinada a recopilar y organizar información sobre congresos, ediciones, convocatorias, ponentes y ponencias.
Permitirá buscar eventos por temática, fecha, modalidad o ubicación y acceder a sus convocatorias e inscripciones oficiales.

## Descripción del proyecto

La información sobre congresos, jornadas y convocatorias para presentar ponencias se encuentra repartida entre las páginas web de diferentes entidades organizadoras. Esto dificulta localizar eventos, comparar sus características y conocer los plazos y requisitos para participar.

Ponencia360 pretende reunir esta información en un catálogo común y facilitar su consulta. La web mostrará los datos de cada evento, sus diferentes ediciones, las convocatorias abiertas, las ponencias programadas y los ponentes participantes.

## Objetivos

- Reunir congresos y jornadas profesionales en un catálogo común.
- Diferenciar cada evento de sus distintas ediciones.
- Facilitar la búsqueda por temática, fecha, modalidad y ubicación.
- Mostrar las convocatorias abiertas para presentar ponencias.
- Relacionar las ponencias con sus ponentes y con la edición correspondiente.
- Facilitar el acceso a las páginas oficiales de inscripción o compra de entradas.
- Mantener actualizada la fuente y la fecha de revisión de la información.

## Modelo de información

| Entidad | Datos principales |
| --- | --- |
| **Evento o congreso** | Nombre, descripción, temática, organizador y web oficial. |
| **Edición** | Año, fecha de inicio, fecha de fin, modalidad y ubicación. |
| **Convocatoria** | Fecha límite, requisitos, temas aceptados, estado y enlace oficial. |
| **Ponente** | Nombre, biografía, especialidad y enlace profesional. |
| **Ponencia** | Título, resumen, ponente, horario y edición asociada. |
| **Ubicación** | Ciudad, país y sede. |

El ejemplo KDP Manager se ha tomado como referencia para organizar y consultar información estructurada. Sus elementos se adaptan al dominio de Ponencia360 de la siguiente manera:

| KDP Manager | Ponencia360 |
| --- | --- |
| **Catálogo de obras** | Catálogo de eventos y congresos. |
| **Obra** | Evento o congreso. |
| **Edición de una obra** | Edición concreta de un evento. |
| **Ficha de obra** | Ficha de evento, edición o ponencia. |
| **Autor** | Ponente. |
| **Datos de publicación** | Fechas, modalidad y ubicación de una edición. |
| **Buscador y filtros** | Búsqueda por temática, fecha, modalidad o ubicación. |

Esta adaptación permite reutilizar la idea de un catálogo con fichas relacionadas y distintos criterios de búsqueda. En lugar de gestionar publicaciones y autores, Ponencia360 organizará eventos, ediciones, convocatorias, ponencias y ponentes.


## Decisiones Semánticas

-Se ha utilizado nav para agrupar los enlaces principales y permitir la navegación entre las tres páginas.
-Cada documento contiene un único main, para identificar el contenido principal.
-La descripción del evento se organiza mediante section y un encabezado relacionado con aria-labelledby.


## Registro de error encontrado y su corrección

-Se utilizó inicialmente name="descripción" en una etiqueta meta. Se corrigió por name="description", que es el nombre reconocido por HTML.
-La ruta inicial de la imagen no incluía la carpeta imagenes. Se corrigió a imagenes/CIEB_2026_Zaragoza.jpg.
-Se revisó la posición de aria-current="page" para que identificara correctamente la página abierta.

## Vídeos

Los enlaces a las grabaciones se encuentran en `Evidencias/Videos/enlaces_videos.md`.

## Publicación

Repositorio de GitHub: https://github.com/silviaedolozano/ponencia360
Sitio web publicado con GitHub: https://silviaedolozano.github.io/ponencia360/



