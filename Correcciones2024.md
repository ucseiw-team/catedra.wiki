# Grupo 1 (turnos pádel):

- Los profes tenemos que corregir la entrega 4.

### Correcciones pendientes:

- En la entrega 2, un usuario suspendido o registrado pero no verificado, no puede ser eliminado también? Y quiénes hacen las acciones de suspender, eliminar y reactivar? (admin/usuario/ambos/depende, etc) (esta corrección ya estaba en el primer feedback y no fue arreglada)
- En la entrega 2, lo que agregaron como flujo extra del usuario con cuenta, no es realmente un flujo de estados. No le cambiamos nada a la fila del usuario en la db cuando se loguea o no se loguea, sigue siendo el mismo usuario en el mismo estado.
- En la entrega 2, el flujo de registración no contempla que el usuario pueda cargar datos incorrectos, y tampoco está mostrando los pasos de validación del mail que existen en el sitio. (esta corrección ya estaba en el primer feedback y no fue arreglada)
- Realmente es necesaria la complejidad de mover el turno de estado "reservado" a estado "en curso" y luego a "finalizado"? Quizás puede pasar de "reservado" directamente a "finalizado"? O tienen alguna feature que cambie o dependa de ese estado intermedio de "están jugando ahora"? (entrega 3)
- Al crear el club sería importante avisarle al usuario que se creó pero está pendiente de validar, si no parece que no funcionó porque no se lo ve creado. El usuario no va a poder adivinar que anduvo bien. (entrega 3)
- Algunas cosas de la UI están hechas en modo "programador" (ej: "")ene duchas: True"). El sitio debería estar hecho para usuarios finales, así que arreglen esos detalles (no hace falta nada muy fancy, con un "sí" en lugar de "True" ya estamos bien). (entrega 3)

### Comentarios:

- No es obligatorio, pero quizás sería importante sumar el escenario de uso principal desde el punto de vista del manager de un complejo: aceptar los turnos. Para tener eso siempre en cuenta a la hora de pensar las features.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Por las dudas, le cambiamos la contraseña al usuario admin que nos pasaron para usar una más fácil de tipear :)
- Quizás estaría bueno poder cargar todos los datos del complejo en la creación misma, no tener que esperar a editarlo después. Discutible.


# Grupo 2 (prode fútbol):

- Los profes tenemos que corregir la entrega 4.

### Correcciones pendientes:

- El usuario de admin que nos habían pasado ya no funciona, pide validar el mail pero no recibimos nunca un mail de validación.
- Cuando una página requiere login y no estamos logueados, luego de llevarnos al login siempre nos lleva a la misma página de jugar, y no a la que quisimos entrar. Usen el decorador `@login_required`, que hace esto solo y bien, no hardcodeen una url como destino de post login.
- Los estados "programado" y "por comenzar" suena a que no hacen falta, no? Cambia algo en el sitio cuando el partido está cerca de comenzar? (entrega 3)
- No se puede cancelar un partido que no haya pasado por estado suspendido antes? (entrega 3)

### Comentarios:

- Por lo general no les pedimos perfiles de usuarios de ejemplo de los roles de administradores del sitio, ya que asumimos que serían ustedes y ustedes ya se auto-conocen, pero cero drama con que hayan agregado uno! :)
- En los escenarios de uso traten de ser más concretos con la necesidad y los pasos para resolverla. Un buen ejemplo si quieren espiar, son los del grupo 3. Fíjense que los pasos son cosas como "hace click en tal sección", "crea una nueva publicación", etc, y no cosas más generales como "realiza un análisis mirando tales contenidos". No hace falta que modifiquen los que ya tienen, pero pueden tener esto en cuenta para el que faltaría agregar.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.


# Grupo 3 (grupos edificios):

- Los profes tenemos que corregir la entrega 4.

### Correcciones pendientes:

- En la mayoría de los perfiles de usuario (entrega 1) aún falta el nivel técnico. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- El sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos. El login siempre lleva a la misma url. Entonces por ejemplo si tenemos un bookmark de la sección de servicios, al intentar entrar nos pide login y después nos lleva a otro lado (dashboard general). El login te debería llevar luego a la página que quisiste entrar inicialmente. Si se les complica demasiado por cómo está pensado el frontend, avisen y lo charlamos.
- El flujo de estados de los posts tiene varias cosas que no son estados en la db. El post se guarda como "sin validar"? Luego se pasa a "validado" en la db? Y luego de "validado" se pasa a "posteado"? Suena a que todo eso no existe, y el post se crea directament en la db como posteado, pero están confundiendo páginas con estados, no? (entrega 3)
- Los posts no podrían suspenderse de alguna manera sin ser borrados? Si la idea es tener algún tipo de moderación y/o denuncias (aunque no lleguen a programarlo), eso debería estar en el flujo de estados. (entrega 3)

### Comentarios:

- Traten de no mezclar cosas fake con cosas del sitio en serio, como por ejemplo esa sección de Invoices con toda data de mentira. Dejen las features que andan solamente.


# Grupo 4 (descuentos):

- Los profes tenemos que corregir la entrega 4.

### Correcciones pendientes:

- Los descuentos en estado publicado no pueden ser eliminados en algún caso sin pasar por suspensión o revisión? Ej: lo carga el dueño del local, y luego se arrepiente. (entrega 3)
- Sería importante aclarar que la fecha del descuento es hasta cuándo es válido, probablemente muchos usuarios no van a saber qué significa la fecha así suelta (quizás alcanza con algo como un "válida hasta ..."). (entrega 3)

### Comentarios:

- No nos queda tan claro cómo es el tema de los descuentos en revisión o publicados. Un usuario final debería ver los descuentos en revisión? O es algo más interno?
- La suspensión automática está un poco agresiva quizás, con poquitos votos en contra ya se suspende y desaparece el post.
