# Grupo 1 (sin url, proyecto cancelado)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | Aprobada con detalles mejorables     |                                       |
|         | **PROYECTO CANCELADO**               |                                       |


# Grupo 2 (url no presentada, proyecto cancelado)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes |                                       |
| 2       | No aprobada, no entregada en parte   |                                       |
|         | **PROYECTO CANCELADO**               |                                       |


# Grupo 3: https://organizat.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes | Aprobada pero corrección pendiente    
| 2       | No aprobada, correcciones pendientes | Aprobada pero corrección pendiente    |
| 3       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 4       | No aprobada, correcciones pendientes | *En desarrollo*                       |
| 5       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- La feature de unirse al evento todavía es bastante tosca. Si se genera un link para invitar gente, al entrar a ese link el usuario debería ver algo que le permita unirse al evento. En vez ve el detalle, pero no tiene nada que le deje unirse fácilmente (tiene que volver a la home a mano, clickear en unirse, pegar el link, etc). Debería simplemente al entrar a ese link que le compartieron, ver algo como "querés unirte a este evento? (detalles del evento) [botones sí / no]", y si hace click en "sí", se une y listo.
- La registración a veces está fallando al intentar enviar mails. Revisen el grupo, en un hilo comentamos lo de activar passwords específicas de aplicación, que necesitarían para que eso no suceda.
- Tienen la password de gmail en el settings.py, público. En el grupo explicamos cómo no hacer eso, haganlo porque es super peligroso dejar esa data pública, y es bien simple resolverlo, además de que si google lo detecta les puede bloquear la cuenta.
- Si hay un problema en el form de registración (ej: password muy similar al usuario), redirige a la home mostrando el error, en lugar de volver al formulario mostrando el error.
- Al invitar a un usuario a un evento, no deberían verse los usuarios que ya son parte del evento (permite re-invitar a alguien que ya está dentro).
- Los perfiles de usuario entregados no son perfiles de usuarios como vimos en clases.
- El diagrama presentado como flujo de estados del contenido, no es un flujo de estados. Los estados son los diferentes estados en los que algo puede estar y que guardamos en la db. Por ejemplo: está en borrador (guardado pero no visible todavía), está publicado, está baneado, etc. En el diagrama en vez ustedes están poniendo páginas del sitio, no estados, y acciones de UI, que no necesariamente cambian el estado de las cosas.
- En los flujos de páginas del contenido faltan todas las interacciones alternativas (cuando hay datos incorrectos, cuando el usuario cancela algo, etc). Solo está el "camino feliz".
- El tema de asignaciones de tareas se rompe bastante fácil, al poder editar todo con combos:
    - Si se crea una tarea sin usuario asignado, al intentar editarla el sitio crashea.
    - Si se edita una tarea y se la pone en estado "por hacer, no asignada", e igual se le deja un usuario asignado, luego de guardarla no se la puede editar más porque también crashea. 
    - Normalmente este tipo de cosas no deberían ser "editar una linea de la db con combos por cada campo". En vez, deberían ser cosas como un botón de asignar que te diga a qué usuario, y que el estado entonces se actualiza solo cuando se realiza la asignación, etc. Los estatos normalmente no son cosas que un usuario elige en un combo, sino que son cosas que se van cambiando por detrás en base a acciones que los usuarios hacen (ej: click en "desasignar", y eso actualiza el estado, etc).

### Otras observaciones:

- Sería muy útil que las invitaciones que uno recibe también se vean dentro de la web en alguna parte (no solo por mail).
- Sería muy útil ver el total de gastos en alguna parte.
- Sería muy útil ver cuánto tiene que pagar cada usuario, en base a cuánto gastó ya en sus tareas.
- 👍🏻  (no sabía que se podía hacer esto!)
- La validación de usuario logeado muestra un "alert" de JS en lugar de redirigir a la pantalla correspondiente, es poco amigable para el usuario.
- El segundo diagrama que se pide, el de flujos de páginas, lo hacemos con rectángulos y no con elipses. Estaría bueno que respeten el mismo formato para evitar confusiones.
- Es raro el tema de permisos de edición de las tareas: si el dueño del evento te asigna una tarea a vos, vos podés editarla y asignársela a otra persona. Y entonces luego de guardarla, vos ya no podés editarla. O todos deberían poder editarla, o no debería poder asignarle mi tarea a otro.


# Grupo 4: https://rafaelacolabora.azurewebsites.net/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 3       | No aprobada (no entregada)           |                                       |
|         | **PROYECTO CANCELADO**               |                                       |


# Grupo 5: https://canjea.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes | Aprobada pero detalle a corregir      |
| 2       | No aprobada, correcciones pendientes | Aprobada pero correcciones pendientes |
| 3       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 4       | No aprobada, correcciones pendientes | *En desarrollo*                       |
| 5       | *En desarrollo*                      |                                       |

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

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, detalles a corregir     | Aprobada con detalle a corregir       |
| 2       | No aprobada, correcciones pendientes | Aprobada pero correcciones pendientes |
| 3       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 4       | No aprobada, correcciones pendientes | *En desarrollo*                       |
| 5       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- La registración a veces está fallando al intentar enviar mails. Revisen el grupo, en un hilo comentamos lo de activar passwords específicas de aplicación, que necesitarían para que eso no suceda.
- En los forms de registración y de login, si hay algún problema, se vuelve al form pero sin mostrar los problemas en ninguna parte (ej: si las passwords no coinciden, o el nombre de usuario es inválido, o no tenemos la cuenta activada, etc).
- No es posible entrar a ver el detalle de un servicio que aparece en el listado (y tampoco se ven todos los campos en el listado, porque el nombre del servicio no se ve ahí).
- No hay filtros más allá de las categorías (ej: fechas, lugar, etc).
- Al sacar un turno, el paso de elegir el rango de fechas pide dos fechas sin indicar si se trata del inicio/fin del turno que uno quiere tener, o si es un rango de fechas dentro del cual nos van a asignar un turno.
- Al sacar un turno, luego del paso de elegir el rango de fechas, nos redirige a una página de perfil donde vemos el servicio del otro usuario, y podemos editarlo!!! (o sea, el usuario que pide el turno puede agarrar y cambiarle la descripción a la doctora a la que se lo pide). Por las dudas, esto lo probamos con el super usuario que ustedes nos dieron, porque al no poder registrar nuevos usuarios, no pudimos probar con un usuario normal.
- Al sacar turno, lo que se ve como calendario no son los momentos disponibles del profesional, sino un calendario con cosas hardcodeadas. Se nota que está en desarrollo todavía, porque al hacerle click además aparecen alerts con data de debug.
- No pudimos corregir la feature de aceptar turno por no poder registrar un segundo usuario.
- No encontramos la feature de cargar manualmente turnos siendo profesional.
- El modelo de datos en la entrega 3 apunta a una url que tira un 404, con lo que no estaría entregado.
- En los flujos de páginas faltarían las flechas de los casos donde los usuarios ingresan data incorrecta (bastante simple de arreglar).
- En los flujos de estados del contenido no pudimos corregir buena parte de lo que dicen las flechas porque la resolución de las imágenes no lo permite. Los estados y la estructura en general parecen bien, pero nos falta ver lo que dicen la mayoría de las flechas porque no se llega a leer. Usen más pixeles, que no son caros :p

![](https://i.imgur.com/L5PAcnI.png)


### Otras observaciones:

- Al eliminar un servicio sería importante tener algún tipo de confirmación. Es fácil hacer clicks sin querer :)


# Grupo 7: https://ingweb2021g7.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            | Estado en entrega extraordinaria          |
|---------|--------------------------------------|---------------------------------------|-------------------------------------------|
| 0       | Aprobada                             | -                                     |                                           |
| 1       | Aprobada con un detalle a corregir   | Aprobada con detalle a corregir       |                                           |
| 2       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  | Aprobada con detalle a corregir           |
| 3       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |                                           |
| 4       | No aprobada, correcciones pendientes | *En desarrollo*                       |                                           |
| 5       | *En desarrollo*                      |                                       |                                           |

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
