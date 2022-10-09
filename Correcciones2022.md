# Grupo 1: (artesanos) https://rafaela-emprende.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 en proceso
- Entrega 6 en proceso

### Correcciones pendientes:

-

### Comentarios:

- 50 años? No parece! :D
- Traten de mantener todo en un solo idioma. (el filtro de categorías dice "Category")
- Probablemente no hace falta tener una tabla/modelo aparte para Puntaje. Con que sea un valor numérico en EmprendedorPuntaje hubiera sido suficiente, y si está limitado a un set de valores fijos, se podría usar un campo con opciones directamente. Porque seguro no es algo que vayan a cambiar en la db sin cambiar junto el código, así que no suma nada que sea una tabla, y sí agrega complejidad innecesaria.
- Quizás se podría trabajar un poco más el tema del contraste en los colores elegidos para textos y sus fondos.
- En general, felicitaciones por el nivel de terminado que le dieron a todas las features.

# Grupo 2: (lavaderos) https://lavaderos-online.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 en proceso
- Entrega 6 en proceso

### Correcciones pendientes:

-

### Comentarios:

- Muy bien pensado el cambio de idea respecto a turnos y demás.
- Es super discutible lo de que los usuarios no van a poder hacer nada que sea inapropiado. Por ejemplo: si me creo un usuario para todo el tiempo molestar a los lavaderos reservándoles el lugar para lavado inmediato y no voy? O si me creo un lavadero falso solamente para hacer mala publicidad de uno real? O si creo un lavadero con una foto de alguien para molestarlo? Suena a que realmente sí es necesario un estado de baneo. No subestimen la capacidad de la gente para hacer daño :)
- Sería importante permitir loguearse desde cualquiera de las páginas si uno no está logueado, probablemente tenga sentido reemplazar el ícono del usuario, que cuando uno no está logueado puede confundir incluso (hace parecer que estás logueado).
- Muy buenos los mails en general, bien cuidado el estilo y demás.
- En el mundo real probablemente sea mejor mostrar notificaciones en la app para los pedidos de lavados y sus respuestas, en vez de necesitar revisar el mail.

# Grupo 3: (aprender inglés) https://englishwebsitegroup3.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con correcciones y partes pendientes de entregar
- Entrega 4 con partes pendientes
- Entrega 5 en proceso
- Entrega 6 en proceso

### Correcciones pendientes:

- La falta de un template base que unifique un poco el estilo del sitio se está haciendo un problema. Mucas páginas no permiten volver fácil a la home, o quedan en "dead ends" donde no se puede hacer nada (ej: después de la registración). Van a tener que organizar un poco este tema.
- El flujo de estados del contenido habla de usuarios (era del contenido, es decir, de los ejercicios) y mezclan también páginas con estados.
- El flujo de páginas del contenido está incompleto (faltan qué acciones llevan entre páginas, y los caminos de acciones con datos inválidos, y muchas vueltas desde páginas que tienen que permitir volver).
- En diferentes momentos que intentamos corregir la funcionalidad de cargar y ver ejercicios, fallaba con diferentes errores. En una primera instancia podíamos listarlos, pero fallaban al entrar al detalle. Y luego ya directamente dejaron de andar los listados de ejercicios, con lo que tampoco podemos volver a ver los detalles.
- Al crear los ejercicios se da a elegir el usuario en un combo. Eso no debería nunca ser así, el usuario que está logueado debería ser el autor.
- Los profes deberían poder ofrecer sus servicios sin que un admin los tenga que conocer y dar de alta a mano (además de que el form en el admin tiene un combo para elegir usuario, cosa que no escala cuando haya cientos o miles). Debería haber algún mecanismo para registrarse como profe y rellenar los datos, y a lo sumo que un admin tenga que aprobarlos si es necesario (podría no hacer falta, dependiendo de cómo quieran manejarlo). Similar a como hicieron los grupos 1 y 2 con los artesanos y lavaderos, o el grupo 7 con los conductores.
- Es interesante la opción de usar Disqus, pero el tema es que la entrega estaba pensada para que ustedes programen esas features (de contacto y notificaciones) y aprendan programándolas. Lo vamos a tomar igual porque no fuimos específicos en la consigna, pero a futuro lo vamos a aclarar más. Pero mientras, les vamos a pedir que por lo menos hagan el mecanismo para que los usuarios se postulen como profesores, que sí estaba pedido de forma más explícita (pedía que los usuarios puedan ofrecer sus servicios).
- Las reacciones que agregaron son fake: se guardan a nivel local, al ir a cualquier otra pc el contador no es compartido, con lo que no tiene mucho sentido como está (es un contador de mis propias reacciones en las que no veo qué reaccionó nadie más, como darme likes a mi mismo digamos). Debería quedar andando correctamente, o no estar, como prefieran :)

### Comentarios:

- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Ningún usuario va a acceder desde el celular? Por ejemplo, la gente que tiene horas de viaje al trabajo, no podría aprovecharlas para practicar inglés con el celu durante el viaje?
- Recuerden probar las cosas localmente antes de deployarlas, y deployar siempre versiones que funcionen. No dejen el server roto, porque cuando corrijamos no podemos probar las features que quizás ya tenían hechas en una versión anterior y se les rompieron con cosas nuevas a medias.

# Grupo 4: (e-sports) https://torneosgod.herokuapp.com/  PROYECTO CANCELADO

# Grupo 5: (música) (url removida por problemas de seguridad) PROYECTO CANCELADO

# Grupo 6: (barrios) https://noti-barrios.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 con un detalle a corregir
- Entrega 5 en proceso
- Entrega 6 en proceso

### Correcciones pendientes:

- Al postear un comentario, el form se vuelve a mostrar con el texto del comentario recién posteado. Debería limpiarse.

### Comentarios:

- Las noticias permiten subir fotos, pero luego no se ven en ninguna parte?
- Traten de mantener todo en un solo idioma.
- Bien usado el tema del grupo de moderadores para permitir o no aceptar gente.

# Grupo 7: (carpooling) https://viajando-ando-heroku.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con correcciones pendientes para aprobar
- Entrega 4 con un detalle a corregir
- Entrega 5 en proceso
- Entrega 6 en proceso

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ ) [update: vimos que hicieron una parte, pero está a medias y no andando realmente. Hicieron que se pise la setting al estar en Heroku, pero con el mismo valor, y en el settings del repo siguen estando las credenciales secretas. Las settings por default no deberían tener info secreta y usar mails de mentira (por consola), y estando en Heroku se debería usar mail de verdad y leer la data secreta de variables de entorno]
- En el flujo de estado de viajes seguramente falta un estado de baneado o denunciado, y el admin probablemente puede hacer acciones que ahí no figuran (como eliminar un viaje). Y no se puede des-completar también?
- La sección de mis viajes falla con un error para cualquier usuario que no sea conductor. Si no la pueden usar usuarios no-conductores, no se la muestren. O si no, dejen que entre pero que no falle (probablemente la necesiten para la entrega 4, ya que sería útil ver los pedidos de viajes que uno tiene pendiente).
- Es posible volver a solicitar unirse a un viaje, y el sitio al hacerlo notifica que ocurrió un error. Limiten no mostrando el botón de solicitar si el usuario ya solicitó unirse antes.

### Comentarios:

- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Se puede crear más de un usuario con el mismo mail, eso puede ser peligroso (fácil de abusar, y fácil de que aparezcan bugs relacionados a cosas como envío de mails con notificaciones, respuestas, etc).
- En las notificaciones están usando HTML pero mostrándolo como texto. Ej: `Estimado <b>fisa2</b>, ingresa en tu mail <b>fisadev+2@gmail.com</b> y verifica la bandeja...`
