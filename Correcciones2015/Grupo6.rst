Entrega 1
=========

* Durante la última corrección detectamos que faltaban los perfiles de usuario, pero asumimos parte de la responsabilidad por no haberlo marcado en las correcciones anteriores.

Funcionalidad en el sitio
=========================

* [sugerencia] Sería bueno que la vista de login tenga un link a registrarse, es práctica estandar porque suele ser útil.
* [corregir] El login dice "django admin" y "administración de django", cosa que puede re confundir y asustar a los usuarios.
* [corregir] La búsqueda no está funcionando? probé con varios textos que veía de publicaciones de la home misma, y no encuentra resultados.
* [corregir] Es posible votar múltiples veces a un mismo contenido. Debería limitarse a una vez por usuario, para evitar que una misma persona haga subir o bajar todo lo que quiera a una publicación.
* [corregir] No logré crear una comunidad, ya que dispara un error al intentar guarda, y no queda nada guardado.
* [corregir] La creación de contenido debería ser visible desde algún otro lugar más directo, tener que entrar a tu propio perfil para crear contenido es algo que la mayoría de los usuarios no va a darse cuenta que tiene que hacer. Podría estar en la home y también en la barra superior.
* [pregunta] De dónde sale el puntaje que se muestra para los usuarios?
* [corregir] Muchas acciones terminan llevando al usuario al admin de django. El admin no me parece algo que el usuario normal debería ver para el tipo de sitio que están armando. Sí tendría sentido para los administradores, que suelen manejarse con abms de cosas (por ejemplo, listas de usuarios baneados, etc). Pero para un usuario normal, no es lo adecuado, no deberia ver un abm de perfiles, o un abm de comunidades. Imaginen lo que ven en facebook, cómo se vería si fuese un "abm de grupos", etc?. En especial no está bueno cuando las acciones dejan al usuario en la url http://seia-jayus.herokuapp.com/admin/, que tiene varias cosas rotas y no pareciera ser algo que el usuario va a entender o usar.