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

---

[Inicio](README.md) · [Anterior](06-crud-csrf.md) · [Siguiente](08-dinamicos.md)
