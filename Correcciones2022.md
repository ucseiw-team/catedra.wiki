# Grupo 1: (artesanos) https://rafaela-emprende.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 aprobada

### Correcciones pendientes:

-

### Comentarios:

- 50 años? No parece! :D
- Traten de mantener todo en un solo idioma. (el filtro de categorías dice "Category")
- ¡Muy bueno el mail de validación!
- Probablemente no hace falta tener una tabla/modelo aparte para Puntaje. Con que sea un valor numérico en EmprendedorPuntaje hubiera sido suficiente, y si está limitado a un set de valores fijos, se podría usar un campo con opciones directamente. Porque seguro no es algo que vayan a cambiar en la db sin cambiar junto el código, así que no suma nada que sea una tabla, y sí agrega complejidad innecesaria.
- Quizás se podría trabajar un poco más el tema del contraste en los colores elegidos para textos y sus fondos.

# Grupo 2: (lavaderos) https://lavaderos-online.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con correcciones pendientes para aprobar

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )
- El flujo de estados del contenido tiene parte que no es de un flujo de estados. Recuerden que un estado es algo que cambia en la db el estado de ese elemento, y con ello cambia la forma en la que se muestra en la UI, los permisos de acciones que se pueden hacer con eso, etc. Algo que todavía no está en la db, no existe dentro de nuestro sistema. El estado "pendiente de validación" tendría sentido si ustedes le permiten al usuario crear un lavadero y guardarlo, pero el mismo queda a espera de que alguien lo valide y active. Estaría en la db, con un estado diferente al estado que luego tiene una vez que fue validado. Y falta casi seguro también un estado de "baneado" (qué pasa si se banea al usuario? o quizás directamente eliminan su lavadero?). Si quieren inspiración, el grupo 1 tiene un buen set de flujos de estado de contenido.
- En el flujo de páginas faltan los casos de datos inválidos.

### Comentarios:

- Muy bien pensado el cambio de idea respecto a turnos y demás.
- Es super discutible lo de que los usuarios no van a poder hacer nada que sea inapropiado. Por ejemplo: si me creo un usuario para todo el tiempo molestar a los lavaderos reservándoles el lugar para lavado inmediato y no voy? O si me creo un lavadero falso solamente para hacer mala publicidad de uno real? O si creo un lavadero con una foto de alguien para molestarlo? Suena a que realmente sí es necesario un estado de baneo. No subestimen la capacidad de la gente para hacer daño :)
- Sería importante permitir loguearse desde cualquiera de las páginas si uno no está logueado, probablemente tenga sentido reemplazar el ícono del usuario, que cuando uno no está logueado puede confundir incluso (hace parecer que estás logueado).
- El cambio de estado seguro sería muy útil que sea más fácil que un combo.
- ¡Muy bueno el mail de validación!
- Probablemente en el flujo de estados del contenido, en vez de "Guardado" ese estado sea en realidad algo como "Activo". Guardado está también cuando está pendiente 

# Grupo 3: (aprender inglés) https://englishwebsitegroup3.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 realizada, falta un detalle para estar aprobada
- Entrega 2 realizada, correcciones pendientes (extensión hasta el 30/9)
- Entrega 3 con correcciones y partes pendientes de entregar

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )
- Les faltó todavía una alternativa offline.
- Tienen algún problema en el admin, donde figuran dos secciones de Users. En una están realmente los usuarios, y la otra está vacía.
- La falta de un template base que unifique un poco el estilo del sitio se está haciendo un problema. Mucas páginas no permiten volver fácil a la home, o quedan en "dead ends" donde no se puede hacer nada (ej: después de la registración). Van a tener que organizar un poco este tema.
- En la entrega 2 mezclaron los nombres de los diagramas con sus títulos intercambiados.
- En el flujo de estado de usuarios mezclaron cosas que no son estados del usuario en la db. Login y logout no son estados que tengamos que trackear en la db y modifiquen lo que el usuario tiene permisos para hacer, ver, etc. Sí faltaría un estado de pendiente de activación, ya que la cuenta hasta no ser activada no permite hacer nada.
- En el flujo de páginas de registración no se abarca la parte que se hace por mail, y faltan muchos de los caminos "no felices" (cuando hay datos incorrectos, cuando se vuelve para atrás, etc).
- No hay flujo de estados del contenido.
- El flujo de páginas del contenido está incompleto (faltan qué acciones llevan entre páginas, y los caminos de acciones con datos inválidos).
- En diferentes momentos que intentamos corregir la funcionalidad de cargar y ver ejercicios, fallaba con diferentes errores. En una primera instancia podíamos listarlos, pero fallaban al entrar al detalle. Y luego ya directamente dejaron de andar los listados de ejercicios, con lo que tampoco podemos volver a ver los detalles.
- Al crear los ejercicios se da a elegir el usuario en un combo. Eso no debería nunca ser así, el usuario que está logueado debería ser el autor.

### Comentarios:

- Les damos una extensión para corregir las cosas pendientes de la Entrega 2.
- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Ningún usuario va a acceder desde el celular? Por ejemplo, la gente que tiene horas de viaje al trabajo, no podría aprovecharlas para practicar inglés con el celu durante el viaje?
- Recuerden probar las cosas localmente antes de deployarlas, y deployar siempre versiones que funcionen. No dejen el server roto, porque cuando corrijamos no podemos probar las features que quizás ya tenían hechas en una versión anterior y se les rompieron con cosas nuevas a medias.

# Grupo 4: (e-sports) https://torneosgod.herokuapp.com/  PROYECTO CANCELADO

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 realizada, correcciones pendientes (extensión hasta el 30/9)
- Entrega 3 no realizada

### Correcciones pendientes:

- En la registración no hay ningún tipo de validación del mail o de la cuenta usando redes sociales, lo que es muy peligroso. Deberían aunque sea validar el mail. Además así lo plantearon en el flujo de estados de usuarios y en el flujo de páginas de registración (que están correctos).
- El flujo de páginas de registración habla de varias cosas que no existen en el sitio (como recuperar contraseña, y cambiar contraseña).
- No fue presentada la Entrega 3 en la wiki, el server, y tampoco en clases.

### Comentarios:

- Les damos una extensión para corregir las cosas pendientes de la Entrega 2.
- Traten de hacer la Entrega 3 y presentarla cuanto antes, vienen muy atrasados y ya arriesgándose mucho a no llegar y recursar la materia.
- No se presentaron a la clase donde se exponía la Entrega 3 (avisamos por mail e indicamos que si no podían, tenían que avisar y justificarlo). Van a tener que realizar esa misma exposición como recuperatorio entonces para la fecha donde se expone la Entrega 4. No falten, porque les quedaría sin aprobar y ya pasado el recuperatorio.

# Grupo 5: (música) (url removida por problemas de seguridad)

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con correcciones y partes pendientes de entregar (incluyendo falta de presentación en clases)

### Correcciones pendientes:

- En el sitio falta la funcionalidad de la entrega 3 completa.
- No se presentaron a la clase donde se exponía la Entrega 3 (avisamos por mail e indicamos que si no podían, tenían que avisar y justificarlo). Van a tener que realizar esa misma exposición como recuperatorio entonces para la fecha donde se expone la Entrega 4. No falten, porque les quedaría sin aprobar y ya pasado el recuperatorio.
- En el flujo de estados del contenido, qué hace que un Hit pase a estado de revisión? Que un admin la revise es algo que probablemente pase *luego* de que algo dejó al Hit en estado de pendiente de revisión. Fueron denuncias? Alguna otra cosa?

### Comentarios:

- Ranking 1 al grupo de Trabajos Finales: https://i.imgur.com/y7bcWh6.png
- Los usuarios músicos dedicados a compartir música, no son lo suficientemente diferentes a los usuarios principalmente consumidores de música? Más allá de que quizás tengan los mismos permisos y demás, su estilo de uso puede ser lo suficientemente diferente como para diferenciarlos y pensar en la experiencia de ambos.

# Grupo 6: (barrios) https://noti-barrios.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 con detalles a corregir

### Correcciones pendientes:

- (detalle) Falta una ventaja de la alternativa offline de boca a boca. No es grave, solo se los pedimos para mantener el mismo criterio con todos :)
- No tiene mucho sentido tener la home con las noticias públicas, y otra página más de noticias públicas separada, que muestra lo mismo pero con capacidad de filtrar. Ambas páginas muestran lo mismo, solo que una permite filtrar y la otra no.
- El flujo de estados del contenido tiene parte que no es de un flujo de estados. Recuerden que un estado es algo que cambia en la db el estado de ese elemento, y con ello cambia la forma en la que se muestra en la UI, los permisos de acciones que se pueden hacer con eso, etc. Algo que todavía no está en la db, no existe dentro de nuestro sistema, y mientras el usuario está editando en el form, también son cosas que están en ram, no estamos cambiando ninguna cosa en la db porque el usuario tenga el form de edición abierto. El estado "borrador" tendría sentido si ustedes le permiten al usuario guardar algo como "en borrador" sin publicarse, para dejarlo guardado y seguir editándolo y publicarlo en otro momento.

### Comentarios:

- Les damos una extensión para corregir el tema pendientes de la Entrega 2.
- Las noticias permiten subir fotos, pero luego no se ven en ninguna parte?
- Traten de mantener todo en un solo idioma.

# Grupo 7: (carpooling) https://viajando-ando-heroku.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 realizada, con correcciones pendientes (extensión hasta el 30/9)
- Entrega 2 aprobada
- Entrega 3 con correcciones pendientes para aprobar

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )
- Siguen faltando alternativas offline, y estamos seguros de que hay! Piensen de qué otras formas la gente resuelve esta misma necesidad. Ej: alumnos que se organizan de palabra, remiseros que podés contratar por teléfono, etc.
- En el flujo de estado de viajes seguramente falta un estado de baneado o denunciado, y el admin probablemente puede hacer acciones que ahí no figuran (como eliminar un viaje). Y no se puede des-completar también?
- La sección de mis viajes falla con un error para cualquier usuario que no sea conductor. Si no la pueden usar usuarios no-conductores, no se la muestren. O si no, dejen que entre pero que no falle (probablemente la necesiten para la entrega 4, ya que sería útil ver los pedidos de viajes que uno tiene pendiente).

### Comentarios:

- Les damos una extensión para corregir el tema pendientes de la Entrega 1.
- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Se puede crear más de un usuario con el mismo mail, eso puede ser peligroso (fácil de abusar, y fácil de que aparezcan bugs relacionados a cosas como envío de mails con notificaciones, respuestas, etc).
- En las notificaciones están usando HTML pero mostrándolo como texto. Ej: `Estimado <b>fisa2</b>, ingresa en tu mail <b>fisadev+2@gmail.com</b> y verifica la bandeja...`
