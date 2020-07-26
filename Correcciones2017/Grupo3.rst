Entrega 1
---------

Estado: **aprobada**.

Corregir:

- Hay secciones dentro de análisis competitivo que parece que eran de justificación del proyecto, 
  como si hubiesen cortado de un lado y pegado en el otro.


Observaciones:

- La licencia elegida para el contenido de los usuarios es un poco extraña, porque es una licencia 
  de software, y el contenido de los usuarios van a ser recetas. No les convendría algo como alguna 
  Creative Commons?

  
Entrega 2
---------

Estado: **aprobada** pero con corrección pendiente.

Corregir:

- El mail de registración es un mail genérico en inglés que habla de "example.com". Debería ser un mail que se entienda que es del sitio de ustedes.


Entrega 3
---------

Estado: **no aprobada**, corregir para aprobar.

Corregir:

- El flujo de estado no es un flujo de estados válido. Mezcla páginas, que no son algo que vaya en flujo de estados. 
  Confunde estados con acciones (el estado "crea receta y pasos" no es un estado, eso es una acción que mueve a la receta entre 
  diferentes estados). Y usa usuarios como acciones ("moderador", "creador").
- El flujo de estados de recetas no refleja ningún tipo de moderación posible sobre el contenido.
- Faltan los flujos de páginas de las distintas interacciones con el contenido.
- No funciona la carga de recetas con más de un paso, disparando un error sobre un token de CSRF faltante.
- No se está pudiendo listar recetas pertenecientes a las categorías en la sección de categorías.
- Falta la funcionalidad de solicitar recetas que describieron en la Entrega 1.

Preguntas:

- Faltaría algún mecanismo de puntuación de las recetas, como charlamos en clases. No planean agregarlo? Si es así, deberían pensar en alguna feature 
  extra similar para que el sitio no sea solo posts y comentarios.
- Una receta no puede ser des-publicada?

Observaciones:

- Deberían borrar del repo todos los media cargados por ustedes en pruebas! No son parte del código del sitio, similar a lo que pasaba con la db. (Statics sí van en el repo)


Entrega 4
---------

Estado: **no aprobada**, temas a arreglar.


Corregir:

- No funciona la carga de recetas con más de un paso, disparando un error sobre un token de CSRF faltante.
- Al listar recetas de una categoría, no es posible acceder a las recetas que se muestran listadas.
- Al listar recetas de un usuario, no es posible acceder a las recetas que se muestran listadas.
- No existe ningún mecanismo de moderación. Los usuarios no pueden reportar o denunciar contenido, y el moderador no tiene forma de detectar contenido a moderar (listar 
  todo el contenido y esperar que el moderador tenga que leerlo todo, no es un mecanismo de moderación. Se debe mostrar algún panel de contenido denunciado, donde el moderador 
  pueda decidir qué hacer con cada elemento).
- Faltaría alguna feature extra aparte de solo crear recetas y comentarlas. La mayoría de los grupos tiene además alguna feature aparte, o si no compensan con un 
  esquema de puntuación y buen sistema de respuestas entre comentarios, o un foro. Si no agregan esas cosas, necesitan agregar alguna otra feature para que sea más que solo un blog.


Preguntas: 

- El status no suena a algo que el usuario deba elegir de un combo al crear la receta, no? Sospecho que la mayoría no va a saber la diferencia entre "pendiente" y "activa".
  Si fuese que una es pública y la otra no, por ejemplo, sería más entendible un checkbox de "publicar", o algo similar a eso.


Observaciones:

- En muchas partes el texto negro no se lee del todo con la imagen de fondo, ya que tiene bastante color negro.


Entrega 5
---------

Estado: **no entregada**.


Corregir:

- El server no está online (dispara un error 500), por lo que la entrega no pudo ser corregida.
