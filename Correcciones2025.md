# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Entrega 2] Sigue faltando el diagrama de flujo de estados de usuarios. 
- [Entrega 2] El flujo de páginas habla de una página de carga de código de 2FA, que no existe en la realidad. En vez, el sitio real tiene validación por link al mail. El flujo de la wiki debería ser el de la web que hicieron.
- [Entrega 2] El usuario admin que nos pasaron no permite loguearse en el sitio (el sitio pide login por mail, y ustedes nos pasaron un nombre de usuario).
- [Entrega 2] No vemos ningún link a la sección de administración por no poder loguearnos como admins.
- [Entrega 2] El sitio envía un mail de validación de cuenta, pero igual nos loguea sin haberla validado, lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente tengan un estado "pendiente de activar", etc).


# Grupo 2 (eventos nocturnos)

### Correcciones pendientes:

- [Entrega 2] Al entrar a la home estando logueados, nos sigue ofreciendo registrarnos.
- [Entrega 2] Un usuario pendiente de activación, no puede ser eliminado?
- [Entrega 2] La validación de la cuenta por mail está rota, envía un link que tiene una "/" de más en el medio.


# Grupo 3 (adopción animales)

### Correcciones pendientes:

- [Entrega 2] La página "Usuario no activado" es una página en el sitio? Si el usuario literalmente no está entrando al link, cómo puede el sitio estar mostrándole algo? Suena a que mezclaron estados con páginas. Y de la misma forma, hay una página de "usuario activo"? O es también mezcla de estados con páginas?


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Entrega 2] Los usuarios pendientes de activar, no pueden ser deshabilitados?
- [Entrega 2] Si un usuario es admin o no, es un cambio de rol o agregarle permisos, no un cambio de estado.
- [Entrega 2] El flujo de páginas mezcla cosas que son páginas (form de registro, mail de validación) con cosas que son estados (activo) y cosas que son pasos (regristro terminado). Revisen un poco cómo los hicimos en clases para acomodarlo.
- [Entrega 2] En el flujo de páginas faltan los caminos "no felices". Ej: qué pasa si carga datos inválidos en el registro? (vuelve a la misma página?).
- [Entrega 2] El usuario admin que nos pasaron no permite loguearse (dice que el mail no existe).
- [Entrega 2] Falta la sección de administración de usuarios pedida por la entrega (que permita al administrador listar, crear, modificar y eliminar usuarios). No pudimos verla porque no tenemos usuario admin que funcione.

### Comentarios:

- Al intentar entrar a una sección que requiera login y loguearse con redes sociales, el redirect no lleva luego a la página que uno estaba intentando acceder. No es un error grave porque en el caso de la autenticación por mail+password funciona bien, pero estaría bueno que lo arreglen.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- [Entrega 2] Qué diferencia hay entre los estados "activo" y "verificado"? No son lo mismo? No se entiende bien la diferencia explicada.
- [Entrega 2] Falta la sección de administración de usuarios pedida por la entrega (que permita al administrador listar, crear, modificar y eliminar usuarios).

### Comentarios:

- [Entrega 2] Pedíamos solo el flujo de páginas de registración, no era necesario todo lo demás, pero cero drama con que lo hayan sumado. Corregimos nomás la parte referida a la registración.


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Entrega 2] El sitio no permite registrar a dos usuarios que tengan el mismo nombre humano (ej: no se pueden registrar dos "Lucas Perez").
- [Entrega 2] Al intentar ingresar a una url que requiera login sin estar logueado, en vez de redireccionar al login y volver, el sitio redirecciona al login pero luego lleva a la home (luego de loguearse debería llevar a la url que queríamos acceder inicialmente).

# Grupo 7 (info parroquias)

### Correcciones pendientes:

- Ninguna :D


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail.
- [Entrega 2] En la url / siguen sucediendo cosas raras, por ejemplo estando logueados vemos un menú arriba a la derecha como si estuviésemos logueados pero al desplegarlo no hace nada. Seguros que "/" es algo que queremos que los usuarios vean si ya están logueados? Quizás hay que redirigirlos a "/home" si entran a "/" estando logueados, no?


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Entrega 2] En el flujo de páginas falta el flujo más importante: una vez que estamos en la página de registro, qué podemos hacer y a dónde nos lleva? Cómo nos registramos? (el actual solo permite volver para atrás o ir al login en vez).
- [Entrega 2] Como comentamos en clases, logueado y no logueado no son estados del usuario en la db. Son situaciones diferentes en su máquina, pero a nosotros a nivel estado del usuario en nuestra db, no nos cambia nada (no tenemos que guardar en la tabla de usuarios algo para indicar que está o no está logueado, no hay acciones diferentes que podamos hacer con el usuario para moverlo a otros estados, etc). Así que hay que arreglar el flujo de estados.
- [Entrega 2] La flecha 7 del flujo de estados, habla de una acción que no tiene sentido entre los estados que conecta: pasa de no estar validado a sí estar validado, con una acción que dice que "no la valida".


# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Entrega 1] Los donantes y los voluntarios, a nivel sitio, no son la misma clase de usuarios con los mismos permisos, features y secciones disponibles?
- [Entrega 1] Casi seguro les falta una clase de usuario "administrador del sitio", que se encarga de las tareas más técnicas.
- [Entrega 1] Faltarían algunos datos importantes en los perfiles de usuarios. Sobre todo no deberían faltar la edad, actividad, nivel de conocimientos técnicos, motivación por la cual entra al sitio, y si accede principalmente desde mobile o desktop.
- [Entrega 1] En el primer escenario de uso hablan de un sistema que calcula insumos para las comidas. Es una feature que planean agregar al sitio? Es un problema bastante complejo, y no se si tiene mucho sentido abarcarlo. Suena a que mejor sería reemplazar ese escenario de uso, por otro super importante que no mencionaron: el escenario del comedor queriendo publicar una necesidad para conseguir ayuda o donaciones.
- [Entrega 1] En los pasos de los escenarios de uso están dando muy poco detalle de cómo se logra resolver la necesidad, con pasos como "Contactar organizador": cómo se lo contacta? el sitio muestra un teléfono y lo llamamos? o le mando un mensaje por el sitio? otra cosa? etc. Agreguen un cachín más de detalle para que se entienda qué se hace en el sitio. Si quieren un buen ejemplo como para pulirlos, el grupo de las mascotas en adopción lo hizo muy bien [en los dos primeros](https://github.com/casuico/Ingenieria_Web/wiki/Entrega1).
- [Entrega 2] No se encontraron los diagramas de flujo de estados y de flujo de páginas en la url pedida de la wiki, no están entregados.
- [Entrega 2] No funciona la registración de usuarios.
- [Entrega 2] El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 2] Ese mismo proceso de validación, una vez agregado, debería también quedar reflejado en el flujo de estados (probablemente sumen un estado nuevo "pendiente de activar", etc).
- [Entrega 2] Estando logueados como admins, no vemos ningún link a la sección de administración. No tiene que depender de que el usuario adivine la url, tiene que estar accesible desde el sitio.
- [Entrega 2] Los usuarios que nos dieron tampoco nos dejan entrar a la sección de administración.
