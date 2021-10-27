# Grupo 1 (sin url, proyecto cancelado)

**PROYECTO CANCELADO**


# Grupo 2 (url no presentada, proyecto cancelado)

**PROYECTO CANCELADO**


# Grupo 3: https://organizat.herokuapp.com/

### Correcciones necesarias para regularizar:

- En el flujo de estados del contenido separaron estados de acuerdo a si es privado o público, pero eso no sería un estado, sino más bien un campo aparte.
- En el flujo de estados del contenido, no se puede mover un evento entre los estados de activo y oculto?
- El robots.txt tiene una directiva Host con un dominio que no es el de ustedes (y además, saben lo que hace esa directiva? sospecho que la agregaron sin pensar, copiando de algún lado)
- En el robots.txt no excluyeron nada. Seguramente hay cosas que quieran excluir, como el admin.
- Si uno comete errores en el form de registración, y luego los resuelve, cuando termina la registración y se redirige a la home, se ve el mensaje de registración exitosa pero también se ven los mensajes de error anteriores otra vez.

### Correcciones necesarias para promocionar (incluye a las anteriores):

- Cuando la aplicación corre con Docker, los datos no se están guardando en el directorio /data del container sino dentro de un dir de la aplicación. Esto hace que la db no sea persistente, y que no se use el volumen creado para persistirla.

### Correcciones que afectan a la nota pero no impiden regularizar:

- El flujo de estados del contenido incluye un estado "Suspendido", que en el sitio no pudimos encontrar. Pero al suspender un evento, no se puede volver a activar?
- Tienen un typo en el mail de invitación: dice "invintado".
- Seria bueno detectar que si el usuario ya esta unido al evento, no mostrar el boton "unirse al evento".
- Si el usuario creador del evento borra el evento, y uno de los participantes entra al link, la web explota. Debería mostrarse un error 404 más amigable.

### Otras observaciones:

- Sería muy útil que las notificaciones de ser invitado o de que te asignan una tarea, también se vean dentro de la web en alguna parte (no solo por mail).
- Sería útil ver el total de gastos en alguna parte.
- 👍🏻  (no sabía que se podía hacer esto!)
- Es raro el tema de permisos de edición de las tareas: si el dueño del evento te asigna una tarea a vos, vos podés editarla y asignársela a otra persona. Y entonces luego de guardarla, vos ya no podés editarla. O todos deberían poder editarla, o no debería poder asignarle mi tarea a otro.
- Los botones de "atrás" suelen ir a la izquierda, cosa que puede confundir un poco si se hace al revés, como en el caso del form de creación de evento.
- Al invitar a usuarios el mail dice "el usuarioX te ha invitado", usando el nombre del usuario creador del evento. Pero si es otro el usuario enviando el mail, en realidad no es el creador del evento quien te está invitando, sino el otro usuario.
- En el repo sería bueno meter todo lo que es documentación en un directorio, no suelto en la raiz.


# Grupo 4: https://rafaelacolabora.azurewebsites.net/

**PROYECTO CANCELADO**


# Grupo 5: https://canjea.herokuapp.com/

| Entrega | Estado en la primer fecha            |
|---------|--------------------------------------|
| 0       | Aprobada                             |
| 1       | Aprobada pero detalle a corregir     |
| 2       | Aprobada pero correcciones pendientes|
| 3       | No aprobada, correcciones pendientes |
| 4       | No aprobada, correcciones pendientes |
| 5       | *Sin corregir*                       |

### Correcciones pendientes:

- La registración está fallando al intentar enviar mails. Revisen el grupo, en un hilo comentamos lo de activar passwords específicas de aplicación, que necesitarían para que eso no suceda.
- Tienen la password de gmail en el settings.py, público. En el grupo explicamos cómo no hacer eso, haganlo porque es super peligroso dejar esa data pública, y es bien simple resolverlo, además de que si google lo detecta les puede bloquear la cuenta o impedirles enviar mails, como está sucediendo.
- Si hay un problema en el form de registración, se ven los errores pero se vacían todos los campos. Debería conservar lo que el usuario haya ingresado (exceptuando la password, que puede borrarse).
- En el modelo de datos las flechas no están bien (son todas bidireccionales, cuando en realidad son relaciones de 1 a muchos).
- El diagrama presentado como flujo de estados del contenido, no es un flujo de estados. Por ejemplo, qué sería que algo esté en estado "modificar"? Modificar es una acción, que puede o no generar un cambio de estado (y de hecho habitualmente no lo haría), pero no es un estado. Los estados son los diferentes estados en los que algo puede estar y que guardamos en la db. Por ejemplo: está en borrador (guardado pero no visible todavía), está publicado, está baneado, etc. Además cada tipo de contenido tiene un flujo de estados, no varios. Puede haver varios flujos de estados si tienen varios tipos de contenido diferentes (ej: el flujo de estado de una Noticia puede ser diferente al flujo de estados de un ArtículoCanjeable, etc).
- En el flujo de páginas del contenido, luego de crear un artículo no se puede volver a la home (es un detalle, seguro se les pasó esa flecha).
- Las especificaciones están hardcodeadas. Si las van a mostrar deberían poder editarse, y si no por el momento dejen algo que indique que no se pueden cargar, etc.
- No estando logueado, se ve el formulario de comentar pero el sitio crashea al intentar usarlo (debería o no verse, o funcionar pidiendo login en el medio).
- Cuando se trata de postear un comentario muy largo, el sitio crashea.
- Al no poder registrarnos con usuarios nuevos, no pudimos corregir la feature de canjear (que igual pareciera que no está terminada, ya que el botón "Canjear" no hace nada).

### Otras observaciones:

- Ojo con las desventajas que listan de truequeweb.com, no vaya a ser que caigan en la misma :)
- En el flujo de páginas del contenido no hacía falta volver a incluir todo lo de login y registración, pero no hay drama con que esté.
- No es tan obvio que las imágenes se puedan pasar arrastrando. Quizás sería bueno agregar un par de flechas o algo visual que permita que el usuario se de cuenta fácil.
- Quizás sería mejor no mostrar nada en lugar de mostrar "AnonymousUser", cuando el usuario no está logueado.
- Al comentar siempre te redirige a la tab de descripción del artículo, sería bueno que siga en la tab de comentarios, pero no es grave.


# Grupo 6: https://sacatuturno.herokuapp.com/

| Entrega | Estado en la primer fecha            |
|---------|--------------------------------------|
| 0       | Aprobada                             |
| 1       | Aprobada con detalle a corregir      |
| 2       | Aprobada pero correcciones pendientes|
| 3       | No aprobada, correcciones pendientes |
| 4       | No aprobada, correcciones pendientes |
| 5       | *Sin corregir*                       |

### Correcciones pendientes:

- No hay filtros más allá de las categorías (ej: fechas, lugar, etc).
- Al aceptar o rechazar turnos, el usuario que los solicitó no se entera de ninguna manera.
- No encontramos la feature de cargar manualmente turnos siendo profesional.
- El flujo de páginas de login y registración es considerablemente distinto a lo que tienen implementado en el sitio (las acciones no van llevando a las páginas que dicen que llevan).
- En los flujos de páginas de la entrega 3 faltarían las flechas de los casos donde los usuarios ingresan data incorrecta (bastante simple de arreglar).
- El flujo de estado de los turnos diferentes a lo que tienen en la web y pareciera estar mal porque le falta un estado al menos. En la web un turno se crea y desde ese estado ("pedido?", "pendiente?") luego puede pasar a aceptarse o rechazarse, que serían otros dos estados diferentes a ese. En el flujo en cambio pareciera que el turno nunca pasa por el primer estado, o nunca puede ser aceptado, una de dos.
- En el flujo de estados tanto de turnos como de servicios, no se contempla ningún tipo de moderación, que seguramente sería necesaria (ej: que los admins puedan eliminar o banear servicios falsos creados como spam, etc).

### Otras observaciones:

- Al eliminar un servicio sería importante tener algún tipo de confirmación. Es fácil hacer clicks sin querer :)
- Para ofrecer un servicio, la UI de tener apretado shift para seleccionar muchos días es re poco intuitiva. Al menos un mensaje, pero idealmente eso deberían ser aunque sea checkboxes.
- La pantalla de iniciar sesion a veces queda mostrando errores de campos que estaban mal en pantalla de registro.


# Grupo 7: https://ingweb2021g7.herokuapp.com/

| Entrega | Estado en la primer fecha            |
|---------|--------------------------------------|
| 0       | Aprobada                             |
| 1       | Aprobada con un detalle a corregir   |
| 2       | Aprobada con detalle a corregir      |
| 3       | No aprobada, correcciones pendientes |
| 4       | No aprobada, correcciones pendientes |
| 5       | *Sin corregir*                       |

### Correcciones pendientes:

- En los perfiles de usuarios habría que agregar conocimientos técnicos/de informática.
- En el flujo de estado de usuarios, "Registrado" y "No verificado" suena a que son exáctamente el mismo estado en la db. Hay algo que haga pasar de uno de esos al otro? Qué evento dispara ese cambio en la db?
- No es posible editar una publicación una vez creada.
- En los flujos de páginas del contenido faltan todas las interacciones alternativas (cuando hay datos incorrectos, cuando el usuario cancela algo, etc). Solo está el "camino feliz".
- No es posible comentar en las publicaciones ni proponer cambios.
- No es posible seguir a un usuario ni ver sus publicaciones.
- Al entrar a una publicación, se deja de ver el usuario al que pertenece, que es un dato importante.

### Otras observaciones:

- Muy bueno que incorporaron chequeo del dominio del mail.
- Estaría bueno no deformar (estirar) la imagen de portada de las publicaciones, en vez mostrarla centrada o algo similar.
- El link de volver al inicio funciona, pero está bastante escondido. Estaría bueno al menos poder volver clickeando en el logo/nombre de la página, como la mayoría de los sitios.
- No es posible elegir el año de la publicación al crearla, están seguros de que quieren que sea así? No puede entrar un alumno a cargar su trabajo final hecho el año pasado? Como está funcionando el sitio, si te olvidás de cargar tu tesis el año en el que la hiciste, fuiste.
