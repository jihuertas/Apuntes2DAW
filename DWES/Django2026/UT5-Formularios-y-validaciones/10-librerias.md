# 10. Reutilización de código y librerías de terceros

[Inicio](README.md) · [Anterior](09-cliente-servidor.md) · [Siguiente](11-practica-final.md)

## Reutilización
Organiza validadores en `validators.py`, funciones auxiliares en `utils.py` y formularios en `forms.py`. Reutiliza plantillas mediante `{% include %}` y clases mediante herencia.

```python
from django import forms
class DatosPersonalesForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()

class ContactoForm(DatosPersonalesForm):
    mensaje = forms.CharField(widget=forms.Textarea)
```

## Librerías
| Librería | Uso |
|---|---|
| django-crispy-forms y crispy-bootstrap5 | Presentación |
| django-widget-tweaks | Widgets en plantillas |
| django-filter | Filtrado |
| django-select2 | Selectores con búsqueda |
| Pillow | Imágenes |
| HTMX | Interacciones dinámicas |

Comprueba mantenimiento, licencia y compatibilidad.

## Crispy Forms
```bash
python -m pip install django-crispy-forms crispy-bootstrap5
```
Añade `crispy_forms` y `crispy_bootstrap5` a INSTALLED_APPS sin eliminar las aplicaciones existentes.
```python
CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRISPY_TEMPLATE_PACK = "bootstrap5"
```
Carga Bootstrap 5 en la plantilla base.
```html
{% load crispy_forms_tags %}
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ formulario|crispy }}
    <button class="btn btn-primary">Guardar</button>
</form>
```
Para personalizar la distribución, añade al constructor del EventoForm:
```python
from crispy_forms.helper import FormHelper
from crispy_forms.layout import Layout, Row, Column

# Dentro de __init__, después de super().__init__:
self.helper = FormHelper()
self.helper.form_tag = False
self.helper.layout = Layout("nombre", "descripcion", Row(
    Column("fecha", css_class="col-md-4"),
    Column("precio", css_class="col-md-4"),
    Column("plazas", css_class="col-md-4")))
```
Usa `{% crispy formulario %}` en lugar del filtro para aplicar el layout. Incluye todos los campos que necesites mostrar.

## Dependencias
```bash
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```
## Actividad
Adapta los formularios a Bootstrap 5 y comprueba la presentación de errores.

---

[Inicio](README.md) · [Anterior](09-cliente-servidor.md) · [Siguiente](11-practica-final.md)
