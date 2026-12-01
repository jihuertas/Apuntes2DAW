# Bloque 7. Carga y tratamiento de ficheros

[Volver al índice](README.md)

## **12. Carga y tratamiento de ficheros**

### **12.1. Introducción**

Las aplicaciones web permiten habitualmente que los usuarios suban archivos, como fotografías, documentos PDF, imágenes de perfil o carteles de eventos.

Django proporciona dos tipos de campos especialmente diseñados para esta tarea:

```
forms.FileField()
```

```
forms.ImageField()
```

### **12.2. Configuración de archivos multimedia**

Debemos diferenciar entre archivos estáticos y archivos multimedia.

| Archivos estáticos (static)   | Archivos multimedia (media)       |
| ----------------------------- | --------------------------------- |
| CSS                           | Fotografías subidas por usuarios  |
| JavaScript                    | Documentos PDF                    |
| Logotipos de la aplicación    | Carteles de eventos               |
| Iconos de la interfaz         | Imágenes de perfil                |
| Forman parte de la aplicación | Se generan o suben durante su uso |

En el archivo `settings.py` configuraremos:

```
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

En el archivo principal `urls.py` del proyecto:

```
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # URLs del proyecto
]

if settings.DEBUG:

    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT
    )
```

Esta configuración permite servir los archivos multimedia durante el desarrollo. En producción será necesario utilizar una configuración de almacenamiento y servicio de archivos adecuada.

### **12.3. Incorporar imágenes a un modelo**

Añadimos un campo al modelo `Evento`:

```
imagen = models.ImageField(
    upload_to="eventos/",
    blank=True
)
```

Para utilizar `ImageField` debemos instalar Pillow.

```
python -m pip install Pillow
```

Después de modificar el modelo, ejecutamos las migraciones:

```
python manage.py makemigrations
python manage.py migrate
```

### **12.4. Incorporar la imagen al ModelForm**

```
class EventoForm(forms.ModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas",
            "imagen"
        ]
```

### **12.5. Modificar la plantilla HTML**

Cuando un formulario permite subir archivos debemos utilizar:

```
enctype="multipart/form-data"
```

La plantilla quedaría de la siguiente forma:

```
<form method="post" enctype="multipart/form-data">

    {% csrf_token %}

    {{ formulario.as_p }}

    <button type="submit">Guardar</button>

</form>
```

### **12.6. Recuperar los archivos desde la vista**

Los archivos enviados no se encuentran en `request.POST`, sino en:

```
request.FILES
```

Por tanto, debemos modificar la creación del formulario:

```
formulario = EventoForm(
    request.POST,
    request.FILES
)
```

Para editar un evento:

```
formulario = EventoForm(
    request.POST,
    request.FILES,
    instance=evento
)
```

### **12.7. Almacenamiento de archivos**

Por defecto, Django almacena el archivo en el sistema de almacenamiento configurado y guarda su nombre o ruta relativa en la base de datos, no el contenido completo del archivo.

### **12.8. Mostrar una imagen en una plantilla**

```
{% if evento.imagen %}

    <img src="{{ evento.imagen.url }}"
         alt="{{ evento.nombre }}"
         width="300">

{% endif %}
```

Es importante comprobar previamente si existe una imagen asociada al evento.

### **12.9. Validación de archivos**

Podemos limitar el tamaño máximo de un archivo mediante un validador personalizado.

```
from django.core.exceptions import ValidationError


def validar_tamano_archivo(archivo):

    limite = 5 * 1024 * 1024

    if archivo.size > limite:

        raise ValidationError(
            "El archivo no puede superar los 5 MB."
        )
```

Podemos asociarlo directamente al modelo:

```
imagen = models.ImageField(
    upload_to="eventos/",
    blank=True,
    validators=[validar_tamano_archivo]
)
```

También podemos utilizar `FileExtensionValidator`.

```
from django.core.validators import FileExtensionValidator

documento = forms.FileField(
    validators=[
        FileExtensionValidator(
            allowed_extensions=["pdf"]
        )
    ]
)
```

La extensión de un archivo no garantiza que su contenido sea realmente del tipo indicado. En aplicaciones reales debemos realizar comprobaciones adicionales y evitar servir archivos potencialmente peligrosos como contenido ejecutable.

### **12.10. Tratamiento de imágenes con Pillow**

Pillow permite realizar operaciones sobre imágenes, como cambiar sus dimensiones, convertir formatos o generar miniaturas.

Ejemplo de una función que genera una miniatura JPEG en memoria:

```
from PIL import Image, ImageOps
from io import BytesIO
from django.core.files.base import ContentFile


def generar_miniatura(archivo):

    imagen = Image.open(archivo)

    imagen = ImageOps.exif_transpose(imagen)

    imagen.thumbnail((400, 400))

    imagen = imagen.convert("RGB")

    buffer = BytesIO()

    imagen.save(
        buffer,
        format="JPEG",
        quality=85
    )

    return ContentFile(buffer.getvalue())

```

Si nuestro modelo dispone de un campo `miniatura`, podríamos guardar el resultado mediante:

```
miniatura = generar_miniatura(evento.imagen)

evento.miniatura.save(
    "miniatura.jpg",
    miniatura,
    save=True
)
```

### **Actividad 7. Carteles de eventos**

Amplía la aplicación para permitir subir un cartel asociado a cada evento.

La imagen debe ser opcional, tener un tamaño máximo de 5 MB y mostrarse en la página de detalle. Si no existe una imagen asociada, se mostrará una imagen predeterminada.

Como ampliación, genera automáticamente una miniatura del cartel.

---

[Volver al índice](README.md) · [Siguiente bloque](08-formularios-dinamicos.md) · [Bloque anterior](06-operaciones-crud.md)
