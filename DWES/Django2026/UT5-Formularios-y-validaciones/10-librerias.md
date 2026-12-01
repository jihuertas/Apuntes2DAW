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


## Fundamentos: evitar duplicación

Un validador compartido debe ubicarse en un módulo importable, por ejemplo validators.py. Una clase base puede centralizar campos y comportamiento común. Una plantilla parcial permite presentar errores de forma uniforme.

```html
{# _campos.html #}
{{ formulario.non_field_errors }}
{% for campo in formulario.hidden_fields %}
    {{ campo }} {{ campo.errors }}
{% endfor %}
{% for campo in formulario.visible_fields %}
    <div class="mb-3">
        {{ campo.label_tag }} {{ campo }} {{ campo.errors }}
        <small>{{ campo.help_text }}</small>
    </div>
{% endfor %}
```

```html
<form method="post">
    {% csrf_token %}
    {% include "_campos.html" %}
    <button>Guardar</button>
</form>
```

### Complementario: clase base para presentación

```python
class BootstrapModelForm(forms.ModelForm):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        for campo in self.fields.values():
            widget = campo.widget
            if isinstance(widget, forms.HiddenInput):
                continue
            if isinstance(widget, (forms.CheckboxInput, forms.RadioSelect,
                                   forms.CheckboxSelectMultiple)):
                continue  # requieren tratamiento específico
            clase = "form-select" if isinstance(widget, forms.Select) else "form-control"
            widget.attrs["class"] = (widget.attrs.get("class", "") + " " + clase).strip()
```

Una clase EventoForm puede heredar de BootstrapModelForm y conservar su Meta. Esta solución es deliberadamente básica; crispy-forms proporciona plantillas más completas para diferentes widgets y errores.

### Crispy Forms: comprobación paso a paso

Activa el entorno virtual antes de instalar. Comprueba que ambas aplicaciones están registradas, que Bootstrap CSS se carga y que la plantilla incluye `{% load crispy_forms_tags %}`. El filtro crispy renderiza los campos; el tag crispy permite utilizar FormHelper. Si el helper genera su propia etiqueta form, no lo anides dentro de otro formulario. Con `form_tag=False`, mantén el formulario externo y su token CSRF.

### Ampliación: elegir dependencias

Django Filter resulta útil para listados filtrables; widget-tweaks para modificar atributos desde plantillas; Select2 para selectores con búsqueda; HTMX para solicitar fragmentos HTML sin recargar toda la página. No son requisitos para validar datos. Evalúa compatibilidad con la versión instalada de Django, documentación y mantenimiento antes de añadirlas. Registra dependencias y verifica la instalación en un entorno limpio.

### Actividad

Aplica crispy al formulario de eventos y al de inscripción. Provoca errores y comprueba que aparecen junto a sus campos. Como ampliación, organiza fecha, precio y plazas en una fila adaptable con FormHelper y compara con la plantilla manual.


---

[Inicio](README.md) · [Anterior](09-cliente-servidor.md) · [Siguiente](11-practica-final.md)
