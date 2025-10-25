# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- [Entrega 4] El usuario escuela que nos pasaron no funciona, con lo que no pudimos re-corregir los demás items.
- [Entrega 4] No se está pudiendo cargar el pin de la posición de la escuela (para poder por ejemplo especificar posición precisa de escuelas que no tienen una dirección dentro de una ciudad, cuando están en la ruta, rurales, etc).
- [Entrega 4] El filtro de cercanía no está funcionando para escuelas donde no se especifique desde el admin sus coordenadas.
- [Entrega 4] No se pueden cargar fotos para el apartado de fotos del detalle.
- Entrega de promoción: corrección no pedida hasta ahora.


### Comentarios:

- Sería útil desde el panel de admin poder volver para atrás al sitio.
- Ojo que se les están acumulando muchas cosas pendientes de entregas bastante viejas. Todo tiene que estar resuelto para regularizar.


# Grupo 2 (eventos nocturnos)

### Correcciones pendientes:

- [Global] La registración con usuario dentro del sitio (no login por redes sociales) está fallando con un error 500.
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Quizás para filtrar eventos por fecha sea mejor un rango? Discutible.
- Ojo que vienen bastante atrasados con las entregas, todavía hay cosas importantes de las entregas 3 y 4 sin funcionar, que son las features principales del sitio.


# Grupo 3 (adopción animales)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Sigue sondando medio raro que los admins tengan que aprobar todas las publicaciones, pero se los dejamos a su criterio (van a entrar todos los días muchas veces por día a aprobarlas? porque si no, entre que la gente postea y ve el post público, pasan muchas horas o incluso días, y seguro van a pensar que el sitio está roto, van a cargarlas muchas veces probando, etc).


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- [Global] El repo que nos dieron no tiene el código del sitio, que es necesario para validar que lo hayan hecho ustedes (historia de commits) y para chequear cómo hicieron algunas features (por ejemplo que la búsqueda de texto sea realmente con un motor de búsqueda de texto completo, y no solo SQL o filtros de strings en el frontend).
- [Entrega 5] No tenemos forma de validar si la búsqueda es con un motor de búsqueda de texto completo porque no nos están permitiendo ver el código del sitio.
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Ninguno.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Tuvimos que aprender un poco de Convex para validar que la búsqueda era de texto completo :)
- En la versión mobile se rompió visualmente bastante la feature de entrar a ver un post y comentar, el form queda super chiquito a un costado y quedan escondidos los botones y el texto, etc.
- Por las dudas, ya no deja postear feedback anónimo, solo comentarios a feedback existente. Es intencional?


# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- [Entrega 4] Al entrar a un link de carrera compartida, nos muestra una carrera que no es la que compartimos. Compartí la carrera del usuario fisadev+10@gmail.com (que tiene varias materias de cosas medievales), y el link generado es `https://ing-web-tp.vercel.app/importar-carrera/b570a578-5e88-4eb5-8d40-f740addc47a6`, pero al entrar a ese link se ve una carrera con dos materias de ejemplo (Mat y Lengua). Si importo la carrera, se importan esas materias ficticias y no las del plan del usuario que compartió.
- [Entrega 5] No encontramos búsqueda de texto completo real dentro del sitio. Solo un filtro de strings en el frontend dentro de la sección de correlativas. La consigna de esta entrega es utilizar un motor de búsqueda de texto completo, que no es lo mismo (no es que los filtros en el front no sirvan, hay features donde es la herramienta ideal, pero piensen por ejemplo que con filtros en el frontend no se pueden resolver problemas como "buscar entre los tweets de twitter", o "buscar por texto entre todos los posts de reddit", etc. En esta entrega queremos evaluar que saben usar motores de full text search, por eso pedimos eso en la consigna, así que hacer filtros de strings en el front no es lo pedido).
- Entrega de promoción: Ninguna! Felicitaciones!!

# Grupo 7 (info parroquias)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: Ninguna! Felicitaciones!!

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
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Espectacular cómo las features core del sitio están funcionando muy bien en cada entrega.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- [Global] Recuerden que el sitio se tiene que ver relativamente razonable. No les pedimos ser diseñadores y que se vea super bien, pero el estilo de la UI tiene que ser usable, no un html pelado sin estilos. El login y registro todavía están pelados.
- [Entrega 4] No hay nada que te alerte de que termina el tiempo del pomodoro, si no estás mirando la pantalla no te das cuenta y comienza el nuevo contador. Sería importante al menos un "ping" auditivo.
- [Entrega 5] No se retorna el robots.txt en la URL que corresponde: https://study-project-zcfo.onrender.com/robots.txt
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Cuando hacen la búsqueda de texto completo, no es tan buena idea luego hacer una query por ids a la db. Idealmente la búsqueda de texto ya les debería dar toda la data necesaria para mostrar los resultados (para eso se pueden agregar campos extras en el index).

# Grupo 10 (comedores comunitarios)

### Correcciones pendientes:

- [Global] Quedó un poco molesto lo de tener que volver siempre al inicio y scrollear para encontrar el link para ir a la lista de comedores. Suena a que debería ser un link listado en las secciones de arriba, es lo principal del sitio, no?
- [Entrega 4] Entrar a la sección de comedores favoritos hace crashear el sitio con un error 500.
- [Entrega 4] Es posible cargar necesidades para cualquier comedor, incluyendo los de los que no somos dueños.
- [Entrega 4] Al cargar una necesidad, hay un campo Tipo de Publicación que muestra opciones sin sentido.
- [Entrega 4] Entrar a la sección de mis donaciones hace crashear el sitio con un error 500.
- [Entrega 4] Al realizar la donación, no llega el mail con la notificación al dueño del comedor.
- Entrega de promoción: corrección no pedida hasta ahora.

### Comentarios:

- Al cargar un comedor, en el campo "Tipo de comedor" sería bueno sugerir opciones, porque no queda tan claro qué hay que poner ahí.
- Lo de compartir el comedor es una pavada en código, pero muy útil. Bien detectada esa feature útil y rápida :)
- El modo oscuro parece que en Windows con Edge está medio roto (con Firefox en Linux anduvo bien).
