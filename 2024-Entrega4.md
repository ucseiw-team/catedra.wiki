# Entrega 4

## Gestión de contenido

El proyecto debe estar deployado y disponer de la funcionalidad acordada con cada grupo (detalle más abajo, incluyendo lo de las entregas anteriores también). Además se debe cargar contenido de ejemplo en el sitio, para que al ingresar se puedan ver datos y no se encuentre vacío.

No es necesario que la estética del sitio esté muy desarrollada, pero sí que sea usable por un usuario final, y que los mecanismos de UI elegidos tengan sentido para el tipo de aplicación (ej: no sería aceptable mostrar tweets como una tabla de sistema de gestión). Y toda la funcionalidad debe ser accesible sin necesidad de conocimientos técnicos (por ejemplo: no se puede tener que adivinar la url de nada, sino poder acceder a todo mediante links o botones, etc).

**El sitio debe verse razonablemente bien, no como una maqueta.** No pedimos un diseño profesional, pero sí que los elementos estén ubicados de forma usable, con estilos gráficos para que cada elemento refleje el tipo de funcionalidad que cumple (menues, tabs, barras superiores, etc). Se pueden utilizar frameworks como Bootstrap para facilitar este trabajo.

## Detalle de funcionalidad pedida a cada grupo:

### Grupo 1

- Poder cargar los días de la semana y rangos de horarios en los que el complejo tiene canchas disponibles.
- Poder reservar o unirse un turno para jugar en una cancha viendo los turnos actuales en un calendario o lista (empiecen con lista! después ven si llegan a calendario).
- Si el turno es una reserva nueva, que el complejo pueda aceptar o rechazar el turno. Incluir notificación por mail.
- Si es unirse a un turno existente, que el propietario del turno pueda aceptar o rechazar la solicitud. Incluir notificación por mail.

### Grupo 2

- Poder armar un grupo para competir entre amigos. Que se pueda compartir el link y los amigos se puedan unir al grupo con el link.
- Mostrar ranking de usuarios, tanto el global como interno del grupo de amigos.
- Una sección simple de estadísticas, donde se pueda ver el porcentaje de predicciones actuales para cada partido pendiente de jugarse (ej: % que dijo "gana A" vs "gana B" vs "empate").

### Grupo 3

- Permitir discusiones dentro de los posts del edificio, donde los usuarios puedan opinar, comentar y responderse.
- Poder cargar eventos (reuniones de consorcio, mantenimientos de ascensor, etc), que se vean en un calendario y se pueda notificar a usuarios por mail.
- Poder cargar servicios para que los usuarios los vean en una lista, con filtros, y puedan entrar al detalle.

### Grupo 4

- Completar funcionalidad de validar descuentos: luego de cierto numero de validaciones, un descuento se vuelve verificado, y ante un cierto umbral negativo, es eliminado. (Hasta ahora es un simple contador sin consecuencia)
- Poder suscribirse a los descuentos de una categoría específica, y cuando se verifiquen descuentos de la misma (no basta con que se suban), será notificado.
- Poder guardar descuentos y verlos en una sección “Guardados”.
- Poder ver los descuentos que publicamos en una sección “Mis publicaciones”

