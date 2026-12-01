# 7. Carga y tratamiento de ficheros

[Inicio](README.md) · [Anterior](06-crud-csrf.md) · [Siguiente](08-dinamicos.md)

## Configuración
```bash
python -m pip install Pillow
```
```python
# settings.py
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```
```python
# urls.py principal, después de urlpatterns
from django.conf import settings
from django.conf.urls.static import static
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

Static contiene recursos de la aplicación; media contiene archivos subidos. Esta configuración de servicio es solo para desarrollo.

## Modelo y formulario
```python
# Añadir al modelo Evento
imagen = models.ImageField(upload_to="eventos/", blank=True)
```
```bash
python manage.py makemigrations
python manage.py migrate
```
Añade `imagen` a `Meta.fields` de EventoForm.

```html
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Guardar</button>
</form>
```
```python
formulario = EventoForm(request.POST, request.FILES)
# Para editar, añadir instance=evento
```

La base de datos almacena el nombre relativo; el almacenamiento guarda el contenido.

```html
{% if evento.imagen %}
    <img src="{{ evento.imagen.url }}" alt="{{ evento.nombre }}">
{% endif %}
```

## Validación y tratamiento
```python
from django.core.exceptions import ValidationError

def validar_tamano_archivo(archivo):
    if archivo.size > 5 * 1024 * 1024:
        raise ValidationError("El archivo no puede superar 5 MiB.")
```
Asocia el validador al campo. `FileExtensionValidator` comprueba extensiones, pero no garantiza el contenido real. Limita tamaños y evita servir archivos ejecutables.

```python
from PIL import Image, ImageOps
from io import BytesIO
from django.core.files.base import ContentFile

def generar_miniatura(archivo):
    with Image.open(archivo) as imagen:
        imagen = ImageOps.exif_transpose(imagen)
        imagen.thumbnail((400, 400))
        buffer = BytesIO()
        imagen.convert("RGB").save(buffer, format="JPEG", quality=85)
    return ContentFile(buffer.getvalue())
```

## Actividad
Permite subir carteles opcionales de hasta 5 MiB y visualizarlos en el detalle. Como ampliación, añade un campo de miniatura y guarda la imagen generada.


## Fundamentos: recorrido de un archivo

El navegador transmite el contenido binario en una petición multipart. Django separa campos ordinarios (`request.POST`) y archivos (`request.FILES`). El formulario valida ambos y el sistema de almacenamiento guarda el archivo. ImageField requiere Pillow y comprueba que el contenido pueda interpretarse como imagen.

```bash
python -m pip install Pillow
```

```python
# settings.py
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

No confundas MEDIA_ROOT (ruta de almacenamiento) con MEDIA_URL (prefijo de URL). No guardes archivos de usuarios en STATIC_ROOT. En producción configura un almacenamiento o servidor apropiado, con límites de tamaño y políticas de acceso.

### Integración con la edición

```python
if request.method == "POST":
    formulario = EventoForm(request.POST, request.FILES, instance=evento)
    if formulario.is_valid():
        formulario.save()
        return redirect("lista_eventos")
else:
    formulario = EventoForm(instance=evento)
```

Si no se selecciona una imagen nueva, un campo de imagen existente normalmente conserva su valor; el widget ClearableFileInput permite limpiar un campo opcional. El navegador no repuebla automáticamente el selector de archivos tras un error: puede ser necesario seleccionar de nuevo el archivo.

### Validación de extensión y tamaño

```python
from django.core.validators import FileExtensionValidator
from django.db import models

# Dentro de Evento; importar validar_tamano_archivo desde validators.py
imagen = models.ImageField(upload_to="eventos/", blank=True,
    validators=[validar_tamano_archivo,
                FileExtensionValidator(["jpg", "jpeg", "png", "webp"])])
```

La extensión y el Content-Type declarado por el cliente no son pruebas suficientes del contenido. Limita también dimensiones si procede, evita ejecutar archivos subidos y no asumas que todos los archivos son públicos. El límite de un validador se aplica después de recibir el archivo; configura límites de petición en infraestructura cuando corresponda.

### Ampliación: miniaturas y ciclo de vida

La función generar_miniatura devuelve un ContentFile que puede guardarse en otro ImageField mediante `evento.miniatura.save("miniatura.jpg", contenido, save=False)` y posteriormente guardar la instancia. Evita regenerar la miniatura en cada lectura. Django no elimina automáticamente todos los archivos antiguos al reemplazar o borrar registros: define una política de limpieza que no borre archivos compartidos.

### Pruebas

Sube una imagen válida, un texto renombrado como JPG, un archivo demasiado grande y un formulario sin imagen. Verifica la URL del cartel y la edición sin sustituirlo. Si el archivo no llega, inspecciona enctype y request.FILES antes de modificar el modelo.


---

[Inicio](README.md) · [Anterior](06-crud-csrf.md) · [Siguiente](08-dinamicos.md)
