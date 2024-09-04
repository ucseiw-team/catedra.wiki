# Grupo 1 (turnos pádel):

### Correcciones pendientes:

- En la entrega 1 faltan las 3 alternativas offline (cómo resuelve la gente las necesidades que ustedes quieren resolver, con cosas que no sean apps o webs? Ej: en persona, llamar por tel, boca a boca, etc).
- En los perfiles de usuario (entrega 1) falta de dónde acceden (desktop/mobile/ambas?), gustos, trabajo. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- En los escenarios de uso (entrega 1) aclaren qué clase de usuario es. Adivinamos que son usuarios de tipo jugador, pero mejor que esté explícito. Asumimos que el título es la necesidad.
- En los dos primeros escenarios de uso, probablemente falta alguna notificación al recibir confirmación, no? Estaría bueno hacerlo explícito ahí.
- Hace falta un perfil de usuario de alguien que se imaginen como manager de un complejo, para tener también presentes a esos usuarios en el diseño del sitio.
- En la entrega 2, un usuario suspendido o registrado pero no verificado, no puede ser eliminado también? Y quiénes hacen las acciones de suspender, eliminar y reactivar? (admin/usuario/ambos/depende, etc)
- En la entrega 2, el flujo de registración no contempla que el usuario pueda cargar datos incorrectos, y tampoco está mostrando los pasos de validación del mail que existen en el sitio.
- En la entrega 2, el sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos. Pongan simplemente un link en la home a una vista que requiera login usando el decorador de @login_required, y si todo está bien configurado, debería suceder :)
- Profes tienen que corregir Entrega 3.

### Comentarios:

- No es obligatorio, pero quizás sería importante sumar el escenario de uso principal desde el punto de vista del manager de un complejo: aceptar los turnos. Para tener eso siempre en cuenta a la hora de pensar las features.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Están seguros de que quieren dejar toda la data privada y que la única forma de ver algo sea estando logueado? No tendría por ejemplo sentido dejar al usuario ver los complejos, y pedirle login cuando quiera hacer algo? Para atraer a la gente.
- Por las dudas, le cambiamos la contraseña al usuario admin que nos pasaron para usar una más fácil de tipear :)


# Grupo 2 (prode fútbol):

### Correcciones pendientes:

- En las alternativas online de la entrega 1, mencionan como desventaja de Superliga Predict que solo cubre la Superliga, ustedes que cubrirían? Pueden sumarlo a la justificación, o aclararlo ahí mismo.
- En los perfiles de usuario (entrega 1) falta de dónde acceden (desktop/mobile/ambas?), trabajo (en algunos) y nivel técnico. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- No lo charlamos en clases, pero la idea de los escenaros de uso es que se enfoquen en los usuarios finales del sitio y las features que tienen que resolver para ellos, no tanto en lo que ustedes deberían hacer como admins por detrás. Así que reemplacen ese tercer escenario de uso con uno de un usuario final (ej: quizás la manera en la que se puede armar un grupo privado para tener un ranking entre amigos?).
- En la entrega 2, un usuario suspendido o esperando verificación no puede ser eliminado también?
- El usuario mismo puede reactivar su cuenta luego de ser suspendido? No es medio como decirle a un preso "cuando quieras cancelate tu condena eh"?, jeje. Probablemente es el admin quien puede hacer eso.
- En la entrega 2, el flujo de registración no está mostrando los pasos de validación del mail que existen en el sitio.
- En la entrega 2, la página que requiere login (la del link "comenzar a jugar") redirige al login si no estábamos logueados, pero luego de loguearnos, nos devuelve a la home en lugar de a la página que intentamos abrir. Están usando el decorador `@login_required`?
- Profes tienen que corregir Entrega 3.

### Comentarios:

- Por lo general no les pedimos perfiles de usuarios de ejemplo de los roles de administradores del sitio, ya que asumimos que serían ustedes y ustedes ya se auto-conocen, pero cero drama con que hayan agregado uno! :)
- En los escenarios de uso traten de ser más concretos con la necesidad y los pasos para resolverla. Un buen ejemplo si quieren espiar, son los del grupo 3. Fíjense que los pasos son cosas como "hace click en tal sección", "crea una nueva publicación", etc, y no cosas más generales como "realiza un análisis mirando tales contenidos". No hace falta que modifiquen los que ya tienen, pero pueden tener esto en cuenta para el que faltaría agregar.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.



# Grupo 3 (grupos edificios):

### Correcciones pendientes:

- Las redes sociales son una alternativa online (entrega 1), no offline, ya que son una app y/o web. Muevan ese item a la sección de alternativas online, y sumen otra alternativa offline. Por ejemplo, podrían agregar una de las formas más comunes de resolver temas del edificio, que es ir a hablar en persona con el conserje.
- En los perfiles de usuario (entrega 1) falta de dónde acceden (desktop/mobile/ambas?), gustos, nivel técnico. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- En las clases de usuario faltaría el administrador del sitio en general, que también va a estar accediendo y va a tener usos propios de ese rol (ej: dar de alta un nuevo edificio, etc).
- En la entrega 2, administrador y normal no son estados de los usuarios sino roles, no deberían ser parte de ese flujo.
- En la entrega 2, los usuarios no pueden ser suspendidos o baneados de ninguna forma? El único camino si hacen algo malo es eliminarlos?
- La registración no está funcionando actualmente, nos falla con este error: https://i.imgur.com/pjxxGQc.png
- En la entrega 2, el sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos.
- En la entrega 2, el flujo de registración no está tiene pasos de validación del mail. No pudimos probar el sitio en si porque está fallando la registración, pero no valida mail al registrarse? Si lo hace, deberían reflejarlo en el flujo de páginas.
- Profes tienen que corregir Entrega 3.

### Comentarios:

- Un detalle en entrega 1: "duenio" -> "dueño"



# Grupo 4 (descuentos):

### Correcciones pendientes:

- Las entregas no están en las urls de la wiki que les pedíamos porque tienen un guión, con lo que se nos rompen las herramientas de corrección automática.
- Faltaría una mini intro en la justificación del proyecto (entrega 1) que explique en pocas palabras qué es el sitio, qué hace. Está bien luego tener la lista detallada de features principales, pero hacen falta antes una o dos oraciones que introduzcan rápidamente la idea general del sitio, para que alguien que lee no tenga que deducirlo a partir de las features.
- En las clases de usuarios hay algo que suena a que es un error, pero no estamos seguros: solo los moderadores pueden cargar descuentos? No era la idea que cualquiera los pueda cargar, y después sean votados y demás?
- En los perfiles de usuario (entrega 1) falta de dónde acceden (desktop/mobile/ambas?) y gustos. Es data que ayuda un poco más a imaginarnos a la persona concreta y cómo le va a resultar el uso del sitio.
- En los escenarios de uso (entrega 1), las clases de usuarios deberían ser las que ustedes enumeraron más arriba.
- En los escenarios de uso (entrega 1), no queda del todo claro cómo funciona el sitio, simplificaron un poco de más. Por ejemplo: qué significa "guarda el descuento"? Tiene un botón de favear o algo así? Se copia el link de la web? Otra cosa? Sobre todo en el primer y tercer escenarios, no queda tan claro cómo se resuelven en el sitio. Si quieren miren por ejemplo cómo los resolvieron en el grupo 3, para darse una idea.
- En la entrega 2, ser o no ser moderador no es un estado sino un rol, así que no debería ser parte de ese flujo. Es un rol que se le puede asignar a un usuario, más allá de en qué estado está.
- En la entrega 2, el usuario no pasa por ningún mecanismo de validación de cuenta antes de estar en estado "normal"? No hay un estado intermedio ahí, mientras esperamos que valide la cuenta por ejemplo por mail?
- En la entrega 2, los usuarios no pueden ser suspendidos o baneados de ninguna forma? El único camino si hacen algo malo es eliminarlos?
- En la entrega 2, el flujo de registración no está mostrando los pasos de validación del mail que existen en el sitio.
- La registración pide un campo de "habilitar/deshabilitar" registración con contraseña, que re suena a algo super interno que no debería pedírsele al usuario. Quizás lo habilitaron sin querer?
- En la entrega 2, el sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos. Pongan simplemente un link en la home a una vista que requiera login usando el decorador de @login_required (por ejemplo la view de crear descuento), y si todo está bien configurado, debería suceder :)
- El usuario que nos habían pasado por mail como superusuario no pareciera estar funcionando (fisa / Sup...).
- Profes tienen que corregir Entrega 3.

### Comentarios:

- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.

