# Grupo 1 (autos históricos):

### Correcciones pendientes:

- Entrega1: en las clases de usuarios, seguramente deberían tener una clase de usuarios administradores también.
- Entrega1: en los perfiles de usuarios incluyan los niveles de conocimientos técnicos y el tipo principal de dispositivo que usarían, que son datos que importan mucho.
- Entrega2: en el flujo de estados, un usuario suspendido y un usuario con validación pendiente probablemente también puedan ser eliminados por el admin, no?
- Entrega2: en el flujo de estados hablan de validación al registrarse, pero en el flujo de páginas eso no se ve reflejado. Falta seguramente una caja de click en mail de validación.
- Entrega2: en el flujo de páginas, "Inicio" y "MainPage" no son la misma página?
- Entrega2: en el admin de usuarios no se ven los usuarios existentes, solo aparecen si creamos un usuario a mano desde el panel.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Muy pulido el sitio! :)



# Grupo 2 (alquiler inmuebles):

### Correcciones pendientes:

- Entrega2: en el flujo de estados, un usuario limitado y un usuario con activación pendiente probablemente también puedan ser eliminados por el admin, no?
- Entrega2: al cerrar sesión no se vuelve a la página de inicio, como se describe en el flujo de páginas.
- Entrega2: la web no envía mail de activación de cuenta, como se describe en el flujo de páginas, sino que activa al usuario inmediatamente.
- Entrega2: al intentar realizar una acción que requiere login, el sitio no redirije a dicha página luego de terminar de loguearse, sino que vuelve siempre a la home.
- Entrega2: no estamos pudiendo loguearnos con el usuario admin que nos pasaron, porque tira un error de archivo no encontrado.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- La Entrega 2 en la wiki es la entrega que hicieron en el grupo de Alejandro el año pasado. Esperamos que el resto del grupo aunque sea lo haya leído, para entender los temas y saber hacer la práctica cuando sea el momento de hacerlo solos en el parcial.



# Grupo 3 (planificador viajes):

### Correcciones pendientes:

- Entrega1: en los perfiles de usuarios incluyan el tipo principal de dispositivo que usarían, que es un dato que importa mucho.
- Entrega2: faltan algunos caminos de casos con datos incorrectos (forms de recupero de contraseña y de registración).
- Entrega2: la web no envía mail de activación de cuenta, como se describe en el flujo de páginas, sino que activa al usuario inmediatamente.
- Entrega2: el flujo de páginas habla de la feature de recuperar contraseña pero en el sitio no se encuentra implementada.
- Entrega2: el link de Perfil lleva a creación de viaje, eso seguramente es un bug.
- Entrega2: algunas cosas del sitio están en inglés y otras en español, unificar en un solo idioma.
- Entrega2: no es posible eliminar usuarios de ninguna manera? solo bloquearlos? Qué pasa por ejemplo si un admin quiere borrar usuarios que nunca terminaron de activar sus cuentas hace años, o cientos de bots (cuentas) creadas para spam?

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.



# Grupo 4 (donar sangre):

### Correcciones pendientes:

- Entrega1: en las clases de usuarios, seguramente deberían tener una clase de usuarios administradores también.
- Entrega1: en los perfiles de usuarios incluyan los niveles de conocimientos técnicos y el tipo principal de dispositivo que usarían, que son datos que importan mucho.
- Entrega1: el segundo escenario de uso no deja muy claro cómo la persona se entera de que hay alguien compatible necesitando una donación. Sería una notificación? O entra periódicamente a mirar?
- Entrega2: el estado "en recuperación" suena a que más que un estado del flujo de estados, es algo aparte. No un valor más del campo estado del User, sino más bien un campo "fecha_última_donación" y que el sitio muestre o no cosas en base a ese otro campo.
- Entrega2: no es posible eliminar usuarios de ninguna manera? solo bloquearlos? Qué pasa por ejemplo si un admin quiere borrar usuarios que nunca terminaron de activar sus cuentas hace años, o cientos de bots (cuentas) creadas para spam?
- Entrega2: la web no envía mail de activación de cuenta, como se describe en el flujo de páginas, sino que activa al usuario inmediatamente.
 
### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Están claros los escenarios de uso (salvo un detalle del segundo). Quizás se podrían haber escrito de forma más concreta, pero la idea se entiende igual así que los consideramos bien.
- Por lo general es buena idea agregar un link al form de registración en la pantalla de login, y vice versa.



# Grupo 5 (perfiles futbolistas):

### Correcciones pendientes:

- Entrega1: en las clases de usuarios, seguramente deberían tener una clase de usuarios administradores también.
- Entrega1: en los perfiles de usuarios incluyan el tipo principal de dispositivo que usarían, que es un dato que importa mucho.
- Entrega1: en el segudo escenario de uso, la necesidad probablemente no es "subir un video" sino algo como "darse a conocer", "mostrar lo bien que juega", o algo similar a eso. Subir el video es el medio por el cual resuelve esa necesidad.
- Entrega2: en el flujo de estados, cuál es la diferencia entre Registrado y Verificado? Si verificado es que validó su mail, entonces no tiene sentido que de Baneado vuelva a Registrado, ya que no perdería la validación de su mail. O es otra cosa?
- Entrega2: no es posible eliminar usuarios de ninguna manera? solo bloquearlos? Qué pasa por ejemplo si un admin quiere borrar usuarios que nunca terminaron de activar sus cuentas hace años, o cientos de bots (cuentas) creadas para spam?
- Entrega2: al cerrar sesión, en lugar de ir a Home no debería ir a Inicio? Home no requiere estar logueado? Qué son bien esas dos páginas si son diferentes? No será que es una sola y se les mezclaron cosas en el diagrama?
- Entrega2: desde el formulario de inicio de sesión hay dos flechas de inicio correcto que llevan a dos lugares diferentes. Suena a que lo estuvieron modificando y les quedaron cosas mezcladas de dos versiones diferentes que querían hacer. Home y Feed no serán la misma página?
- Entrega2: luego de la registración el diagrama dice que se va a Feed, pero en la realidad se va a Login.
- Entrega2: la web no tiene ningún mecanismo de validación de cuenta (mail, redes sociales, etc), cosa que no es para nada buena idea, porque permitiría creación automatizada de cientos de cuentas de spam, suplantar identidad, etc.
- Entrega2: la web va pasando por páginas que no tienen ninguna manera de volver a ir a las otras. Ej: después de loguearse uno va al Feed, y ahí ya no hay forma de desloguearse, porque eso está en la página inicial solamente. Usen un template base para reutilizar los links a las secciones principales, etc.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso (salvo un detalle del segundo).
- Por lo general es buena idea agregar un link al form de registración en la pantalla de login, y vice versa.



# Grupo 6 (historias médicas):

(PROYECTO CANCELADO)
