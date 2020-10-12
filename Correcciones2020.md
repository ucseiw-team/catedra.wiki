# Grupo 1 (Juego PixelArt)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | -                                     |
| 4       | -                                    | -                                     |
| 5       | -                                    | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* El diagrama de flujo de estados del contenido, no refleja un flujo de estados (por ejemplo, "lienzo actual" no es un estado de la db). Y en las tablas de la db se nota también que falta realmente un campo estado para el lienzo, teniendo en su lugar una serie de campos booleanos por cada estado posible, contrario a lo que recomendábamos (guardado, bloqueado).
* Hay un problema similar con el usuario: en lugar de un campo estado, vemos booleanos para "conectado" y "baneado". Y además, cómo trackearían el campo "conectado"? Eso es muy raro, el manejo de sesiones se hace normalmente con cookies, y no hay forma de saber luego de una request, si el usuario sigue ahí mirando la pantalla o no (su pc puede estar encendida y el navegador con el sitio abierto, pero eso no quiere decir que el usuario esté ahí).
* En el modelo de datos hay varios campos que son "lista de ...". Eso no es algo que se haga en bases de datos relacionales, ahí les están faltando tablas extras (ej: una tabla de integrantes de grupos, en lugar de un campo "lista de usuarios"). Este es un error bastante grave en tema de manejo de dbs.
* En la consigna de la entrega 3, pedimos que los usuarios puedan pintar el lienzo. Asumíamos que eso implicaba poder pintar del color elegido, y que el pixel quede efectivamente guardado con ese color. Viendo cómo está escrito en la entrega, entiendo que se pueda haber malentendido. Pero para resolverlo entonces, inclúyanlo para la siguiente fecha de entrega.
* En el flujo de páginas, faltaría todo lo que tiene que ver con las habilidades que los usuarios pueden utilizar.

### Otras observaciones:

* Junto al flujo de estados de usuarios, hay varios flujos más relacionados aparentemente con las habilidades. No era parte de la entrega2, pero aparte de eso, no suena a que las habilidades vayan a tener un estado en el usuario, que vaya cambiando en la db. No son más cosas que simplemente se hacen click y se usan? A lo sumo guardando la fecha del último uso, para saber si se pueden o no usar, y algún contador de usos restantes?
* En los flujos de estados del contenido, hay un par de diagramas extras que no son flujos de estados, y que me resultaron un poco confusos.
* En sus entregas van a tener considerablemente más trabajo de frontend que los demás grupos, por lo que vamos a ir regulando para que el trabajo de backend sea un poco mejor, compensando. Pero no se cuelguen con dudas y demás, pregunten a tiempo, porque muy probablemente vayan a tener problemas que incluso para nosotros (profes) pueden llegar a ser complicados de resolver.

# Grupo 2 (Running)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | -                                     |
| 4       | -                                    | -                                     |
| 5       | -                                    | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* En el flujo de páginas de eventos, faltaría todo lo relacionado a cargar un evento. 
* En el flujo de páginas de eventos, falta la posibilidad de volver a la lista de eventos desde el detalle de un evento en particular, y desde la subida de fotos. También faltaría la posibilidad de cancelar la subida de la foto.
* Al cargar entrenamientos, se piden duración y tiempo estimado como números, pero en ninguna parte se aclara qué son. Días? Horas? Otra cosa?

### Otras observaciones:

* Hay que tener en cuenta el riesgo de gente no profesional posteando métodos de entrenamiento que puedan afectar a la salud de otra gente. Limitamos quién postea? Se cubren legalmente de alguna forma? etc.
* La UI en varias partes (especialmente eventos y entrenamientos) es un poco "sistema de gestión". Habría que ver cómo pensarlo, no es fácil, pero como está hoy en día me parece que no sería muy práctico para los usuarios. Y no me refiero a la cuestión de estética, de si es lindo o feo, sino a cosas de usabilidad y cómo mostrar la info (ej: una tabla para los entrenamientos).
* Por qué agregaron a mano un campo id_evento en el modelo de eventos? Porque es prácticamente idéntico a lo que les habría agregado django por default (como en todos los demás modelos).

# Grupo 3 (Lectoescritores)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | Aprobada, pero un detalle a corregir | -                                     |
| 4       | -                                    | -                                     |
| 5       | -                                    | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* Sería importante que las cosas que son links o botones, se diferencien un poco mejor de lo que es texto. Por ejemplo, al ver el detalle de un escrito, los links de editar, publicar, etc, se re confunden con el texto mismo del escrito.

### Otras observaciones:

* La review de sitios anteriores se hizo casi principalmente en base a diseño, hubiera estado bueno considerar más de la funcionalidad.
* Cómo sabrían si alguien leyó un escrito? Visitar la página es suficiente? Tiempo? Y si simplemente dejé la pestaña abierta? Etc.
* A la cuenta del repo en github le faltan más patillas para poder llevar ese nombre :)
* En los escenario de uso de usuarios reviewer y moderador, pasa lo que pasaba con el del usuario lector antes: no es tan cárlo *cómo* hacen las cosas que dice que van a hacer (ej: el moderador, dónde ve esas cosas? cómo banea? etc). Igualmente se los consideramos aprobados, pero como consejo, es buena idea tratar de pensar esas cosas para saber qué es el trabajo que hay que hacer en el sitio (ej: darse cuenta de que hace falta un panel de moderación, etc).
* Genial que implementaron login con la cuenta de Google!
* Quién es el usuario "unidad_de_simulacion_militar_latina"???

# Grupo 4 (Recetas)

| Entrega | Estado en la primer fecha                        | Estado en la segunda fecha            |
|---------|--------------------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes             | Aprobada                              |
| 2       | No aprobada, detalles a corregir                 | Aprobada                              |
| 3       | No aprobada, correcciones y consignas pendientes | -                                     |
| 4       | -                                                | -                                     |
| 5       | -                                                | -                                     |
| 6       | -                                                | -                                     |

### Correcciones pendientes:

* Al editar el perfil, el usuario tiene un montón de campos que no debería para nada ver: se puede auto convertir en super usuario, se puede auto otorgar permisos, cambiar la fecha de login, etc.
* Falta la funcionalidad de poder seguir a usuarios.
* En el diagrama de flujo de estados, la flecha de la acción en la que el usuario elimina una receta, debería salir del estado "Activa", ya que es el estado en el que estaría dicha receta antes de ser eliminada. 
* El mismo problema se ve en el diagrama de flujos del estado de seguidor. 
* Y también en el del usuario, pero en esta entrega no era necesario hacer el diagrama de flujo de estados de usuarios, que ya era parte de la entrega anterior. Pero al mismo tiempo veo que sacaron ese flujo de estados de la otra entrega, y dejaron en su lugar algo que no es un flujo de estados.

### Otras observaciones:

* En el escenario de uso del moderador, no es tan cárlo *cómo* hacen las cosas que dice que van a hacer (ej: el moderador, dónde ve esas cosas? cómo banea? etc). Igualmente se lo consideramos aprobado, pero como consejo, es buena idea tratar de pensar esas cosas para saber qué es el trabajo que hay que hacer en el sitio (ej: darse cuenta de que hace falta un panel de moderación, etc).

# Grupo 5 (Salas de chat)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | Aprobada                             |                                       |
| 3       | No aprobada, detalles a corregir     | -                                     |
| 4       | -                                    | -                                     |
| 5       | -                                    | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* En el flujo de páginas, faltarían formas de volver/salir de la página de perfil de usuario.
* Al crear una sala de chat, uno de los campos es "Duration", pero no especifica en qué (horas? días? etc)
* Sería importante poder ver en algún lugar, las salas de chat a las que me uní. Para no tener que volver a buscarlas en el listado global cada vez que quiero entrar.

### Otras observaciones:

* No hacía falta poner dirección en los perfiles de usuario, porque es algo que no afecta a cómo ese usuario va a usar el sitio :)
* Gracias por tomarse el trabajo de hacer un índice :)
* Un tema importante a pensar sería cómo evitar el spam, gente que se una a cientos de salas a postear publicidad (incluso bots), creando cuentas falsas cuando le borran sus cuentas, etc.
* Reddit tiene la posibilidad de administrar/moderar los subreddits (el creador puede hacerlo, y puede delegarlo también).
* Felicitaciones! primer grupo del 2020 que aprueba una entrega al primer intento! :)
* Pregunta: no hay forma de solo ver una sala de chat sin unirse?

# Grupo 6 (Campings)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | -                                     |
| 4       | -                                    | -                                     |
| 5       | -                                    | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* Las restricciones del tamaño de imagen para el banner son bastante restrictivas, te fuerzan a subir imagenes en bastante mala resolución.
* Faltaría la funcionalidad de reviews de campings. O si los comentarios se van a utilizar para eso, entonces agregarles un poco más de capacidad: que se pueda puntuar de alguna forma, que se pueda poner un texto más largo, etc.

### Otras observaciones:

* Genial que ya están indagando en cómo darle estilo :)
* Bien ahí usando messages para el mensaje del mail de activación de la cuenta, recuérdenme comentarle al resto de los grupos.
* Me llevó tiempo, pero recién ahora caigo el por qué del nombre, es genial :D

# Grupo 7 (Comunidades educativas)

| Entrega | Estado en la primer fecha                        | Estado en la segunda fecha            |
|---------|--------------------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes             | Aprobada                              |
| 2       | No aprobada, faltan items                        | Aprobada                              |
| 3       | No aprobada, correcciones y consignas pendientes | -                                     |
| 4       | -                                                | -                                     |
| 5       | -                                                | -                                     |
| 6       | -                                                | -                                     |

### Correcciones pendientes:

* Falta el flujo de estados del contenido.
* Cuando el usuario entra a cualquier publicación, siempre ve el botón de editar, aunque no sea suya (no debería verlo). Y dispara un error si es usado.
* El uso de inputs de texto en modo solo lectura es bastante confuso para los usuarios. Piensen en cualquier sitio que usan normalmente: siempre que se muestra texto de solo lectura, no se hace en un input.
* No existe mecanismo para solicitar la prestación del servicio (se pedía en la consigna).
* Al ver cualquier publicación, siempre aparece un recuadro con la información de contacto del usuario logueado (no de quien posteó la publicación, sino de mi mismo). Es un error y querían mostrar la información del autor? Si es así, no es muy buena idea, estarían haciendo públicos datos privados de todos los usuarios que posteen servicios. Mejor sería que exista algún mecanismo para ponerse en contacto dentro del sitio mismo.
