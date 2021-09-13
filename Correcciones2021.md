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

**Proyecto cancelado**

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
| 1       | No aprobada, correcciones pendientes | Aprobada pero corrección pendiente *  |
| 2       | No aprobada, correcciones pendientes | Aprobada pero corrección pendiente    |
| 3       | No aprobada, correcciones pendientes |                                       |
| 4       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- Si intentamos loguearnos sin confirmar la cuenta o con datos erroneos, no deja entrar pero no muestra ningún mensaje.
- Los perfiles de usuario no son perfiles de usuarios como vimos en clases.
- En el flujo de estado de usuarios, faltaría el estado eliminado (que técnicamente es un cambio de estado en la db, porque antes antes había un dato y ahora ya no).
- En el flujo de estado de usuarios, no se puede desbanear a un usuario.
- No es posible unirse a un grupo, al entrar al link no hace nada y el usuario nunca aparece en la lista del evento (quizás lo rompieron? porque en la demo lo habían hecho)
- Al cargar un evento se permiten elegir estados que no debería poder ver el usuario.
- Al cargar un evento no se valida que la fecha de cierre sea posterior a la de inicio.
- Al intentar ingresar a un evento con un link, el sitio crashea con un error.
- No están entregados los modelos y flujos del contenido en la wiki.

### Otras observaciones:

- 👍🏻  (no sabía que se podía hacer esto!)
- La validación de usuario logeado muestra un "alert" de JS en lugar de redirigir a la pantalla correspondiente, es poco amigable para el usuario.
- Mejora: no está bueno que muestren a todos los usuarios opciones en el menú que solo están habilitadas para usuarios de tipo "administrador".
- El segundo diagrama que se pide, el de página, lo hacemos con recángulos y no con elipses. Estaría bueno que respeten el mismo formato para evitar confusiones.


# Grupo 4: https://rafaelacolabora.azurewebsites.net/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes | Aprobada                              |
| 2       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 3       | No aprobada (no entregada)           |                                       |
| 4       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- Faltó un link que se vea no estando logueado pero que lleve a una página que requiera login, para probar que redirecciona al login y luego de vuelta a la página automáticamente si el usuario no estaba logueado.
- El flujo de páginas y estados de la wiki no es el mismo que está implementado en el sitio.

### Otras observaciones:

- Es realmente necesario pedir el cuil en la registración?
- Si la contraseña tiene requerimientos de caracteres a incluir, sería bueno clarificar al usuario como debe ser la contraseña desde la primera instancia, no dejar que vaya probando y fallando y recién ahí decirle qué requiere.


# Grupo 5: https://canjea.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, correcciones pendientes | Aprobada pero detalle a corregir      |
| 2       | No aprobada, correcciones pendientes | Aprobada pero correcciones pendientes |
| 3       | No aprobada, correcciones pendientes |                                       |
| 4       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En los perfiles de usuarios faltaría especificar el dispositivo desde el que accede.
- En el flujo de páginas de la entrega 2, faltan acciones como por ejemplo lo que sucede si el usuario se intenta loguear o registrar con datos incorrectos.
- Cuando se intenta ingresar sin validar la cuenta da un error de credenciales (lo mismo que si se ingresan datos incorrectos) que está en inglés y con un formato difícil de ver (texto negro sobre fondo oscuro).
- Faltaría algún mecanismo para filtrar artículos.
- Las imágenes con diferentes tamaños no deberían romper la página de detalle.
- Los campos en el formulario de carga aparecen en inglés mientras el resto del sitio es en español.
- No están entregados los modelos y flujos del contenido en la wiki.

### Otras observaciones:

- Ojo con las desventajas que listan de truequeweb.com, no vaya a ser que caigan en la misma :)


# Grupo 6: https://sacatuturno.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | No aprobada, detalles a corregir     | Aprobada con detalle a corregir       |
| 2       | No aprobada, correcciones pendientes | Aprobada pero correcciones pendientes |
| 3       | No aprobada, correcciones pendientes |                                       |
| 4       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En los perfiles de usuarios habría que agregar dispositivo desde el que accede, y conocimientos técnicos/de informática.
- El enlace "Registrate" desde el formulario de login está roto.
- Si intentamos ingresar sin confirmar la cuenta, no nos deja entrar pero no muestra ningún mensaje.
- Dar feedback al usuario de los errores en el formulario de registración (si hay un error en el correo por ejemplo, no se informa).
- El sitio no tiene una home page útil.
- No es posible editar el servicio ofrecido una vez creado.
- No es posible entrar a ver el detalle de un servicio que aparece en el listado.
- No hay filtros más allá de las categorías (ej: fechas, lugar, etc).
- No están entregados los modelos y flujos del contenido en la wiki.


### Otras observaciones:

Ninguna.


# Grupo 7: https://ingweb2021g7.herokuapp.com/

| Entrega | Estado en la primer fecha            | Estado en la segunda fecha            |
|---------|--------------------------------------|---------------------------------------|
| 0       | Aprobada                             | -                                     |
| 1       | Aprobada con un detalle a corregir   | Aprobada con detalle a corregir       |
| 2       | No aprobada, correcciones pendientes | No aprobada, correcciones pendientes  |
| 3       | No aprobada, correcciones pendientes |                                       |
| 4       | *En desarrollo*                      |                                       |

### Correcciones pendientes:

- En los perfiles de usuarios habría que agregar dispositivo desde el que accede, y conocimientos técnicos/de informática. Y en el último perfil faltaría la edada.
- No es posible crear publicaciones desde la UI (al clickear en guardar, se refresca la página y no se ve nada y tampoco se muestra un error).
- Si creamos publicaciones desde el admin, el sitio se rompe completamente (errores de React y se ve una página en blanco).
- El flujo de estados de usuarios seguro está muy incompleto: no se lo puede banear? no se lo puede eliminar? Si deciden agregar activación por mail, también faltaría.
- El sitio no funciona en Firefox (también queda en blanco).
- Al no haber publicaciones cargadas y no poder cargar nuevas, no podemos corregir nada de la entrega 3.
- No están entregados los modelos y flujos del contenido en la wiki.

### Otras observaciones:

- Muy bueno que incorporaron chequeo del dominio del mail.
