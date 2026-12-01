# Bloque 10. Carga y tratamiento de ficheros

[← Índice de la unidad](README.md)

## 10.1. Static y media
Static contiene CSS, JS y recursos de la aplicación. Media contiene archivos subidos por usuarios. Django ofrece FileField e ImageField.

**settings.py**
```python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```
**urls.py principal** (solo desarrollo):
```python
from django.conf import settings
from django.conf.urls.static import static
# Después de definir urlpatterns:
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
En producción utiliza un servicio de almacenamiento y entrega apropiado.

## 10.2. Modelo y formulario
```bash
python -m pip install Pillow
```
Añade al modelo Evento:
```python
imagen = models.ImageField(upload_to="eventos/", blank=True)
```
```bash
python manage.py makemigrations
python manage.py migrate
```
Incluye imagen en Meta.fields de EventoForm.
```html
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Guardar</button>
</form>
```
```python
# Alta
formulario = EventoForm(request.POST, request.FILES)
# Edición
formulario = EventoForm(request.POST, request.FILES, instance=evento)
```
## 10.3. Almacenamiento y visualización
```mermaid
flowchart TD
 A[Archivo enviado] --> B[request.FILES]
 B --> C[Validación y save]
 C --> D[BD: nombre relativo]
 C --> E[Storage: contenido]
```
```html
{% if evento.imagen %}
    <img src="{{ evento.imagen.url }}" alt="{{ evento.nombre }}" width="300">
{% endif %}
```
## 10.4. Validación
```python
from django.core.exceptions import ValidationError
from django.core.validators import FileExtensionValidator

def validar_tamano_archivo(archivo):
    if archivo.size > 5 * 1024 * 1024:
        raise ValidationError("El archivo no puede superar 5 MiB.")

# Campo del modelo:
imagen = models.ImageField(upload_to="eventos/", blank=True, validators=[validar_tamano_archivo])
# Campo de formulario:
documento = forms.FileField(validators=[FileExtensionValidator(["pdf"])])
```
La extensión no garantiza el contenido. Limita tamaños, valida el formato real y evita servir archivos ejecutables.

## 10.5. Ampliación: Pillow
```python
from PIL import Image, ImageOps
from io import BytesIO
from django.core.files.base import ContentFile

def generar_miniatura(archivo):
    with Image.open(archivo) as original:
        imagen = ImageOps.exif_transpose(original)
        imagen.thumbnail((400, 400))
        buffer = BytesIO()
        imagen.convert("RGB").save(buffer, format="JPEG", quality=85)
    return ContentFile(buffer.getvalue())
```
Si el modelo dispone de un campo miniatura: `evento.miniatura.save("miniatura.jpg", generar_miniatura(evento.imagen), save=True)`.

## Actividad
Añade carteles opcionales de hasta 5 MiB a los eventos y muéstralos en el detalle. Usa una imagen predeterminada cuando no exista cartel. Como ampliación, genera miniaturas.

---

[← Anterior](09-proteccion-csrf.md) | [Índice](README.md) | [Siguiente →](11-formularios-dinamicos.md)
