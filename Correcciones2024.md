# Grupo 1 (turnos pádel):

### Correcciones pendientes:

- ninguna! :)

### Comentarios:

- No es obligatorio, pero quizás sería importante sumar el escenario de uso principal desde el punto de vista del manager de un complejo: aceptar los turnos. Para tener eso siempre en cuenta a la hora de pensar las features.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Por las dudas, le cambiamos la contraseña al usuario admin que nos pasaron para usar una más fácil de tipear :)
- Quizás estaría bueno poder cargar todos los datos del complejo en la creación misma, no tener que esperar a editarlo después. Discutible.
- En general parece un poco complicada la UI para permitir que gente se una a nuestros turnos, y enterarse de qué fue el resultado. Probablemente se pueda simplificar bastante si le dan unas vueltas de rosca más. Lo mismo para el tema de los horarios disponibles de los complejos.
- Entrega de promoción aprobada!


# Grupo 2 (prode fútbol):

### Correcciones pendientes:

- ninguna! :)

### Comentarios:

- Por lo general no les pedimos perfiles de usuarios de ejemplo de los roles de administradores del sitio, ya que asumimos que serían ustedes y ustedes ya se auto-conocen, pero cero drama con que hayan agregado uno! :)
- En los escenarios de uso traten de ser más concretos con la necesidad y los pasos para resolverla. Un buen ejemplo si quieren espiar, son los del grupo 3. Fíjense que los pasos son cosas como "hace click en tal sección", "crea una nueva publicación", etc, y no cosas más generales como "realiza un análisis mirando tales contenidos". No hace falta que modifiquen los que ya tienen, pero pueden tener esto en cuenta para el que faltaría agregar.
- En la entrega 2, el flujo de páginas era solo de la registración y activación de usuarios, nos centramos solo en eso, no miramos el resto.
- Bien ahí con lo del link para unirse a los grupos :)
- Entrega de promoción aprobada!


# Grupo 3 (grupos edificios):

### Correcciones pendientes:

- Entregas de regularización: ninguna! :)
- Entrega de promoción: el Dockerfile está escondido en un subdirectorio, por lo que no corren los comandos que la consigna pide en la raíz del repo (inicialmente figuraba como no entregada por esto, hoy lo vi de casualidad!). Y la db no se está guardando en el volumen persistente que pedía la consigna, sino que es efímera por guardarse dentro de otro directorio del container.

### Comentarios:

- La descripción de los eventos no se ve en ninguna parte, convendría que no lo pidan, o que si lo piden lo muestren. Lo dejamos como comentario y no corrección pendiente porque no hace falta para aprobar la entrega.
- La url de rebuild_index no está donde se pedía en la consigna de la entrega 5, tuvimos que buscarla a mano en el código ( `DOMINIO_DEL_SITIO.com/rebuild_index` vs  `DOMINIO_DEL_SITIO.com/comunicaciones/rebuild_index`).
- Ojo que si uno se loguea con el usuario admin del sitio, los servicios no se muestran. Aviso por si en vivo les piden ver algo y están logueados con ese usuario.


# Grupo 4 (descuentos):

### Correcciones pendientes:

- ninguna! :)

### Comentarios:

- La suspensión automática está un poco agresiva quizás, con poquitos votos en contra ya se suspende y desaparece el post.
- Entrega de promoción aprobada! Gracias por el extra de agregar fixtures :)
