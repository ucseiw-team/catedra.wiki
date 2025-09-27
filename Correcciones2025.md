# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Global] La registración en el sitio está fallando con un error 500.
- [Entrega 2] El flujo de estados de usuarios está bastante incompleto. No se pueden eliminar usuarios? No se podrían banear o suspender de alguna forma también?
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio envía un mail de validación de cuenta, pero igual nos loguea sin haberla validado, lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 3] El detalle de la escuela definitivamente debería decir qué turnos tiene.
- [Entrega 3] El filtro por turno no está funcionando bien, hay escuelas que no son listadas por más que tienen el turno elegido. Por ejemplo Escuelandia tiene turnos Tarde y Noche, y si elegimos esos valores en los filtros, no aparece.

### Comentarios:

- Sería útil desde el panel de admin poder volver para atrás al sitio.


# Grupo 2 (eventos nocturnos)

### Correcciones pendientes:

- [Global] La registración con usuario dentro del sitio (no login por redes sociales) está fallando con un error 500.
- [Entrega 3] El botón de Publish Your Event no funciona, con lo que no pudimos probar la carga de eventos. Hace un refresh de la página, pero sigue en la home.

### Comentarios:

- Quizás para filtrar eventos por fecha sea mejor un rango? Discutible.


# Grupo 3 (adopción animales)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Entrega 3] Quisimos cargar una tortuga con 80 años de edad y no nos lo permitió.
- [Entrega 3] Filtrar por edad exacta entendemos que no tiene mucho sentido, sí quizás sería más útil por rango, o por "mayor / menor que".

### Comentarios:

- Sigue sondando medio raro que los admins tengan que aprobar todas las publicaciones, pero se los dejamos a su criterio (van a entrar todos los días muchas veces por día a aprobarlas? porque si no, entre que la gente postea y ve el post público, pasan muchas horas o incluso días, y seguro van a pensar que el sitio está roto, van a cargarlas muchas veces probando, etc).


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Global] Al registrarnos, luego nos pide completar un perfil. El wizard del perfil nunca termina de ejecutar bien el último paso, y siempre nos lo sigue mostrando al entrar, con lo que es imposible usar cualquier otro usuario que no sea el admin que nos dieron para probar el sitio. Además nos vuelve a pedir un mail, cuando para registrarnos ya dimos ese dato.
- [Entrega 2] La sección de administración de usuarios para los admins no permite crear, modificar y eliminar usuarios. La creación podría quedar fuera, pero lo demás es necesario para poder moderar el sitio (ej: eliminar un usuario que es un bot posteando publicidad, o cambiarle el estado a un usuario para suspenderlo, etc).
- [Entrega 3] Cargar viajes está fallando con un error 500.
- [Entrega 3] Los filtros no funcionan, siempre se muestran los mismos viajes en la lista.
- [Entrega 3] Al clickear los viajes, todos abren la misma ventana de detalles hardcodeados.
- [Entrega 3] No se encuentra la feature de poder darse de alta como conductor incluyendo alguna imagen.
- [Entrega 3] Hay un segundo lugar donde publicar viajes: un botón en la sección de Mis Viajes que no funciona.

### Comentarios:

- Al intentar entrar a una sección que requiera login y loguearse con redes sociales, el redirect no lleva luego a la página que uno estaba intentando acceder. No es un error grave porque en el caso de la autenticación por mail+password funciona bien, pero estaría bueno que lo arreglen.
- Ojo que están metiendo mucho trabajo en la estética del sitio (que se ve muy lindo), pero las features principales no están funcionando, que es lo más importante.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- [Entrega 2] Qué diferencia hay entre los estados "activo" y "verificado"? No son lo mismo? Por las dudas, vemos que cambiaron la descripción pero siguen los estados en el diagrama.
- [Entrega 2] Un usuario pendiente de verificación debería poder ser eliminado también.
- [Entrega 2] Falta la sección de administración de usuarios pedida por la entrega (que permita al administrador listar, crear, modificar y eliminar usuarios). Quizás la hicieron y el usuario que nos dieron no tiene accesso?

### Comentarios:

- [Entrega 2] Pedíamos solo el flujo de páginas de registración, no era necesario todo lo demás, pero cero drama con que lo hayan sumado. Corregimos nomás la parte referida a la registración.
- Al cargar feedback desde la página del administrador del comercio, se puede elegir una fecha que no nos queda claro para qué es.


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error de conexión), y no existen más los usuarios que teníamos registrados, por lo que no podemos corregir las entregas (el usuario admin que nos dieron nos redirige al admin de django, con lo que tampoco pudimos usarlo).
- [Entrega 3] No pudo ser corregida porque no podemos loguearnos ni registrarnos.
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio no permite registrar a dos usuarios que tengan el mismo nombre humano (ej: no se pueden registrar dos "Lucas Perez").
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando y no nos funcionan los usuarios conocidos) Al intentar ingresar a una url que requiera login sin estar logueado, en vez de redireccionar al login y volver, el sitio redirecciona al login pero luego lleva a la home (luego de loguearse debería llevar a la url que queríamos acceder inicialmente).


# Grupo 7 (info parroquias)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Entrega 3] Los usuarios no pueden cargar actividades de las parroquias como quedamos en la consigna, pero vemos que sí pueden cargar noticias. Recuerden que si preferían hacer algo diferente a lo que acordamos, hay que charlarlo y volver a acordar otra cosa.
- [Entrega 3] No se puede filtrar la lista de actividades.
- [Entrega 3] No se puede entrar a ver el detalle de una actividad.


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500), y no existen más los usuarios que teníamos registrados (tampoco funciona másel usuario admin que nos habían compartido), por lo que no podemos corregir las entregas.
- [Entrega 3] No pudo ser corregida porque no podemos loguearnos ni registrarnos.
- [Global] Recuerden que el sitio se tiene que ver relativamente razonable. No les pedimos ser diseñadores y que se vea super bien, pero el estilo de la UI tiene que ser usable, no un html pelado sin estilos. El login y registro todavía están pelados.


# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.

### Comentarios:

- Al cargar un comedor, en el campo "Tipo de comedor" sería bueno sugerir opciones, porque no queda tan claro qué hay que poner ahí.
- Lo de compartir el comedor es una pavada en código, pero muy útil. Bien detectada esa feature útil y rápida :)
