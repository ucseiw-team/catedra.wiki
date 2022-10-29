# Grupo 1: (artesanos) https://rafaela-emprende.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 aprobada
- Entrega 6 con correcciones pendientes

### Correcciones pendientes:

- El container de docker no guarda la base de datos en el directorio acordado, por lo que no se puede tener data persistente al utilizar volúmenes como se especificaba en la consigna.

### Comentarios:

- 50 años? No parece! :D
- Traten de mantener todo en un solo idioma. (el filtro de categorías dice "Category")
- Probablemente no hace falta tener una tabla/modelo aparte para Puntaje. Con que sea un valor numérico en EmprendedorPuntaje hubiera sido suficiente, y si está limitado a un set de valores fijos, se podría usar un campo con opciones directamente. Porque seguro no es algo que vayan a cambiar en la db sin cambiar junto el código, así que no suma nada que sea una tabla, y sí agrega complejidad innecesaria.
- Quizás se podría trabajar un poco más el tema del contraste en los colores elegidos para textos y sus fondos.
- En general, felicitaciones por el nivel de terminado que le dieron a todas las features.
- Muy bien lograda la funcionalidad de búsqueda.

# Grupo 2: (lavaderos) https://lavaderos-online.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 aprobada
- Entrega 6 con correcciones pendientes

### Correcciones pendientes:

- El container de docker no guarda la base de datos en el directorio acordado, por lo que no se puede tener data persistente al utilizar volúmenes como se especificaba en la consigna.

### Comentarios:

- Muy bien pensado el cambio de idea respecto a turnos y demás.
- Es super discutible lo de que los usuarios no van a poder hacer nada que sea inapropiado. Por ejemplo: si me creo un usuario para todo el tiempo molestar a los lavaderos reservándoles el lugar para lavado inmediato y no voy? O si me creo un lavadero falso solamente para hacer mala publicidad de uno real? O si creo un lavadero con una foto de alguien para molestarlo? Suena a que realmente sí es necesario un estado de baneo. No subestimen la capacidad de la gente para hacer daño :)
- Muy buenos los mails en general, bien cuidado el estilo y demás.
- En el mundo real probablemente sea mejor mostrar notificaciones en la app para los pedidos de lavados y sus respuestas, en vez de necesitar revisar el mail.

# Grupo 3: (aprender inglés) https://englishwebsitegroup3.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con correcciones pendientes
- Entrega 4 con correcciones pendientes
- Entrega 5 aprobada
- Entrega 6 no realizada

### Correcciones pendientes:

- La falta de un template base que unifique un poco el estilo del sitio sigue siendo un problema grande de navegación. Tienen que corregir esto para que quede aprobada la práctica.
- El flujo de estados mezcla páginas con estados. No hay estados de baneo?
- El flujo de páginas del contenido está incompleto (faltan qué acciones llevan entre páginas, y los caminos de acciones con datos inválidos, y muchas vueltas desde páginas que tienen que permitir volver).
- En las listas de ejercicios hay muchas cosas que suenan a sub-categorías, pero donde está todo hardcodeado y con elementos rotos que no hacen nada. Dejen solo las cosas que están realmente hechas y funcionando, no pruebas hardcodeadas que no funcionan, porque confunde mucho qué se puede usar y qué no.
- Los detalles de los ejercicios muestran siempre una imagen y un control de audio, pero siempre al menos uno de los dos está roto (porque no es posible incluir ambas cosas juntas), o incluso los dos si no se subieron archivos. Solo deberían mostrar imagen o control de audio si existe un contenido de ese tipo, no dejar UI rota cuando no hay imagen y/o audio.
- Los ejercicios multiple choice se responden siempre todos juntos, cosa que no tiene sentido como funcionalidad en el sitio. Cuando haya 100, 300 o 1000 ejercicios, el usuario estaría obligado a hacerlos todos para recibir feedback de si los hizo bien, no tiene forma de elegir un ejercicio que le sirve, resolverlo, y ver cómo le fue. Debería poder elegir y responder un ejercicio, como puede entrar e intentar resolver también individualmente a los ejercicios de los demás tipos.
- Están muy complicados con las entregas 3 y 4, y ya estamos terminando la materia (todavía no están aprobadas, y ya se pasaron las fechas de recuperatorio de ambas). Como vimos que igualmente avanzaron y siguen participando en las presentaciones y demás, tienen una última chance de dejar todo andando correctamente junto con las entregas 5 y 6 para el 1/11, pero ya luego de eso tenemos que poner las notas finales y no quedaría más tiempo. Así que usen bien esta semana y algo restante, y pidan feedback lo antes posible cuando vayan haciendo las cosas.

### Comentarios:

- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Ningún usuario va a acceder desde el celular? Por ejemplo, la gente que tiene horas de viaje al trabajo, no podría aprovecharlas para practicar inglés con el celu durante el viaje?
- Es interesante la opción de usar Disqus, pero el tema es que la entrega estaba pensada para que ustedes programen esas features (de contacto y notificaciones) y aprendan programándolas. Lo vamos a tomar igual porque no fuimos específicos en la consigna, pero a futuro lo vamos a aclarar más.
- En el robots.txt sería bueno excluir /admin

# Grupo 4: (e-sports) https://torneosgod.herokuapp.com/  PROYECTO CANCELADO

# Grupo 5: (música) (url removida por problemas de seguridad) PROYECTO CANCELADO

# Grupo 6: (barrios) https://noti-barrios.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 aprobada
- Entrega 6 (para regularizar) pendiente de que los profes corrijan

### Correcciones pendientes:

-

### Comentarios:

- Las noticias permiten subir fotos, pero luego no se ven en ninguna parte?
- Traten de mantener todo en un solo idioma.
- Bien usado el tema del grupo de moderadores para permitir o no aceptar gente.

# Grupo 7: (carpooling) https://viajando-ando-heroku.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada
- Entrega 4 aprobada
- Entrega 5 aprobada
- Entrega 6 con correcciones pendientes

### Correcciones pendientes:

- El container de docker no guarda la base de datos en el directorio acordado, por lo que no se puede tener data persistente al utilizar volúmenes como se especificaba en la consigna.

### Comentarios:

- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Se puede crear más de un usuario con el mismo mail, eso puede ser peligroso (fácil de abusar, y fácil de que aparezcan bugs relacionados a cosas como envío de mails con notificaciones, respuestas, etc).
- Luego de solicitar unirse a un viaje, sería bueno redireccionar al detalle de ese viaje, en vez de a la búsqueda con todos los campos reseteados. O al menos a la búsqueda pero sin resetear los filtros, para permitir ir viendo y solicitando a varios viajes seguidos.
