# Grupo 1 (autos históricos):

### Correcciones pendientes:

- Entrega3: falta un campo "estado" donde poder implementar cosas como el baneo de eventos.
- Entrega4: hay una especie de límite de tickets que el usuario admin puede ver, no ve más de los 11 primeros por más que tiene más que eso (y en los eventos los organizadores pueden verlos).
- Entrega5: nos queda pendiente validar el código de la búsqueda de texto completo, nos tenían que mandar por mail qué mirar en el código y no recibimos nada aún
- Todas las entregas: si uno no está logueado el sitio se está refrescando y volviendo a la home cada X segundos, impidiendo hacer casi cualquier cosa.
- Entrega6: la data de la db no se guarda fuera del container de docker en el directorio pedido, por lo que no es persistente por fuera del container.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Muy pulido el sitio! :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.
- Al terminar de crear un evento, en vez de redireccionar a la home sería mejor quedar en el detalle del evento creado, no?
- No se puede filtrar por ubicación sin filtrar por fecha, y viceversa. Se nos ocurren casos donde uno quisiera poder hacer solo una (ej: "habrá algún evento cerca el finde largo?", sin tener que elegir una ciudad en particular)
- Los widgets de provincia y localidad no están ordenados alfabéticamente, lo que hace que sea re molesto buscar una opción, y el widget de provincia pareciera estar roto porque permite escribir pero no te busca, como el de localidad.
- Probablemente sea mejor ordenar los tickets de más nuevo a más viejo, y no al revés (como está), ya que normalmente uno quiere ver la data más reciente, y hoy te hace scrollear hasta el final para eso.



# Grupo 2 (alquiler inmuebles):

### Correcciones pendientes:

- Entrega2: la registración de nuevos usuarios con google no está funcionando: el sitio pide validar el mail pero nunca se envía ningún mail en ese caso (en la registración "normal" sí funciona).
- Entrega4: se ven las mismas reseñas en todos los perfiles!

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- La entrega 3 este año ya no pedía flujos de páginas :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.
- Confundió un poco el tema de que si no subíamos imágenes, se usen imágenes reales como default. Quizás convendría algo más neutro. Pero no es grave, y sirve para mostrar el sitio con contenido durante la presentación final.
- No sería muy correcto que al levantar el container (Entrega6) se haga un makemigrations. Sí el migrate, pero no el makemigrations, porque no debería estar creando código nuevo el container, simplemente debería correr lo que tiene la app.



# Grupo 3 (planificador viajes):

### Correcciones pendientes:

- Entrega3: el filtro de calificación muestra viajes con igual o menor calificación, lo que seguro está mal (si quiero ver viajes con 4 estrellas, mostrar viajes de 5 podría tener sentido, pero mostrar viajes de 1 seguro que no).
- Entrega6: la data de la db no se guarda fuera del container de docker en el directorio pedido, por lo que no es persistente por fuera del container.
- Entrega6: la web no funciona al correrla desde docker, tirando un error cuando intentamos entrar al login, lo que impide hacer cualquier otra cosa.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Re bien el flujo de estados, muy completo y bien pensado para el caso de ustedes.
- Bien el uso de formsets!! :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.
- Están super complicados con entregas 3, 4 y 5? No vemos nada funcionando en el sitio y ya se re pasaron las fechas.
- No sería muy correcto que al levantar el container (Entrega6) se haga un makemigrations. Sí el migrate, pero no el makemigrations, porque no debería estar creando código nuevo el container, simplemente debería correr lo que tiene la app.



# Grupo 4 (donar sangre):

### Correcciones pendientes:

- Entrega3: las imágenes de los posts no se están viendo nunca. No hay problema si se borran cuando el server se desactiva por falta de uso, pero en el momento que uno la carga y el server está aún vivo, debería andar.
 
### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Están bien claros los escenarios de uso.
- Ojo con usar el mail personal de Euge para mandar los mails del sitio. Para las entregas no hay drama, pero suele ser buena idea tener una cuenta específica para el sitio, por seguridad de tu cuenta personal. Si Google llega a decidir que lo que mandan desde el sitio es spam o algo similar, te podés quedar sin tu mail personal (que seguramente tenés asociado a mil cosas).
- Bien tenido en cuenta lo de agregar una opción para limpiar los filtros, ningún otro grupo lo tuvo en cuenta :)
- Estaría bueno que la home utilice algún mecanismo de cards como charlamos en clases.
- Al actualizar los litros de un post, tendría más sentido redireccionar al post mismo para ver los cambios aplicados en el post, no?
- No sería muy correcto que al levantar el container (Entrega6) se haga un makemigrations. Sí el migrate, pero no el makemigrations, porque no debería estar creando código nuevo el container, simplemente debería correr lo que tiene la app.
- Estaría bueno que al elegir la ciudad en el combo (dentro de la carga de posts), el marcador en el mapa se mueva a esa ciudad, no?


# Grupo 5 (perfiles futbolistas):

### Correcciones pendientes:

- Entrega4: no vimos ninguna opción para impedir recibir mensajes privados (era parte de lo pedido).
- Entrega6: el container de docker no levanta la web correctamente, por errores en la última linea del Dockerfile
- Entrega6: la data de la db no se guarda fuera del container de docker en el directorio pedido, por lo que no es persistente por fuera del container.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Suele ser buena idea un botón o link para "limpiar" los filtros.
- Estaría bueno mejorar la Home con lo charlado en clases, para que sea más útil. Y que no haya que pasar siempre por la home para ir al Feed, debería poder accederse de forma más directa siempre.
- No sería muy correcto que al levantar el container (Entrega6) se haga un makemigrations. Sí el migrate, pero no el makemigrations, porque no debería estar creando código nuevo el container, simplemente debería correr lo que tiene la app.
- En varios lugares (ej: perfiles) si datos no están cargados se ven textos que dicen "None". Sería mejor que digan algo más humano ("-", "sin datos", etc).
- Luego de cargar una publicación, sería útil que te redirija a la página de esa publicación. Que vuelva a la lista y tener que encontrarla a mano no es muy práctico.
- Seguramente sería útil tener una página donde ver la lista de seguidores y de personas a las que estoy siguiendo.
