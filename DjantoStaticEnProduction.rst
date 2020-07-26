Paso 1
------

En el ``urls.py`` agregar estos imports:

.. code-block:: python

    from django.conf.urls.static import static
    from django.conf import settings

Paso 2
------

Al final de la tupla de urls agregar esto:

.. code-block:: python

    urlpatterns = patterns('',
        # las urls de ustedes
    ) + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)\
      + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)

Paso 3
------

En el ``settings.py`` definir esta setting:

.. code-block:: python

    STATIC_ROOT = os.path.join(BASE_DIR, "serve_static")

En cada deploy
--------------

Correr esto:

.. code-block:: python

    python manage.py collectstatic