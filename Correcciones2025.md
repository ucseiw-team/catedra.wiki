# Grupo 1 (escuelas secundarias)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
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
- Entrega de promoción: falla el build de la imagen de docker con el siguiente error:

```
 => ERROR [5/7] COPY .env .                        0.0s
------
 > [5/7] COPY .env .:
------

 2 warnings found (use docker --debug to expand):
 - LegacyKeyValueFormat: "ENV key=value" should be used instead of legacy "ENV key value" format (line 15)
 - LegacyKeyValueFormat: "ENV key=value" should be used instead of legacy "ENV key value" format (line 16)
dockerfile:9
--------------------
   7 |
   8 |
   9 | >>> COPY .env .
  10 |
  11 |     COPY TP_Adopciones ./TP_Adopciones
--------------------
ERROR: failed to build: failed to solve: failed to compute cache key: failed to calculate checksum of ref 3014833a-4338-45e4-acfa-e714025a6f9f::zpmaqg2a17zpalwwje56xihp2: "/.env": not found
```

### Comentarios:

- Sigue sondando medio raro que los admins tengan que aprobar todas las publicaciones, pero se los dejamos a su criterio (van a entrar todos los días muchas veces por día a aprobarlas? porque si no, entre que la gente postea y ve el post público, pasan muchas horas o incluso días, y seguro van a pensar que el sitio está roto, van a cargarlas muchas veces probando, etc).


# Grupo 4 (acompañantes de viaje)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: Ninguna! Felicitaciones!!

### Comentarios:

- Ninguno.


# Grupo 5 (feedback negocios)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: la compilación de la imagen funciona y la creación del contenedor también, pero correr el contenedor falla con el siguiente error:

```
Prisma schema loaded from schema.prisma
Datasource "db": SQLite database "database.db" at "file:../data/database.db"

Error: Schema engine error:
SQLite database error
unable to open database file: ../data/database.db
```

### Comentarios:

- Tuvimos que aprender un poco de Convex para validar que la búsqueda era de texto completo :)
- Gracias por las urls para la prueba de la persistencia en el contenedor!

# Grupo 6 (carreras universitarias)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: Ninguna! Felicitaciones!!

# Grupo 7 (info parroquias)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: Ninguna! Felicitaciones!!

### Comentarios:

- Vimos que tienen el envío de mails deshabilitado y nos avisaron por el grupo, revisamos las features relacionadas a eso en el código.


# Grupo 8 (bullet journal)

### Correcciones pendientes:

- [Entrega 5] La búsqueda de texto completo tiene que ser parte del sitio, no una url escondida que tengamos que adivinar. En el sitio solo vimos una búsqueda visible, la que hay dentro de la sección Mi Diario, pero esa búsqueda está hecha con queries SQL, no utilizando un motor de búsqueda de texto completo. Vemos que tienen código para indexes y demás en el repo, pero no es lo que se está usando en esa búsqueda, que es la única que vemos en la UI.
- Entrega de promoción: no se pudo buildear la imagen con el comando pedido por la entrega:

```
g08 ❯ docker build -t app_grupo08 .

[+] Building 0.0s (1/1) FINISHED                           docker:default
 => [internal] load build definition from Dockerfile                 0.0s
 => => transferring dockerfile: 2B                                   0.0s
ERROR: failed to build: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory
```

### Comentarios:

- Espectacular cómo las features core del sitio están funcionando muy bien en cada entrega.


# Grupo 9 (pomodoro)

### Correcciones pendientes:

- Entregas de regularización: Ninguna! Felicitaciones!!
- Entrega de promoción: Ninguna! Felicitaciones!!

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
