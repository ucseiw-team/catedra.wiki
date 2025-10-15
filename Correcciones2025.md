# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Global] La registración en el sitio está fallando con un error 500.
- [Entrega 2] El flujo de estados de usuarios está bastante incompleto. No se pueden eliminar usuarios? No se podrían banear o suspender de alguna forma también?
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio envía un mail de validación de cuenta, pero igual nos loguea sin haberla validado, lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 3] Las imágenes se están borrando con cada reinicio del servidor, seguramente las están guardando en el servidor (que es efímero) y no en un storage persistente.
- [Entrega 4] No se está pudiendo cargar el pin de la posición de la escuela (para poder por ejemplo especificar posición precisa de escuelas que no tienen una dirección dentro de una ciudad, cuando están en la ruta, rurales, etc).
- [Entrega 4] No se está mostrando el mapa con la posición de la escuela en el detalle.
- [Entrega 4] El filtro de cercanía no está funcionando para escuelas donde no se especifique desde el admin sus coordenadas.
- [Entrega 4] No se pueden cargar fotos para el apartado de fotos del detalle.

### Comentarios:

- Sería útil desde el panel de admin poder volver para atrás al sitio.
- Ojo que se les están acumulando muchas cosas pendientes de entregas bastante viejas. Todo tiene que estar resuelto para regularizar.


# Grupo 2 (eventos nocturnos)

### Correcciones pendientes:

- [Global] La registración con usuario dentro del sitio (no login por redes sociales) está fallando con un error 500.
- [Entrega 3] Falta la feature de carga de eventos (o al menos no pudimos verla con los usuarios que tenemos).
- [Entrega 3] Los filtros no funcionan (nunca devuelven resultados).
- [Entrega 4] El límite de tickets por cuenta no funciona bien, porque permite que uno haga todas las compras que quiera.
- [Entrega 4] No encontramos feature de agregar o quitar entradas disponibles (editar desde el admin no podría ser, porque es riesgoso de que mientras se esté editando se compren más, y queda desfasado el número al guardar).

### Comentarios:

- Quizás para filtrar eventos por fecha sea mejor un rango? Discutible.
- Ojo que vienen bastante atrasados con las entregas, todavía hay cosas importantes de las entregas 3 y 4 sin funcionar, que son las features principales del sitio.


# Grupo 3 (adopción animales)

### Correcciones pendientes:

- [Entrega 3] La carga de mascotas está fallando con un error.
- [Entrega 4] Marcar mascotas como adoptadas y no adoptadas falla con un error.
- [Entrega 4] Falta la feature de registrarse o identificarse como entidad.
- [Entrega 4] No se puede editar el perfil. El botón de editar no hace nada.
- [Entrega 4] En el perfil tendría sentido mostrar las mascotas de forma más similar a como se ven en la home. Piensen en cosas como instagram, twitter, etc, que al entrar al perfil de alguien, uno ve su contenido publicado.

### Comentarios:

- Sigue sondando medio raro que los admins tengan que aprobar todas las publicaciones, pero se los dejamos a su criterio (van a entrar todos los días muchas veces por día a aprobarlas? porque si no, entre que la gente postea y ve el post público, pasan muchas horas o incluso días, y seguro van a pensar que el sitio está roto, van a cargarlas muchas veces probando, etc).
- Ojo, tienen el debug en True en prod!
- Ojo, tienen muchas de las features principales rotas por el problema del guardado de publicaciones.:w


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Entrega 2] La sección de administración de usuarios para los admins no permite crear, modificar y eliminar usuarios. La creación podría quedar fuera, pero lo demás es necesario para poder moderar el sitio (ej: eliminar un usuario que es un bot posteando publicidad, o cambiarle el estado a un usuario para suspenderlo, etc).
- [Entrega 3] No se encuentra la feature de poder darse de alta como conductor incluyendo alguna imagen.
- [Entrega 4] Al rechazar un viaje, el usuario a quien rechazamos no se entera y su pedido queda eternamente en espera.
- [Entrega 4] Al aceptar o rechazar un viaje, no se está enviando notificación al usuario por mail.
- [Entrega 4] Hay condiciones en las que quedamos en un bucle infinito de notificación que siempre vuelve a aparecer al ingresar, por más que es algo ya resuelto (por ejemplo, un viaje rechazado).
- [Entrega 4] Al subir la foto del viaje, no se está tomando como default la foto subida en la feature de la entrega 3 (que falta implementar).

### Comentarios:

- Al intentar entrar a una sección que requiera login y loguearse con redes sociales, el redirect no lleva luego a la página que uno estaba intentando acceder. No es un error grave porque en el caso de la autenticación por mail+password funciona bien, pero estaría bueno que lo arreglen.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- [Entrega 3] Está roto postear feedback sin estar logueado (se limpia el form, pero no se guarda).
- [Entrega 4] Falta la feature de poder configurar si se admiten votos anónimos o no.

### Comentarios:

Ninguno.


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Entrega 3] La carga manual de correlativas falla con un error.
- [Entrega 3] La carga manual de la carrera no funciona, luego de cargar materias, la UI no nos deja guardarla de ninguna forma.
- [Entrega 3] No funciona la edición de materias y correlativas (dispara un error).
- [Entrega 3] Al entrar a secciones, no hay forma de volver a la home (aparte del botón "atrás" del navegador).
- [Entrega 4] No existe la feature de compartir link para clonar carrera (recuerden que no era exportar un archivo, sino compartir un link. Igualmente el exportar que tienen, siempre exporta una planilla predeterminada fija, no la carrera del usuario).


# Grupo 7 (info parroquias)

### Correcciones pendientes:

- [Global] El sitio está caído en este momento, por lo que no pudimos corregir mucho de las entregas.
- [Entrega 3] Los usuarios no pueden cargar actividades de las parroquias como quedamos en la consigna, pero vemos que sí pueden cargar noticias. Recuerden que si preferían hacer algo diferente a lo que acordamos, hay que charlarlo y volver a acordar otra cosa.
- [Entrega 3] No se puede filtrar la lista de actividades.
- [Entrega 3] No se puede entrar a ver el detalle de una actividad.
- [Entrega 4] Al crearse noticias de una parroquia a la que estamos subscriptos, no llega el mail de notificación (llegamos a probarlo antes de que se caiga).


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Global] Al loguearnos con el admin (el único usuario que estamos pudiendo usar), nos lleva directamente al admin de Django, por lo que tenemos que volver a entrar al sitio a mano.
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail.

### Comentarios:

- Espectacular cómo las features core del sitio están funcionando muy bien en cada entrega.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Global] Recuerden que el sitio se tiene que ver relativamente razonable. No les pedimos ser diseñadores y que se vea super bien, pero el estilo de la UI tiene que ser usable, no un html pelado sin estilos. El login y registro todavía están pelados.
- [Entrega 4] No hay nada que te alerte de que termina el tiempo del pomodoro, si no estás mirando la pantalla no te das cuenta y comienza el nuevo contador. Sería importante al menos un "ping" auditivo.
- [Entrega 4] No logramos que se reproduzca música por Spotify incluso teniendo cuenta premium y la app de celular abierta.

# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Global] Quedó un poco molesto lo de tener que volver siempre al inicio y scrollear para encontrar el link para ir a la lista de comedores. Suena a que debería ser un link listado en las secciones de arriba, es lo principal del sitio, no?
- [Entrega 4] Entrar a la sección de comedores favoritos hace crashear el sitio con un error 500.
- [Entrega 4] Es posible cargar necesidades para cualquier comedor, incluyendo los de los que no somos dueños.
- [Entrega 4] Al cargar una necesidad, hay un campo Tipo de Publicación que muestra opciones sin sentido.
- [Entrega 4] Entrar a la sección de mis donaciones hace crashear el sitio con un error 500.
- [Entrega 4] Al realizar la donación, no llega el mail con la notificación al dueño del comedor.

### Comentarios:

- Al cargar un comedor, en el campo "Tipo de comedor" sería bueno sugerir opciones, porque no queda tan claro qué hay que poner ahí.
- Lo de compartir el comedor es una pavada en código, pero muy útil. Bien detectada esa feature útil y rápida :)
- El modo oscuro parece que en Windows con Edge está medio roto (con Firefox en Linux anduvo bien).
