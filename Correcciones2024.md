# Grupo 1 (turnos pádel):

### Correcciones pendientes:

- [general] Está fallando la registración, no registra al usuario ni manda el mail, vuelve al form pero sin ningún mensaje de por qué.
- [entrega 2] El flujo de páginas de registración no está mostrando los pasos de validación del mail que existen en el sitio. (esta corrección ya estaba en el primer feedback y en el segundo feedback)
- [entrega 3] Al crear el club sería importante avisarle al usuario que queda pendiente de validar, si no parece que no funcionó porque no se lo ve creado. El usuario no va a poder adivinar que hay un proceso de validación y por eso no figura públicamente.

### Comentarios:

- No es obligatorio, pero quizás sería importante sumar el escenario de uso principal desde el punto de vista del manager de un complejo: aceptar los turnos. Para tener eso siempre en cuenta a la hora de pensar las features.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Por las dudas, le cambiamos la contraseña al usuario admin que nos pasaron para usar una más fácil de tipear :)
- Quizás estaría bueno poder cargar todos los datos del complejo en la creación misma, no tener que esperar a editarlo después. Discutible.
- En general parece un poco complicada la UI para permitir que gente se una a nuestros turnos, y enterarse de qué fue el resultado. Probablemente se pueda simplificar bastante si le dan unas vueltas de rosca más. Lo mismo para el tema de los horarios disponibles de los complejos.


# Grupo 2 (prode fútbol):

### Correcciones pendientes:

- [general] El usuario de admin que nos habían pasado ya no funciona, pide validar el mail pero no recibimos nunca un mail de validación.
- [entrega 2] Cuando una página requiere login y no estamos logueados, luego de llevarnos al login siempre nos lleva a la misma página de jugar, y no a la que quisimos entrar. Usen el decorador `@login_required`, que hace esto solo y bien, no hardcodeen una url como destino de post login.
- [entrega 3] Qué son los puntos que se están mostrando actualmente? Porque probamos cargar predicciones para partidos futuros con usuarios nuevos, y ya tienen puntaje, lo que no hace tanto sentido. Y por los números, suena a que es la suma de los goles cargados en las predicciones.

### Comentarios:

- Por lo general no les pedimos perfiles de usuarios de ejemplo de los roles de administradores del sitio, ya que asumimos que serían ustedes y ustedes ya se auto-conocen, pero cero drama con que hayan agregado uno! :)
- En los escenarios de uso traten de ser más concretos con la necesidad y los pasos para resolverla. Un buen ejemplo si quieren espiar, son los del grupo 3. Fíjense que los pasos son cosas como "hace click en tal sección", "crea una nueva publicación", etc, y no cosas más generales como "realiza un análisis mirando tales contenidos". No hace falta que modifiquen los que ya tienen, pero pueden tener esto en cuenta para el que faltaría agregar.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Bien ahí con lo del link para unirse a los grupos :)


# Grupo 3 (grupos edificios):

### Correcciones pendientes:

- [entrega 1] En la mayoría de los perfiles de usuario aún falta el nivel técnico. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- [entrega 2] El sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos. El login siempre lleva a la misma url. Entonces por ejemplo si tenemos un bookmark de la sección de servicios, al intentar entrar nos pide login y después nos lleva a otro lado (dashboard general). El login te debería llevar luego a la página que quisiste entrar inicialmente. Si se les complica demasiado por cómo está pensado el frontend, avisen y lo charlamos.
- [entrega 3] El flujo de estados de los posts tiene varias cosas que no son estados en la db. El post se guarda como "sin validar"? Luego se pasa a "validado" en la db? Y luego de "validado" se pasa a "posteado"? Suena a que todo eso no existe, y el post se crea directament en la db como posteado, pero están confundiendo páginas con estados, no?
- [entrega 3] Los posts no podrían suspenderse de alguna manera sin ser borrados? Si la idea es tener algún tipo de moderación y/o denuncias (aunque no lleguen a programarlo), eso debería estar en el flujo de estados.
- [entrega 4] Al postear una respuesta en un post, no debería llevarnos a la home sino de vuelta al post. Si no complica bastante mantener una conversación en el chat del post, ya que nos saca del post cada vez que escribimos algo (sería como si whatsapp cada vez que enviás un mensaje, te sacase de la conversación).
- [entrega 4] La feature de servicios no estaba funcionando en el momento en que la probamos (sábado 12/10 a la tarde).
- [entrega 4] La feature de eventos no estaba funcionando en el momento en que la probamos (sábado 12/10 a la tarde).

### Comentarios:

- Traten de no mezclar cosas fake con cosas del sitio en serio, como por ejemplo esa sección de Invoices con toda data de mentira. Dejen las features que andan solamente.


# Grupo 4 (descuentos):

### Correcciones pendientes:

- [entrega 3] Los descuentos en estado publicado no pueden ser eliminados en algún caso sin pasar por suspensión o revisión? Ej: lo carga el dueño del local, y luego se arrepiente.
- [entrega 3] Sería importante aclarar que la fecha del descuento es hasta cuándo es válido, probablemente muchos usuarios no van a saber qué significa la fecha así suelta (quizás alcanza con algo como un "válida hasta ...").

### Comentarios:

- La suspensión automática está un poco agresiva quizás, con poquitos votos en contra ya se suspende y desaparece el post.
