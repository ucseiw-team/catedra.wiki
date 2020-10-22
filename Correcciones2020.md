# Grupo 1 (Juego PixelArt)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | Aprobada                              |
| 4       | No aprobada, detalles a corregir     | -                                     |
| 5       | No aprobada, faltan items            | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* [General] Tienen archivos `.pyc` y directorios `__pycache__` agregados al repo. Esas cosas no se tienen que agregar al repo, son caches locales de cada máquina, y generan problemas a la hora de trabajar en otras máquinas.
* [E5] Falta algún mecanismo para que los moderadores o administradores puedan listar las denuncias y decidir qué hacer con cada una.
* [E5] El proyecto no corre localmente, por lo que no pude probar la búsqueda de texto completo (falla con este error: http://linkode.org/#dIaSINV93QEfub0ZALRDx6 que seguramente pueden resolver poniendo un valor que funcione como default si no existe la variable de entorno). Recuerden que tiene que poder correr en un entorno nuevo localmente (luego de instalar las dependencias del requirements.txt).
* [E4] Al intentar comentar en un post del foro, el usuario no debería tener que elegir de un combo a cuál post quería comentar, sino que tiene que ser el post en el cual hizo click en comentar. Imaginen que esa lista va a crecer además muchísimo. Imaginen cómo sería por ejemplo en reddit, tener que elegir de un combo a qué post de reddit estabas queriendo comentar.
* [E4] Al guardar el comentario, debería volverse al post que se estaba viendo, y no a la lista global y tener que volver a buscarlo a mano.
* [E4] Sería muy importante mostrarle de alguna manera al usuario el tiempo que le queda para volver a pintar un pixel, o al menos un indicador de si ya puede o no hacerlo, para que no tenga que andar probando y viendo si pasa o no algo.

### Otras observaciones:

* En sus entregas van a tener considerablemente más trabajo de frontend que los demás grupos, por lo que vamos a ir regulando para que el trabajo de backend sea un poco mejor, compensando. Pero no se cuelguen con dudas y demás, pregunten a tiempo, porque muy probablemente vayan a tener problemas que incluso para nosotros (profes) pueden llegar a ser complicados de resolver.
* Hay un par de tablas que están modeladas más complejas de lo que haría falta, lo que seguramente les va a complicar bastante el código. Por ejemplo: Pixel y Lienzo/Pixel (podría simplemente tenerse el modelo Pixel, o el mismo pixel va a pertenecer a más de un lienzo a la vez? Y lo mismo con Jugada y Jugada/Lienzo).
* Felicitaciones por sacar andando la grilla sincronizada entre usuarios, es una feature bastante fuera de lo normal para lo que enseñamos en la materia, y lo lograron con bastante poca ayuda de nuestra parte :)
* Genial la idea de denunciar regiones de la grilla!

# Grupo 2 (Running)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | Aprobada                              |
| 4       | No aprobada, detalles a corregir     | -                                     |
| 5       | Aprobada                             | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* [General] Tienen archivos `.pyc` y directorios `__pycache__`, la db local (`db.sqlite3`), los índices de whoosh (`whoosh_index`) y archivos de config de editores (`.vscode`) agregados al repo. Esas cosas no se tienen que agregar al repo, son caches y datos locales de cada máquina, y generan problemas a la hora de trabajar en varias máquinas.
* [E4] Sería mucho más práctico si al estar en una categoría dentro del foro, el usuario pudiese ahí mismo hacer click en un botón para crear un tema en esa categoría. Como está hoy es bastante poco intuitivo, al punto de que casi lo doy por no hecho, por lo escondida que estaba la feature ;) Imaginen esto: están en muchos grupos de facebook, no? Cómo sería de práctico que para postear un nuevo post en un grupo de facebook que están viendo en este momento, tuviesen que salir del grupo e ir a "mis posts", scrollear hasta abajo de todo, "nuevo post", y ahí elegir de vuelta para qué grupo era que querían postear, eligiendo de un combo. Si lo que los complicó es cómo armar un form con la categoría oculta y ya elegida, avisen y los ayudamos!
* [E4] Un detalle, pero en el flujo de páginas de la parte de eventos, faltan todas las acciones de guardar. Eso o pensaron en un sitio solo-lectura :p

### Otras observaciones:

* Hay que tener en cuenta el riesgo de gente no profesional posteando métodos de entrenamiento que puedan afectar a la salud de otra gente. Limitamos quién postea? Se cubren legalmente de alguna forma? etc.
* La UI en varias partes (especialmente eventos y entrenamientos) es un poco "sistema de gestión". Habría que ver cómo pensarlo, no es fácil, pero como está hoy en día me parece que no sería muy práctico para los usuarios. Y no me refiero a la cuestión de estética, de si es lindo o feo, sino a cosas de usabilidad y cómo mostrar la info (ej: una tabla para los entrenamientos). La parte de eventos por ejemplo tiene más sentido :)
* Por qué agregaron a mano un campo id_evento en el modelo de eventos? Porque es prácticamente idéntico a lo que les habría agregado django por default (como en todos los demás modelos).

# Grupo 3 (Lectoescritores)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | Aprobada, pero un detalle a corregir |                                       |
| 4       | No aprobada, detalles a corregir     | -                                     |
| 5       | No aprobada, faltan items            | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* [General] Tienen archivos `.pyc` y directorios `__pycache__`, la db local (`db.sqlite3`), los índices de whoosh (`whoosh_index`) y archivos de config de editores (`.vscode`) agregados al repo. Esas cosas no se tienen que agregar al repo, son caches y datos locales de cada máquina, y generan problemas a la hora de trabajar en varias máquinas.
* [General] Se está rompiendo el editor de texto para los comentarios, expandiéndose fuera de su columna y quedando detrás de la columna lateral.
* [E5] El proyecto no corre localmente, por lo que no pude probar la búsqueda de texto completo (falla al intentar registrar un usuario con una db limpia, con este error: http://linkode.org/#TXWKrRUO9sqxMAXiKgBNu6 ). Recuerden que tiene que poder correr en un entorno nuevo localmente (luego de instalar las dependencias del requirements.txt), y con una db de cero (la db que tienen no debería estar en el repo, por lo que para probar la estoy borrando y corriendo un migrate para que se vuelva a crear una limpia).
* [E4] Los números de seguidores y seguidos no parecieran ser correctos (por ejemplo, seguí a una persona y en *su* perfil ahora seguidos dice 1).
* [E4] Detalle: la puntuación media que se muestra debería estar redondeada a un decimal o quizás a entero.
* [E4] Interesante la detección de lectura, ya pueden sacar el alert. Pero con que se le indique al usuario nos rereferíamos a que pueda saber qué cosas ya leyó y qué cosas no, para saber qué cosas tiene pendientes de leer (por ejemplo, en la lista de la home resaltar de alguna forma las cosas no leídas, etc).

### Otras observaciones:

* La review de sitios anteriores se hizo casi principalmente en base a diseño, hubiera estado bueno considerar más de la funcionalidad.
* Cómo sabrían si alguien leyó un escrito? Visitar la página es suficiente? Tiempo? Y si simplemente dejé la pestaña abierta? Etc.
* A la cuenta del repo en github le faltan más patillas para poder llevar ese nombre :)
* En los escenario de uso de usuarios reviewer y moderador, pasa lo que pasaba con el del usuario lector antes: no es tan cárlo *cómo* hacen las cosas que dice que van a hacer (ej: el moderador, dónde ve esas cosas? cómo banea? etc). Igualmente se los consideramos aprobados, pero como consejo, es buena idea tratar de pensar esas cosas para saber qué es el trabajo que hay que hacer en el sitio (ej: darse cuenta de que hace falta un panel de moderación, etc).
* Genial que implementaron login con la cuenta de Google!
* Quién es el usuario "unidad_de_simulacion_militar_latina"???
* Me esmeré en uno de los comentarios.

# Grupo 4 (Recetas)

| Entrega | Estado en la primer fecha                        | Estado en la segunda fecha            |
|---------|--------------------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes             | Aprobada                              |
| 2       | No aprobada, detalles a corregir                 | Aprobada                              |
| 3       | No aprobada, correcciones y consignas pendientes | Aprobada                              |
| 4       | No aprobada, detalles a corregir                 | -                                     |
| 5       | No aprobada, faltan items                        | -                                     |
| 6       | -                                                | -                                     |

### Correcciones pendientes:

* [General] Tienen archivos `.pyc` y directorios `__pycache__`, la db local (`db.sqlite3`), los índices de whoosh (`whoosh_index`) y archivos de config de editores (`.idea`) agregados al repo. Esas cosas no se tienen que agregar al repo, son caches y datos locales de cada máquina, y generan problemas a la hora de trabajar en varias máquinas.
* [E5] El proyecto no corre localmente, por lo que no pude probar la búsqueda de texto completo (falla con este error: http://linkode.org/#2vXMTzLr64MdRcNnyxulN1 ). Recuerden que tiene que poder correr en un entorno nuevo localmente (luego de instalar las dependencias del requirements.txt), con una db de cero (la db que está en el repo no debería estar tampoco, yo la estoy borrando para ejecutar todo de cero).
* [E5] Falta algún mecanismo para que los moderadores o administradores puedan listar las denuncias y decidir qué hacer con cada una.
* [E5] Es posible autodenunciarse, cosa que es rara. Revisen si querían hacerlo de verdad, o si es un bug.
* [E4] Veo que puede indicar a quién seguimos y a quién no, pero la funcionalidad de seguir implicaba que en alguna parte uno vea las cosas de las personas a las que sigue. No pudimos encontrar eso, está muy escondido? Si no estaba y fue mal entendido respecto a hasta qué parte de la feature hacía falta hacer, acordemos que esté entonces para la próxima entrega.
* [E4] Al mostrar la receta, sería importante separar o distinguir de alguna forma la sección de ingredientes vs la sección de la receta en sí, ya que se la piden como cosas separadas al usuario.
* [E4] Sería práctico poder entrar a la receta haciendo click en su nombre, en lugar de tener que buscar el link medio escondido abajo de todo.

### Otras observaciones:

* En el escenario de uso del moderador, no es tan cárlo *cómo* hacen las cosas que dice que van a hacer (ej: el moderador, dónde ve esas cosas? cómo banea? etc). Igualmente se lo consideramos aprobado, pero como consejo, es buena idea tratar de pensar esas cosas para saber qué es el trabajo que hay que hacer en el sitio (ej: darse cuenta de que hace falta un panel de moderación, etc).
* Espero que les guste la receta familiar que subí (usuario foobar2). Es un secreto guardado por generaciones (dos generaciones, mi papá y yo. Y tampoco tan secreto porque le contamos a gente)
* Muy buena la decisión de customizar así el admin!

# Grupo 5 (Salas de chat)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | Aprobada                             |                                       |
| 3       | No aprobada, detalles a corregir     | Aprobada                              |
| 4       | No aprobada, correcciones pendientes | -                                     |
| 5       | No aprobada, faltan items            | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* [E5] El proyecto no corre localmente, por lo que no pude probar la búsqueda de texto completo (no me deja registrar usuarios nuevos porque nunca llega el email de activación, aunque tampoco tira ningún error. Recuerden configurar el backend de mail de consola para el proyecto localmente, así no reniegan con estas cosas). Recuerden que tiene que poder correr en un entorno nuevo localmente (luego de instalar las dependencias del requirements.txt).
* [E4] Hay algún problema con uno de los chats, el "lets test", ya que cuando posteo un mensaje no se ve en mi propia ventana. Tengo que refrescar la pantalla para verlo, y además muchas veces aparecen desordenados, hay algunos comentarios que quedan siempre debajo por más que son viejos. Pero hasta donde pude ver, me pasa solo en ese chat.
* [E4] Si los datos de login no son correctos, el form no lo indica de ninguna manera.
* [E4] Debajo del chat hay dos inputs para subir archivos, pero no queda claro para qué es cada uno, si son cosas diferentes o no.
* [E4] Al estar dentro de una sala de chat, sería importante ver el nombre de esa sala de chat.
* [E4 descubierto tarde!] La home de la web no tiene mucho sentido cuando uno ya está logueado, debería en su lugar ver las salas de chat y demás, y no el link a registrarse, no?

### Otras observaciones:

* No hacía falta poner dirección en los perfiles de usuario, porque es algo que no afecta a cómo ese usuario va a usar el sitio :)
* Gracias por tomarse el trabajo de hacer un índice :)
* Un tema importante a pensar sería cómo evitar el spam, gente que se una a cientos de salas a postear publicidad (incluso bots), creando cuentas falsas cuando le borran sus cuentas, etc.
* Reddit tiene la posibilidad de administrar/moderar los subreddits (el creador puede hacerlo, y puede delegarlo también).
* Felicitaciones! primer grupo del 2020 que aprueba una entrega al primer intento! :)
* Pregunta: no hay forma de solo ver una sala de chat sin unirse?
* Felicitaciones por tener el repo más libre de archivos incorrectos del 2020 :) (como la db, archivos pyc, etc).
* Sería útil proveer algunos defaults razonables en los campos de límites de mensajes y duración de la sala, cosa de que el usuario no los tenga que "pensar" si no quiere. O incluso dejarlos vacíos para permitir crear una sala sin limitaciones ni duración.
* En la indexación de las salas, podría ser útil incluir los nombres de los tags que tiene, para que si el usuario busca con una palabra que es un tag, le encuentre también salas tagueadas con ese tag.

# Grupo 6 (Campings)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, detalles a corregir     | Aprobada                              |
| 3       | No aprobada, correcciones pendientes | Aprobada                              |
| 4       | No aprobada, detalles a corregir     | -                                     |
| 5       | No aprobada, faltan items            | -                                     |
| 6       | -                                    | -                                     |

### Correcciones pendientes:

* [General] En la parte de foro, los comentarios tienen unos textos de debug que seguro no deberían verse ("esto lo imprimo para ver nomás").
* [General] Tienen archivos `.pyc` y directorios `__pycache__`, la db local (`db.sqlite3`), varios virtualenvs (`env`, `venv`) y archivos de config de editores (`.idea`, `.vscode`) agregados al repo. Esas cosas no se tienen que agregar al repo, son caches y datos locales de cada máquina, y generan problemas a la hora de trabajar en varias máquinas.
* [E5] El proyecto localmente falla al actualizar o crear el índice de búsqueda de texto, por lo que no pude probar la búsqueda de texto completo (falla con este error: http://linkode.org/#iy0liaHuJVLNWN3KWU5zc5, probablemente porque en el directorio "Sitio" tienen una S mayúscula mientras que la app se llama "sitio" con minúscula). Recuerden que tiene que poder correr en un entorno nuevo localmente (luego de instalar las dependencias del requirements.txt).
* [E5] En el listado de denuncias no es posible ver los motivos por los cuales fueron denunciadas las respuestas. Podría ser suficiente con un texto que muestre la cantidad total por cada tipo, o algo del estilo.
* [E4] En un update reciente se rompió un poquito lo de los mensajes en la barra de arriba. Ahora es imposible cerrarlos, en su lugar al hacer click en la cruz, se despliega el menú de login.
* [E4] Pareciera que el usuario que solicita una reserva no está recibiendo ningún tipo de notificación cuando la reserva es aceptada o rechazada. O no lo estoy encontrando?
* [E4] Al crear una reserva, la web se recarga y sigue en el formulario de solicitar reserva, con todos los datos (y si vuelvo a hacer click en el submit, se vuelve a mandar otra solicitud nnueva). Lo ideal sería llevarlo a algún otro lado, con alguna indicación de que su reserva fue realizada. Quizás solucionar esto junto con lo anterior, teniendo una sección de "mis pedidos de reserva", donde las vea con su estado?

### Otras observaciones:

* Genial que ya están indagando en cómo darle estilo :)
* Bien ahí usando messages para el mensaje del mail de activación de la cuenta, recuérdenme comentarle al resto de los grupos.
* Me llevó tiempo, pero recién ahora caigo el por qué del nombre, es genial :D
* http://vivisencarpa.herokuapp.com/foro/tema/2/ (hilo completo)

# Grupo 7 (Comunidades educativas)

| Entrega | Estado en la primer fecha                        | Estado en la segunda fecha            | Estado en extensión extraordinaria (solo 1) |
|---------|--------------------------------------------------|---------------------------------------|---------------------------------------------|
| 1       | No aprobada, correcciones pendientes             | Aprobada                              |                                             |
| 2       | No aprobada, faltan items                        | Aprobada                              |                                             |
| 3       | No aprobada, correcciones y consignas pendientes | No aprobada, correcciones pendientes  | -                                           |
| 4       | No aprobada, correcciones pendientes             | -                                     |                                             |
| 5       | No aprobada, faltan items                        | -                                     |                                             |
| 6       | -                                                | -                                     |                                             |

### Correcciones pendientes:

* [General] Tienen los índices de whoosh (`whoosh_index`) agregados al repo. Esas cosas no se tienen que agregar al repo, son datos locales de cada máquina, y generan problemas a la hora de trabajar en varias máquinas.
* [E5] Cualquier usuario puede simplemente reactivar su publicación por más que el moderador se la haya eliminado por recibir denuncias. Eso seguramente no está bien, porque haría que sea bastante poco útil denunciar y que cualquier usuario tenga tanto poder como para rechazar la decisión del moderador.
* [E5] La registración no está funcionando localmente (con este error: http://linkode.org/#iAk08OWowxrpgdSoFI7nI ), por lo que no puedo seguir corrigiendo localmente la funcionalidad de búsqueda. Recuerden configurar el backend de mail de consola para el proyecto localmente, así no reniegan con estas cosas.
* [E5] La búsqueda de texto está solo permitiendo buscar por título de la publicación, y no por su contenido, que sería normalmente super importante (también podrían incluir otros campos más, no solo esos dos, pero el contenido como mínimo debería tenerse en cuenta). Puede que sea un error del template de búsqueda, que no está nombrando los campos como se llaman en el modelo (minúsculas vs primer letra en mayúsculas).
* [E3] En el flujo de estados del contenido, dice que cuando el admin elimina la publicación la misma pasa a activa. Eso es correcto? No suena a que tenga mucho sentido.
* [E3] El modelo de datos del contenido subido a la wiki es casi ilegible. Usen más pixeles :)
* [E3] El uso de inputs de texto en modo solo lectura es bastante confuso para los usuarios. Piensen en cualquier sitio que usan normalmente: siempre que se muestra texto de solo lectura, no se hace en un input. Esto sigue pendiente.
* [E3] El mecanismo para solicitar ponerse en contacto no permite ponerse en contacto. Le envía un mail al otro usuario diciéndole "xx quiere ponerse en contacto con vos", pero no le dan ningún dato sobre cómo ponerse en contacto. Ni el mail o teléfono, ni un link al perfil o algo donde poder ver esa info, etc. Así que el otro usuario no tiene forma de contactarse en respuesta.
* [E4] Por otra parte, les pedimos algún mecanismo para poder solicitar el servicio y luego poder aceptar o rechazarlo. Los mails, como dijimos, podían usarse como mecanismo de alerta. Pero falta el mecanismo para poder aceptar o rechazar la solicitud.
* [E4] Faltarían poder filtrar por ubicación geográfica.
