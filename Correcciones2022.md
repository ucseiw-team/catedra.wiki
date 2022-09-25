# Grupo 1: (artesanos) https://rafaela-emprende.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 realizada, pendiente de corregir por los profes

### Correcciones pendientes:

-

### Comentarios:

- 50 años? No parece! :D
- Traten de mantener todo en un solo idioma.
- ¡Muy bueno el mail de validación!

# Grupo 2: (lavaderos) https://lavaderos-online.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 realizada, pendiente de corregir por los profes

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )

### Comentarios:

- Muy bien pensado el cambio de idea respecto a turnos y demás.
- Es super discutible lo de que los usuarios no van a poder hacer nada que sea inapropiado. Por ejemplo: si me creo un usuario para todo el tiempo molestar a los lavaderos reservándoles el lugar para lavado inmediato y no voy? O si me creo un lavadero falso solamente para hacer mala publicidad de uno real? Suena a que realmente sí es necesario un estado de baneo. No subestimen la capacidad de la gente para hacer daño :)

# Grupo 3: (aprender inglés) https://englishwebsitegroup3.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 realizada, falta un detalle para estar aprobada
- Entrega 2 realizada, correcciones pendientes (extensión hasta el 30/9)
- Entrega 3 realizada, pendiente de corregir por los profes

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )
- Les faltó todavía una alternativa offline.
- Tienen algún problema en el admin, donde figuran dos secciones de Users. En una están realmente los usuarios, y la otra está vacía.
- La falta de un template base que unifique un poco el estilo del sitio se está haciendo un problema. Mucas páginas no permiten volver fácil a la home, o quedan en "dead ends" donde no se puede hacer nada (ej: después de la registración). Van a tener que organizar un poco este tema.
- En la entrega 2 mezclaron los nombres de los diagramas con sus títulos intercambiados.
- En el flujo de estado de usuarios mezclaron cosas que no son estados del usuario en la db. Login y logout no son estados que tengamos que trackear en la db y modifiquen lo que el usuario tiene permisos para hacer, ver, etc. Sí faltaría un estado de pendiente de activación, ya que la cuenta hasta no ser activada no permite hacer nada.
- En el flujo de páginas de registración no se abarca la parte que se hace por mail, y faltan muchos de los caminos "no felices" (cuando hay datos incorrectos, cuando se vuelve para atrás, etc).

### Comentarios:

- Les damos una extensión para corregir las cosas pendientes de la Entrega 2.
- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Ningún usuario va a acceder desde el celular? Por ejemplo, la gente que tiene horas de viaje al trabajo, no podría aprovecharlas para practicar inglés con el celu durante el viaje?

# Grupo 4: (e-sports) https://torneosgod.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 realizada, correcciones pendientes (extensión hasta el 30/9)
- Entrega 3 no realizada

### Correcciones pendientes:

- En la registración no hay ningún tipo de validación del mail o de la cuenta usando redes sociales, lo que es muy peligroso. Deberían aunque sea validar el mail. Además así lo plantearon en el flujo de estados de usuarios y en el flujo de páginas de registración (que están correctos).
- El flujo de páginas de registración habla de varias cosas que no existen en el sitio (como recuperar contraseña, y cambiar contraseña).
- No fue presentada la Entrega 3 en la wiki, el server, y tampoco en clases.

### Comentarios:

- Les damos una extensión para corregir las cosas pendientes de la Entrega 2.
- Traten de hacer la Entrega 3 y presentarla cuanto antes, vienen muy atrasados y ya arriesgándose mucho a no llegar y recursar la materia.
- No se presentaron a la clase donde se exponía la Entrega 3 (avisamos por mail e indicamos que si no podían, tenían que avisar y justificarlo). Van a tener que realizar esa misma exposición como recuperatorio entonces para la fecha donde se expone la Entrega 4. No falten, porque les quedaría sin aprobar y ya pasado el recuperatorio.

# Grupo 5: (música) https://ingweb2022-audio-social.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 aprobada
- Entrega 3 parcialmente no entregada (faltó presentación en clases), pendiente de corregir por los profes

### Correcciones pendientes:

- No funciona más el usuario administrador que nos habían creado. Lo necesitamos para las correcciones.

### Comentarios:

- Ranking 1 al grupo de Trabajos Finales: https://i.imgur.com/y7bcWh6.png
- No se presentaron a la clase donde se exponía la Entrega 3 (avisamos por mail e indicamos que si no podían, tenían que avisar y justificarlo). Van a tener que realizar esa misma exposición como recuperatorio entonces para la fecha donde se expone la Entrega 4. No falten, porque les quedaría sin aprobar y ya pasado el recuperatorio.
- Los usuarios músicos dedicados a compartir música, no son lo suficientemente diferentes a los usuarios principalmente consumidores de música? Más allá de que quizás tengan los mismos permisos y demás, su estilo de uso puede ser lo suficientemente diferente como para diferenciarlos y pensar en la experiencia de ambos.

# Grupo 6: (barrios) https://noti-barrios.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 aprobada
- Entrega 2 realizada, correcciones pendientes (extensión hasta el 30/9)
- Entrega 3 realizada, pendiente de corregir por los profes

### Correcciones pendientes:

- (detalle) Falta una ventaja de la alternativa offline de boca a boca. No es grave, solo se los pedimos para mantener el mismo criterio con todos :)
- Se está haciendo validación del mail, pero están permitiendo que el usuario se loguee sin antes haber validado el mail.

### Comentarios:

- Les damos una extensión para corregir el tema pendientes de la Entrega 2.

# Grupo 7: (carpooling) https://viajando-ando-heroku.herokuapp.com/

- Entrega 0 aprobada
- Entrega 1 realizada, con correcciones pendientes (extensión hasta el 30/9)
- Entrega 2 aprobada
- Entrega 3 realizada, pendiente de corregir por los profes

### Correcciones pendientes:

- Recuerden hacer lo de que no esté la data de la cuenta de mail en el settings, que comentamos en clases (el detalle de cómo está en un mail viejo del grupo: https://groups.google.com/g/ucse-seia/c/papWoSUFhkc/m/UG_MmISMAgAJ )
- Siguen faltando alternativas offline, y estamos seguros de que hay! Piensen de qué otras formas la gente resuelve esta misma necesidad. Ej: alumnos que se organizan de palabra, remiseros que podés contratar por teléfono, etc.

### Comentarios:

- Les damos una extensión para corregir el tema pendientes de la Entrega 1.
- En los escenarios de uso todavía la cosa está muy genérica, lo que no los ayuda a ustedes mismos al no quedar claro bien cómo van a resolver las necesidades de los usuarios. Sería importante si pueden, que lo acomoden para que sea más específico.
- Se puede crear más de un usuario con el mismo mail, eso puede ser peligroso (fácil de abusar, y fácil de que aparezcan bugs relacionados a cosas como envío de mails con notificaciones, respuestas, etc).
