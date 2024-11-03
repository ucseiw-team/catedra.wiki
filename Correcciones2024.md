# Grupo 1 (turnos pádel):

### Correcciones pendientes:

- [general] Está fallando la registración, no registra al usuario ni manda el mail, vuelve al form pero sin ningún mensaje de por qué.
- [entrega 2] El flujo de páginas de registración no está mostrando los pasos de validación del mail que existen en el sitio. (esta corrección ya estaba en el primer feedback y en el segundo feedback)
- [entrega 3] Al crear el club sería importante avisarle al usuario que queda pendiente de validar, si no parece que no funcionó porque no se lo ve creado. El usuario no va a poder adivinar que hay un proceso de validación y por eso no figura públicamente. (el mensaje actual solo le dice que fue creado)

### Comentarios:

- No es obligatorio, pero quizás sería importante sumar el escenario de uso principal desde el punto de vista del manager de un complejo: aceptar los turnos. Para tener eso siempre en cuenta a la hora de pensar las features.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Por las dudas, le cambiamos la contraseña al usuario admin que nos pasaron para usar una más fácil de tipear :)
- Quizás estaría bueno poder cargar todos los datos del complejo en la creación misma, no tener que esperar a editarlo después. Discutible.
- En general parece un poco complicada la UI para permitir que gente se una a nuestros turnos, y enterarse de qué fue el resultado. Probablemente se pueda simplificar bastante si le dan unas vueltas de rosca más. Lo mismo para el tema de los horarios disponibles de los complejos.
- Entrega de promoción aprobada!


# Grupo 2 (prode fútbol):

### Correcciones pendientes:

- [general, super urgente] No podemos loguearnos con ningún usuario al sitio (error 500), ni tampoco podemos registrarnos con usuarios nuevos (error 500), por lo que no pudimos chequear las correcciones y re-correcciones de las entregas 2 y 5.
- [entrega 2] Cuando una página requiere login y no estamos logueados, luego de llevarnos al login siempre nos lleva a la misma página de jugar, y no a la que quisimos entrar. Usen el decorador `@login_required`, que hace esto solo y bien, no hardcodeen una url como destino de post login.
- [entrega 5] No se pudo probar por falla de login y registración.

### Comentarios:

- Por lo general no les pedimos perfiles de usuarios de ejemplo de los roles de administradores del sitio, ya que asumimos que serían ustedes y ustedes ya se auto-conocen, pero cero drama con que hayan agregado uno! :)
- En los escenarios de uso traten de ser más concretos con la necesidad y los pasos para resolverla. Un buen ejemplo si quieren espiar, son los del grupo 3. Fíjense que los pasos son cosas como "hace click en tal sección", "crea una nueva publicación", etc, y no cosas más generales como "realiza un análisis mirando tales contenidos". No hace falta que modifiquen los que ya tienen, pero pueden tener esto en cuenta para el que faltaría agregar.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Bien ahí con lo del link para unirse a los grupos :)
- Entrega de promoción aprobada!


# Grupo 3 (grupos edificios):

### Correcciones pendientes:

- [general] Para dejar el sitio listo, hay que sacar esas secciones fake que no tienen nada relacionado al sitio que están haciendo (Invoices, etc).
- [entrega 2] El sitio no tiene una sección que podamos intentar abrir sin estar logueados y nos redirija al login automáticamente, luego volviendo automáticamente al terminar de loguearnos. El login siempre lleva a la misma url. Entonces por ejemplo si tenemos un bookmark de la sección de servicios, al intentar entrar nos pide login y después nos lleva a otro lado (dashboard general). El login te debería llevar luego a la página que quisiste entrar inicialmente. Si se les complica demasiado por cómo está pensado el frontend, avisen y lo charlamos.
- [entrega 4] Hasta donde vemos, parece que solo los administradores globales del sitio pueden cargar los servicios de cada edificio. Eso es algo que debería poder hacer el encargado del edificio desde la web misma, sin tener que ser staff del sitio (se puede usar el admin de django pero no debería ver todo lo demás ni requerir el permiso de staff, y si no se puede hacer un abm de servicios directamente para el encargado del edificio).
- [entrega 5] El sitio no tiene un `DOMINIO_DEL_SITIO.com/robots.txt`. Encontramos que hay uno armado para el backend, pero las arañas de los buscadores no van a conocer la url interna del sitio de admin, sino que van a pegarle al dominio principal del sitio.
- [entrega 5] El robots.txt del dominio interno apunta a un sitemap que no existe (lo más simple sería sacar esa linea).

### Comentarios:

- La descripción de los eventos no se ve en ninguna parte, convendría que no lo pidan, o que si lo piden lo muestren. Lo dejamos como comentario y no corrección pendiente porque no hace falta para aprobar la entrega.
- La url de rebuild_index no está donde se pedía en la consigna de la entrega 5, tuvimos que buscarla a mano en el código ( `DOMINIO_DEL_SITIO.com/rebuild_index` vs  `DOMINIO_DEL_SITIO.com/comunicaciones/rebuild_index`).


# Grupo 4 (descuentos):

### Correcciones pendientes:

- [entrega 3] Los descuentos en estado publicado no pueden ser eliminados en algún caso sin pasar por suspensión o revisión? Ej: alguien lo carga y sin querer incluye data privada y lo quiere borrar. (flujo de estados)

### Comentarios:

- La suspensión automática está un poco agresiva quizás, con poquitos votos en contra ya se suspende y desaparece el post.
- Entrega de promoción aprobada! Gracias por el extra de agregar fixtures :)
