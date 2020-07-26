Entrega 1
---------

Estado: **aprobada**

Entrega 2
---------

Estado: **aprobada**

Observaciones:

- Falta implementar validación de correo en el registro
- En el registro, no marcamos el check de términos y condiciones y registra de todas formas
- Una vez registrado no muestra un mesaje de como seguir (queda en login)
- DFE usuarios: no hay baneos? no hay pendientes de activar?
- Si uno intenta ver una página que requiere estar logueado, te lleva al login, pero luego del login no vuelve a la página que uno estaba viendo.
- Faltaría el link a la administración de usuarios.

Entrega 3
---------

Estado: **no aprobada**

Observaciones:

- DFE contenido: No se puede volver de baja a activo (si se vence, cómo republico?, no hay borrador).
- Pasada a no aprobada porque ya no se está pudiendo eliminar ni listar correctamente el contenido principal del sitio.

Entrega 4
---------

Estado: **no aprobada**

Observaciones:

- Cuando se carga un nuevo animal en el mapa, a partir de ese momento **todos** los marcadores del mapa muestran ese mismo animal.
- El detalle de publicaciones está roto, al entrar a ver el detalle de una publicación se ve `esto <https://i.imgur.com/P455j3t.png>`_. No solo está roto en estilos, sino que además no lleva al detalle de la publicación elegida, sino a una lista fija de todas las publicaciones, sin filtros ni nada.
- No existe funcionalidad para comentar y denunciar las publicaciones de animales.
- La votación de posts de animales no está funcionando.
- No existe funcionalidad para avisar que un animal perdido fue encontrado.
- La sección de perfil (ícono de la izquierda) no funciona, tirando errores de que falta un objeto profile. Están usando profiles? eso es algo que hace rato que no se hace más. Si necesitan agregar campos a los usuarios, es mucho más simple heredar la clase User y agregar lo que necesiten, y después setear las settings para que esa nueva clase User sea la que django use para autenticación. Está en la doc oficial.
- La sección de chats también está bastante rota. Al entrar con el usuario fisadev se ve una lista de chats que no son de ese usuario (usuario nuevo, no hay forma de que haya chateado antes), con "rulo" y "sangrero". Al hacer click en algunos de esos chats y volver a atrás, aparecieron más items todavía con esos nombres. Los chats que intentamos enviar tampoco llegaron al otro usuario.
- Hay errores de encoding en varios lugares (ej: tooltip del link para ver publicación).

Entrega 5
---------

Estado:

Observaciones:

Entrega 6 (promoción)
---------------------

Estado:

Observaciones:

Feedback final
--------------

