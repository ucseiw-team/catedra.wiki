# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Global] La registración en el sitio sigue fallando con un error 500 impidiendo muchas de las correcciones! Esto es super urgente.
- [Global] El sitio está casi completamente vacío. Recuerden que tiene que haber data con sentido para que podamos usarlo y probar.
- [Entrega 2] El flujo de estados de usuarios está bastante incompleto. No se pueden eliminar usuarios? No se podrían banear o suspender de alguna forma también?
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio envía un mail de validación de cuenta, pero igual nos loguea sin haberla validado, lo que es muy inseguro. Por ejemplo, yo me podría registrar con el mail de otra persona y postear como si fuese esa persona sin ningún problema. Como mínimo debería validar el mail.
- [Entrega 3] Las imágenes se están borrando con cada reinicio del servidor, seguramente las están guardando en el servidor (que es efímero) y no en un storage persistente.
- [Entrega 4] No se está pudiendo cargar el pin de la posición de la escuela (para poder por ejemplo especificar posición precisa de escuelas que no tienen una dirección dentro de una ciudad, cuando están en la ruta, rurales, etc).
- [Entrega 4] No se está mostrando el mapa con la posición de la escuela en el detalle.
- [Entrega 4] El filtro de cercanía no está funcionando para escuelas donde no se especifique desde el admin sus coordenadas.
- [Entrega 4] No se pueden cargar fotos para el apartado de fotos del detalle.
- [Entrega 5] No se pueden rebuildear los indexes con la URL pedida: https://donde-estudiar.onrender.com/rebuild_index
- [Entrega 5] No se retorna el robots.txt en la URL que corresponde: https://donde-estudiar.onrender.com/robots.txt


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

- Ninguna!

### Comentarios:

- Sigue sondando medio raro que los admins tengan que aprobar todas las publicaciones, pero se los dejamos a su criterio (van a entrar todos los días muchas veces por día a aprobarlas? porque si no, entre que la gente postea y ve el post público, pasan muchas horas o incluso días, y seguro van a pensar que el sitio está roto, van a cargarlas muchas veces probando, etc).


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Global] El repo que nos dieron no tiene el código del sitio, que es necesario para validar que lo hayan hecho ustedes (historia de commits) y para chequear cómo hicieron algunas features (por ejemplo que la búsqueda de texto sea realmente con un motor de búsqueda de texto completo, y no solo SQL o filtros de strings en el frontend).
- [Entrega 5] No se retorna el robots.txt en la URL que corresponde: https://donde-estudiar.onrender.com/robots.txt
- [Entrega 5] No se encontró un mecanismo de búsqueda de texto completo, solo un campo de filtros de texto que no tenemos forma de validar porque no nos están permitiendo ver el código del sitio.

### Comentarios:

- Ninguno.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- [Entrega 3] Está roto postear feedback sin estar logueado (se limpia el form, pero no se guarda).
- [Entrega 4] Falta la feature de poder configurar si se admiten votos anónimos o no.

### Comentarios:

- Tuvimos que aprender un poco de Convex para validar que la búsqueda era de texto completo :)


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Entrega 3] La carga manual de correlativas falla con un error.
- [Entrega 3] La carga manual de la carrera no funciona, luego de cargar materias, la UI no nos deja guardarla de ninguna forma.
- [Entrega 3] No funciona la edición de materias y correlativas (dispara un error).
- [Entrega 3] Al entrar a secciones, no hay forma de volver a la home (aparte del botón "atrás" del navegador).
- [Entrega 4] La feature de compartir link para clonar carrera falla a la hora de importar la carrera, con un error que nos dice que "Error al cargar la carrera", "Error al importar carrera".
- [Entrega 5] No se pueden rebuildear los indexes con la URL pedida: https://ing-web-tp.vercel.app/rebuild_index (tira un 404)
- [Entrega 5] No se retorna el robots.txt en la URL que corresponde: https://ing-web-tp.vercel.app/robots.txt


# Grupo 7 (info parroquias)

### Correcciones pendientes:

- [Entrega 3] Los botones de edición y eliminación de actividades no están funcionando. No fueron pedidos, pero si están sería importante funcionen, si no por ahora sería mejor no mostrarlos.

### Comentarios:

- Vimos que tienen el envío de mails deshabilitado y nos avisaron por el grupo, revisamos las features relacionadas a eso en el código.


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Global] La registración no está funcionando (tira un error 500).
- [Global] Al loguearnos con el admin (el único usuario que estamos pudiendo usar), nos lleva directamente al admin de Django, por lo que tenemos que volver a entrar al sitio a mano.
- [Entrega 2] (corrección vieja que no podemos validar porque la registración está fallando) El sitio no requiere ningún tipo de validación a la hora de registrarse y loguearse (no valida mail ni autentica con redes sociales), lo que es muy inseguro. Por ejemplo, yo me podría crear infinitas cuentas. Como mínimo debería validar el mail.
- [Entrega 5] No se pueden rebuildear los indexes con la URL pedida: https://tp-ingweb-2025.onrender.com/rebuild_index (tira un 404)
- [Entrega 5] La URL del robots.txt falla con un error 500: https://tp-ingweb-2025.onrender.com/robots.txt
- [Entrega 5] La búsqueda de texto completo tiene que ser parte del sitio, no una url escondida que tengamos que adivinar.

### Comentarios:

- Espectacular cómo las features core del sitio están funcionando muy bien en cada entrega.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Global] Recuerden que el sitio se tiene que ver relativamente razonable. No les pedimos ser diseñadores y que se vea super bien, pero el estilo de la UI tiene que ser usable, no un html pelado sin estilos. El login y registro todavía están pelados.
- [Entrega 4] No hay nada que te alerte de que termina el tiempo del pomodoro, si no estás mirando la pantalla no te das cuenta y comienza el nuevo contador. Sería importante al menos un "ping" auditivo.
- [Entrega 5] No se retorna el robots.txt en la URL que corresponde: https://study-project-zcfo.onrender.com/robots.txt

### Comentarios:

- Cuando hacen la búsqueda de texto completo, no es tan buena idea luego hacer una query por ids a la db. Idealmente la búsqueda de texto ya les debería dar toda la data necesaria para mostrar los resultados (para eso se pueden agregar campos extras en el index).

# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Global] Quedó un poco molesto lo de tener que volver siempre al inicio y scrollear para encontrar el link para ir a la lista de comedores. Suena a que debería ser un link listado en las secciones de arriba, es lo principal del sitio, no?
- [Global] Nos dejaron de funcionar las credenciales de admin que nos habían dado, y las necesitamos para varias de las correcciones.
- [Entrega 4] Entrar a la sección de comedores favoritos hace crashear el sitio con un error 500.
- [Entrega 4] Es posible cargar necesidades para cualquier comedor, incluyendo los de los que no somos dueños.
- [Entrega 4] Al cargar una necesidad, hay un campo Tipo de Publicación que muestra opciones sin sentido.
- [Entrega 4] Entrar a la sección de mis donaciones hace crashear el sitio con un error 500.
- [Entrega 4] Al realizar la donación, no llega el mail con la notificación al dueño del comedor.
- [Entrega 5] No pudimos probar la búsqueda de texto completo porque la url https://comedorescomunitarios.onrender.com/rebuild_index/ requiere permisos de admin y los usuarios admins que nos habían dado ya no funcionan.

### Comentarios:

- Al cargar un comedor, en el campo "Tipo de comedor" sería bueno sugerir opciones, porque no queda tan claro qué hay que poner ahí.
- Lo de compartir el comedor es una pavada en código, pero muy útil. Bien detectada esa feature útil y rápida :)
- El modo oscuro parece que en Windows con Edge está medio roto (con Firefox en Linux anduvo bien).
