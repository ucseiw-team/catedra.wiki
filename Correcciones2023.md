# Grupo 1 (autos históricos):

### Correcciones pendientes:

- Entrega2: en el admin de usuarios no se ven los usuarios existentes, solo aparecen si creamos un usuario a mano desde el panel. Esto estaba reportado en la primer corrección y sigue pasando en la segunda corrección.
- Entrega3, modelo de datos: es importante agregar flechas en los modelos de datos para representar las relaciones entre tablas.
- Entrega3: no hay mecanismos de baneo y eliminación de eventos? (ej: contenido malicioso). Si los hay, faltarían estados, y seguramente también hace falta un campo "estado" para los eventos.
- Entrega3, web: el filtro por fechas tiene un problema, no incluye la fecha "hasta". Por ejemplo si hay un evento del 26/10 al 27/10 y uno busca desde el 25/10 al 27/10, el evento no figura en los resultados.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Muy pulido el sitio! :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.



# Grupo 2 (alquiler inmuebles):

### Correcciones pendientes:

- Entrega3, modelo de datos: en un modelo de datos las flechas se usan para las relaciones de campos entre tablas (claves foráneas, etc).
- Entrega3, modelo de datos: faltaría un campo donde llevar el estado de la publicación.
- Entrega3, flujo de estados: no tiene mucho sentido que al publicar las cosas ya queden publicadas, y luego si un moderador las entra a revisar, recién ahí se pasen a Pendiente de Revisión y se saquen de publicadas. O pasan a pendientes cuando se crean, y luego a publicadas cuando son aceptadas, o se publican directamente y no hay proceso de revisión. O pensaron otra cosa y no les entendimos bien lo que quieren hacer?
- Entrega3, web: el form dice "Banios" en lugar de "Baños". Si era tema de encodings y la solución fue escribirlo así... tabla.
- Entrega3, web: los mensajes de cantidades de baños dicen cosas como "2 baño" si hay más de uno, pueden arreglarlo con un if en el template.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- La entrega 3 este año ya no pedía flujos de páginas :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.



# Grupo 3 (planificador viajes):

### Correcciones pendientes:

- Entrega2: faltan un camino de datos incorrectos: form de registración.
- Entrega2: la web no envía mail de activación de cuenta, sino que activa al usuario inmediatamente. Esto es importante, porque permite impersonar a otros. Si quieren pueden dejar solo el login con google, aunque no estaría tan bueno, pero si está la registración con mail, el mail tiene que ser validado.
- Entrega2: solo se puede eliminar usuarios activos? Por ejemplo, un usuario bloqueado o suspendido no pueden ser eliminados?
- Entrega3, flujo de estados: probablemente los viajes en estado Activo Privado también tienen que poder eliminarse, no?
- Entrega3, modelo de datos: faltaría un campo donde llevar el estado del viaje.
- Entrega3, web: el filtro de días no abarca el máximo tipeado. Ej: si se buscan viajes de hasta 3 días, solo muestra resultados de viajes de 1 y 2 días, pero no de 3.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Re bien el flujo de estados, muy completo y bien pensado para el caso de ustedes.
- Bien el uso de formsets!! :)
- Suele ser buena idea un botón o link para "limpiar" los filtros.



# Grupo 4 (donar sangre):

### Correcciones pendientes:

- Entrega2: solo se puede eliminar usuarios activos? Por ejemplo, un usuario bloqueado o suspendido no pueden ser eliminados?
- Entrega3, modelo de datos: faltaría un campo donde llevar el estado de la publicación (para manejar el tema de suspensiones por ejemplo).
 
### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Están bien claros los escenarios de uso.
- Ojo con usar el mail personal de Euge para mandar los mails del sitio. Para las entregas no hay drama, pero suele ser buena idea tener una cuenta específica para el sitio, por seguridad de tu cuenta personal. Si Google llega a decidir que lo que mandan desde el sitio es spam o algo similar, te podés quedar sin tu mail personal (que seguramente tenés asociado a mil cosas).
- Bien tenido en cuenta lo de agregar una opción para limpiar los filtros, ningún otro grupo lo tuvo en cuenta :)



# Grupo 5 (perfiles futbolistas):

### Correcciones pendientes:

- Entrega3, flujo de estados: el flujo de datos de los perfiles no tiene mucho sentido, ya que tenga datos predeterminados o editados, su estado sería el mismo, es un perfil "activo".
- Entrega3: no hay mecanismos de baneo y eliminación de perfiles y posts? (ej: contenido malicioso). Si los hay, faltarían estados, y seguramente también hacen falta campos "estado" para ambos tipos de contenido.
- Entrega3, web: al cargar publicaciones se pide un campo "verificado", que no pareciera tener mucho sentido que el usuario lo especifique.

### Comentarios:

- Bien justificado y analizadas las alternativas y usuarios.
- Muy claros los escenarios de uso.
- Suele ser buena idea un botón o link para "limpiar" los filtros.
