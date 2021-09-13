# Grupo 1 (sin url, proyecto cancelado)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | Aprobada con detalles mejorables     |                                       |

**Proyecto cancelado**


# Grupo 2 (url no presentada, proyecto cancelado)

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes |                                       |
| 2       | No aprobada, no entregada en parte   |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- Tienen dos competidores enormes que no tuvieron en cuenta: Amazon (por medio de sus ebook readers, donde la gente compra libros para leer), y Book Depository (venta de libros con envío global, mucha gente en Argentina compra por ahí). Deberían incluírlos en el análisis competitivo, porque son una parte grande de la compra y venta de libros actualmente.
- En los perfiles de usuario no hace falta poner un mail, pero sí faltarían cosas que ayuden a entender cómo son y cómo van a usar el sitio. Edad, conocimientos de uso de pc, si va a entrar desde el celular o una computadora de escritorio, gustos y cosas relacionadas con el tema del sitio, etc.
- No entregaron la url y datos de usuario administrador para poder corregir la Entrega 2.
- Usuario No Registrado no sería un estado en la db, porque justamente es alguien que no intentó registrarse. Si quieren se puede incluir igual en el diagrama, pero márquenlo de forma diferente.

### Otras observaciones:

- No hacía falta hacer el flujo de páginas de todo lo demás aparte de la registración y activación, pero no hay drama con que lo hayan hecho :)

**Proyecto cancelado**

# Grupo 3: https://organizat.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes |                                       |
| 2       | No aprobada, correcciones pendientes |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En el análisis competitivo faltarían alternativas offline. Por ejemplo, la gente puede organizarse simplemente hablando y distribuyéndose el trabajo en persona.
- En el análisis competitivo faltaría la alternativa online probablemente más usada para esto: apps de mensajería (whatsapp, facebook, mail, etc). Es lo que la gente usa casi siempre para resolver este problema, así que ustedes van a tener que convencerlos de dejar esas herramientas en favor de la de ustedes.
- Faltaron los perfiles de usuarios de ejemplo. Quizás se olvidaron? Porque está el título, pero nada de texto dentro.
- En los escenarios de uso es super importante que arranquen con la necesidad que el usuario viene a resolver. Ej: un usuario necesita organizar un viaje de pesca. Para ello, blablabla... Ustedes describieron lo que puede hacer en el sitio, pero no por qué, qué necesidad están resolviendo con eso.
- En los escenarios de uso falta un poco de especificidad respecto a cómo el usuario hace lo que dicen en el sitio. Ej: "entra al menú bla, clickea la opción X, eso lo lleva al listado de Z".
- La registración está fallando con problemas de autenticación de smtp. También en otros intentos no mostró ningún error, pero tampoco envió el mail de activación.
- El link de administración no funciona cuando estamos logueados, probablemente le falta una "/" al inicio de la url.
- El flujo de estados tiene varios problemas: 
    - Visitante no sería un estado en la db, porque justamente es alguien que no intentó registrarse. Si quieren se puede incluir igual en el diagrama, pero márquenlo de forma diferente.
    - La separación entre Registrado y En Proceso de Validación no existe en la realidad: son la misma cosa, ustedes no tienen un cambio de estado en la db cuando el usuario recibe el mail, no tienen forma de enterarse de que lo recibió. En la db solo van a tener un estado donde el usuario está pendiente de activar su cuenta, y luego cuando entre al link, ese usuario va a pasar a un estado ya activado. No hay un paso intermedio del que ustedes puedan enterarse para cambiar el estado en la db.
    - Faltan los estados posibles después de Validado: no se lo puede banear? no se lo puede eliminar?
- En el flujo de páginas, tienen un paso muy mágico que deberían  mostrar cómo se hace, cuáles son las páginas/botones/links para eso: el paso que dice "el usuario activa su cuenta". Ahí "escondieron" una parte no menor del diagrama.

### Otras observaciones:

- 👍🏻  (no sabía que se podía hacer esto!)


# Grupo 4: https://rafaelacolabora.azurewebsites.net/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes |                                       |
| 2       | No aprobada, correcciones pendientes |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- El segundo escenario de uso parte con esto: "El usuario tiene como necesidad comentar una publicación". Esto no es muy real, la gente no se levanta con ganas de comentar en algún post :) En vez, la necesidad probablemente sea algo como "Después de ver una publicación, el usuario necesita consultar por detalles respecto a cómo colaborar"... Etc. Una necesidad real, y luego cómo se resuelve con alguna feature del sitio.
- En el primer escenario pasa lo mismo pero menos grave. La necesidad es probablemente algo como "conseguir dinero para X causa", y la feature que ustedes dan para resolver esa necesidad es publicar una publicación. El usuario no tiene necesidad de hacer una publicación, sino de conseguir donaciones.
- No hay ningún escenario de uso de alguien que quiera donar/ayudar, y por eso entre al sitio a ver en qué puede colaborar? No sería uno de los principales?
- Algo que no nos quedó claro: en qué momento y cómo usan la activación de la cuenta? En el flujo de páginas pareciera que es un paso extra opcional que el usuario hace si quiere. Y en la registración pareciera que no requiere activar la cuenta para usar el sitio. Esto es así?
- En el flujo de páginas de la activación, qué es la flecha que va desde la última página hacia la primera? Qué acción genera eso?
- Faltó un link que se vea no estando logueado pero que lleve a una página que requiera login, para probar que redirecciona al login y luego de vuelta a la página automáticamente si el usuario no estaba logueado.
- El flujo de páginas y estados de la wiki no es el mismo que está implementado en el sitio.

### Otras observaciones:

- Es realmente necesario pedir el cuil en la registración?
- Si la contraseña tiene requerimientos de caracteres a incluir, sería bueno clarificar al usuario como debe ser la contraseña desde la primera instancia, no dejar que vaya probando y fallando y recién ahí decirle qué requiere.


# Grupo 5: https://canjea.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes |                                       |
| 2       | No aprobada, correcciones pendientes |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- Como alternativa offline falta probablemente la forma más común de canje: entre conocidos (amigos, familia, etc), intercambiando cosas que saben que el otro tiene y les interesa.
- Otra alternativa offline importante que existe y faltaría, son las ferias de trueque.
- Los perfiles de usuarios no son una descripción genérica de usuarios, sino ejemplos concretos como vimos en clases, para ayudarnos a ponernos en el lugar del usuario y sus necesidades (incluyendo datos que nos ayuden a entenderlo, como edad, conocimientos, gustos, necesidad que quiere resolver con el sitio, etc).
- Faltaría un escenario de uso importante que probablemente exista mucho: la persona que está buscando para "ver qué encuentra", como cuando la gente va a una feria de trueque a ver si encuentra algo interesante.
- En los escenarios de uso falta un poco de especificidad respecto a cómo el usuario hace lo que dicen en el sitio. Ej: "entra al menú bla, clickea la opción X, eso lo lleva al listado de Z".
- En el flujo de estados: un usuario activo no puede eliminar su cuenta?
- El flujo de páginas no es un flujo de páginas, sino un diagrama de flujo (de los de programación, etc). La idea de un diagrama de flujo de páginas es ver las páginas del sitio y las acciones que van haciendo que el usuario se mueva entre ellas para lograr algo (en este caso, registrarse). Pueden ver un buen ejemplo de esto resuelto en el grupo 2 (aunque ellos agregaron bastante más de lo que hacía falta, porque abarcaron más features, como recuperar contraseña).
- Faltó un link que se vea no estando logueado pero que lleve a una página que requiera login, para probar que redirecciona al login y luego de vuelta a la página automáticamente si el usuario no estaba logueado.

### Otras observaciones:

- Ojo con las desventajas que listan de truequeweb.com, no vaya a ser que caigan en la misma :)
- En la registración se están pidiendo bastantes datos, quizás podría simplificarse y pedir solo mail y password, o nombre de usuario y password, etc.
- El link de recuperar contraseña no está funcionando. No era parte de la entrega, pero avisamos por las dudas.


# Grupo 6: https://sacatuturno.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, detalles a corregir     |                                       |
| 2       | No aprobada, correcciones pendientes |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En el análisis competitivo haría falta considerar competidores desde el lado del manejo de la agenda de turnos, ya que el sitio de ustedes reemplazaría también esa función, que la gente resuelve con otras herramientas hoy en día.
- En los perfiles de usuarios se podría agregar un poco más de info que describa a la persona, para tener una idea más concreta de cómo es.
- En los escenarios de uso falta un poco de especificidad respecto a cómo el usuario hace lo que dicen en el sitio. Ej: "entra al menú bla, clickea la opción X, eso lo lleva al listado de Z".
- La registración está fallando con un error de SMTP, impidiendo que creemos y activemos usuarios.
- Faltó un link que se vea no estando logueado pero que lleve a una página que requiera login, para probar que redirecciona al login y luego de vuelta a la página automáticamente si el usuario no estaba logueado.

### Otras observaciones:

Ninguna.


# Grupo 7: https://ingweb2021g7.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | Aprobada con un detalle a corregir   |                                       |
| 2       | No aprobada, correcciones pendientes |                                       |
| 3       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En los perfiles de usuarios se podría agregar un poco más de info que describa a la persona, para tener una idea más concreta de cómo es.
- Faltó un link que se vea no estando logueado pero que lleve a una página que requiera login, para probar que redirecciona al login y luego de vuelta a la página automáticamente si el usuario no estaba logueado.
- La registración no tiene activación por mail, ni login con cuentas de redes sociales. Cómo planean evitar la creación en masa de usuarios falsos? Algún mecanismo que prevenga eso deberían tener.
- El flujo de estados de usuarios seguro está muy incompleto: no se lo puede banear? no se lo puede eliminar? Si deciden agregar activación por mail, también faltaría.

### Otras observaciones:

Ninguna.
