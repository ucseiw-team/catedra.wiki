Entrega 1
=========

* [sugerencia] A los perfiles de usuarios les faltaría tener la relación del usuario con el sitio, para estar perfectos.

Funcionalidad en el sitio
=========================

* [corregir] Fíjense que al intentar entrar a secciones que requieren login, sin estar logueado, el sitio dispara un error en lugar de redirigir al login. Ejemplo: http://escritoreslatinos.apphb.com/Publicaciones. Si bien esto pueden tenerlo habilitado para ir viendo con mayor rapidez los problemas que ocurren, en la presentación deberían mostrar la vista por defecto que ofrece .NET.
* [corregir] La búsqueda solo obtiene los resultados que machean como publicaciones (no busca por comentarios ni por capítulos).
* [corregir] Hay páginas (contacto y nosotros) que muestran información incorrecta o no tienen contenido.
* [corregir] Hay opciones en el menú que no realizan ninguna acción y parecieran estar sobrando (another action, etc.).
* [corregir] La registración debería incluir un proceso de activación mediante el correo electrónico.
* [corregir] La edición de publicaciones muestra un campo Id_Estado y el combo presenta un único valor. El label debería ser más amigable, y el combo debe poder seleccionar realmente el estado. En caso de que no se pueda editar el estado de esta forma y solo pueda borrarla desde el botón en la página anterior, sacarlo (respetar flujo de estados definido).
* [corregir] La aplicación revienta cuando quiero cargar un usuario con datos duplicados (email o nombre de usuario).

* [sugerencia] Al denunciar, no redirigir siempre a la home, sino a la url donde estabas. Mostrar un mensaje indicando que es lo que va a pasar.
* [sugerencia] Mostrar códigos de comentarios o publicaciones no aporta demasiado (podrían mantenerlo como algo interno y no mostrarlo).
* [sugerencia] La aplicación está quedando muy buena!. Ajustando el contenido que se carga (no es lo mismo ver "prueba", "shjksljklsjlsjls", etc. que publicaciones con sentido) y algunos detalles visuales (colocar textarea o inputs dependiendo el largo de los campos, sacar Col Aux en home, etc., sumando estilos de Bootstrap en algunas cosas que faltan) cuando la presenten va a dar un mejor aspecto.
 
* [pregunta] A qué categoría van las publicaciones? quién lo decide?
