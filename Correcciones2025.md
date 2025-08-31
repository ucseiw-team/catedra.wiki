# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Entrega 2] Suban los diagramas a la wiki (puede ser como imagen), no como links a otras webs, para que podamos clonarlos y ver cómo estaban a la fecha de entrega.
- [Entrega 2] Falta el diagrama de flujo de estados de usuarios. 
- [Entrega 2] Los diagramas presentados tampoco son de flujos de páginas. Revisen también cómo los vimos en clases.
- [Entrega 2] Estando logueados como admins, no vemos ningún link a la sección de administración. No tiene que depender de que el usuario adivine la url, tiene que estar accesible desde el sitio.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).


# Grupo 2 (eventos nocturnos)

### Correcciones pendientes:

- [Entrega 2] Si un usuario es organizador de eventos o no, es un cambio de rol o agregarle permisos, no un cambio de estado.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas para mandar spam in ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).

### Comentarios:

- [Entrega 2] Pedíamos solo el flujo de páginas de registración, no era necesario todo lo demás, pero cero drama con que lo hayan sumado. Corregimos nomás la parte referida a la registración.


# Grupo 3 (adopción animales)

### Correcciones pendientes:

- [Entrega1] En el escenario de uso de "dar una mascota en adopción": cómo se registra eso en el sitio para que la mascota no siga listada como en espera de adopción?
- [Entrega 2] El logout del sitio lleva al admin, no a la página pública.
- [Entrega 2] Los usuarios pendientes de activar y suspendidos, no pueden ser eliminados?
- [Entrega 2] El estado "Se registra" no es un estado, es una acción que lleva a un estado (No registrado) a otro (Validar Email).
- [Entrega 2] En el flujo de páginas faltan los caminos "no felices". Ej: qué pasa si carga datos inválidos en el registro? (vuelve a la misma página?).
- [Entrega 2] Es posible que el usuario haga click en el link de activación y su cuenta no se active?? El diagrama de flujo de páginas muestra eso, pero no entendemos cómo podría suceder.


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Entrega 2] Los usuarios pendientes de activar, no pueden ser deshabilitados?
- [Entrega 2] Si un usuario es admin o no, es un cambio de rol o agregarle permisos, no un cambio de estado.
- [Entrega 2] El flujo de páginas mezcla cosas que son páginas (form de registro, mail de validación) con cosas que son estados (activo) y cosas que son pasos (regristro terminado). Revisen un poco cómo los hicimos en clases para acomodarlo.
- [Entrega 2] En el flujo de páginas faltan los caminos "no felices". Ej: qué pasa si carga datos inválidos en el registro? (vuelve a la misma página?).
- [Entrega 2] Falta la sección de administración de usuarios pedida por la entrega (que permita al administrador listar, crear, modificar y eliminar usuarios).

### Comentarios:

- Al intentar entrar a una sección que requiera login y loguearse con redes sociales, el redirect no lleva luego a la página que uno estaba intentando acceder. No es un error grave porque en el caso de la autenticación por mail+password funciona bien, pero estaría bueno que lo arreglen.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- [Entrega 2] Falta el diagrama de flujo de estados de usuarios. 
- [Entrega 2] Falta la sección de administración de usuarios pedida por la entrega (que permita al administrador listar, crear, modificar y eliminar usuarios).

### Comentarios:

- [Entrega 2] Pedíamos solo el flujo de páginas de registración, no era necesario todo lo demás, pero cero drama con que lo hayan sumado. Corregimos nomás la parte referida a la registración.


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Entrega 2] Falta una sección que no requiera login como se pedía en la entrega (puede ser una home con info para "atraer" a los usuarios, etc).
- [Entrega 2] Las credenciales pasadas por mail no funcionan en el sitio (nos pasaron un usuario "admin", pero el sitio requiere login con email).
- [Entrega 2] Por las dudas: por mail nos pasaron un link a la sección de administración, pero eso el usuario tiene que poder verlo en el sitio mismo, no tener que entrar por una url diferente. Si el usuario está logueado y es admin, debe ver el link a esa sección. En el momento, ese link que nos pasaron tampoco funciona (tira un error 500). Y no pudimos acceder desde dentro del sitio tampoco por el problema mencionado con las credenciales que nos pasaron.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Al intentar ingresar a una url que requiera login sin estar logueado, en vez de redireccionar al login y volver, el sitio tira un error 404.
- [Entrega 2] No funciona el cerrar sesión.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail. Lo bueno es que ya lo tienen reflejado en el flujo de estados.

# Grupo 7 (info parroquias)

### Correcciones pendientes:

- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Estando logueados como admins, no vemos ningún link a la sección de administración. No tiene que depender de que el usuario sepa la url, tiene que estar accesible desde el sitio.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).
- [Entrega 2] Como comentamos en clases, logueado y no logueado no son estados del usuario en la db. Son situaciones diferentes en su máquina, pero a nosotros a nivel estado del usuario en nuestra db, no nos cambia nada (no tenemos que guardar en la tabla de usuarios algo para indicar que está o no está logueado, no hay acciones diferentes que podamos hacer con el usuario para moverlo a otros estados, etc).


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Entrega1] Quedó un poco roto el formato de los escenarios de uso. Nada grave, pero fíjense de acomodarlo.
- [Entrega 2] El sitio no permite registrarse para crear nuevos usuarios.
- [Entrega 2] El logout no funciona, queda en una página en blanco y si volvemos a las otras páginas el usuario sigue logueado.
- [Entrega 2] En la url / se sigue viendo un link al login incluso estando logueados (el botón "Empezar mi Bullet Journal"), y a la inversa, se ven links de "cerrar sesión" y "mi perfil" no estando logueados. Seguros que "/" es algo que queremos que los usuarios vean si ya están logueados? Quizás hay que redirigirlos a "/home"?
- [Entrega 2] Estando logueados como admins, no vemos ningún link a la sección de administración. No tiene que depender de que el usuario adivine la url, tiene que estar accesible desde el sitio.
- [Entrega 2] Como comentamos en clases, logueado y no logueado no son estados del usuario en la db. Son situaciones diferentes en su máquina, pero a nosotros a nivel estado del usuario en nuestra db, no nos cambia nada (no tenemos que guardar en la tabla de usuarios algo para indicar que está o no está logueado, no hay acciones diferentes que podamos hacer con el usuario para moverlo a otros estados, etc).
- [Entrega 2] Si un usuario es admin o no, es un cambio de rol o agregarle permisos, no un cambio de estado.
- [Entrega 2] En el flujo de páginas del registro suena a que el sitio no va a requerir ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail. Deberían tener en cuenta esto tanto para el registro funcionando en la web, como para el diagrama de flujo de páginas.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Entrega 2] No se encontraron los diagramas de flujo de estados y de flujo de páginas en la url pedida de la wiki, no están entregados.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).


# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Entrega 1] Los donantes y los voluntarios, a nivel sitio, no son la misma clase de usuarios con los mismos permisos, features y secciones disponibles?
- [Entrega 1] Casi seguro les falta una clase de usuario "administrador del sitio", que se encarga de las tareas más técnicas.
- [Entrega 1] Faltarían algunos datos importantes en los perfiles de usuarios. Sobre todo no deberían faltar la edad, actividad, nivel de conocimientos técnicos, motivación por la cual entra al sitio, y si accede principalmente desde mobile o desktop.
- [Entrega 1] En el primer escenario de uso hablan de un sistema que calcula insumos para las comidas. Es una feature que planean agregar al sitio? Es un problema bastante complejo, y no se si tiene mucho sentido abarcarlo. Suena a que mejor sería reemplazar ese escenario de uso, por otro super importante que no mencionaron: el escenario del comedor queriendo publicar una necesidad para conseguir ayuda o donaciones.
- [Entrega 1] En los pasos de los escenarios de uso están dando muy poco detalle de cómo se logra resolver la necesidad, con pasos como "Contactar organizador": cómo se lo contacta? el sitio muestra un teléfono y lo llamamos? o le mando un mensaje por el sitio? otra cosa? etc. Agreguen un cachín más de detalle para que se entienda qué se hace en el sitio. Si quieren un buen ejemplo como para pulirlos, el grupo de las mascotas en adopción lo hizo muy bien [en los dos primeros](https://github.com/casuico/Ingenieria_Web/wiki/Entrega1).
- [Entrega 2] No se encontraron los diagramas de flujo de estados y de flujo de páginas en la url pedida de la wiki, no están entregados.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).
- [Entrega 2] Estando logueados como admins, no vemos ningún link a la sección de administración. No tiene que depender de que el usuario adivine la url, tiene que estar accesible desde el sitio.
- [Entrega 2] Los usuarios que nos dieron tampoco nos dejan entrar a la sección de administración.

### Comentarios:

- Se les pasó la fecha para arreglar las correcciones pendientes de la Entrega 1 y no arreglaron ninguno de los items. Les damos una extensión extra, pero lo hacemos una sola vez por grupo! Tienen hasta el Jueves 04/09.
