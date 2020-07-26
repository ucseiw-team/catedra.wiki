Funcionalidad en el sitio
=========================

* [corregir] Sin estar logeado se muestra el input para comentar sobre un tema. Al intentar hacerlo se muestra un alert de JS notificando que hubo un error.
* [corregir] La carga de temas revienta si no completo todos los campos y cuando redirige a MisTemas no se muestra el nuevo registro.

* [sugerencia] Cuando un usuario se registra podrían enviarlo a una pantalla o mostrar un mensaje notificándolo que debe activar su cuenta mediante correo electrónico.
* [sugerencia] En el proceso de validación de una nueva cuenta se suele generar un código aleatorio que no sea tan fácil de asimilar para los usuarios. Si pasan un id solamente (como está ahora), me registro una vez, tomo el id que están pasando y armo un robot que cree 1000 usuarios y los activo haciendo un POST del formulario y luego un get a la acción con id + nro_cuenta_creada. Se entiende?.
* [sugerencia] Los resultados de búsqueda se muestran en un espacio muy reducido.
