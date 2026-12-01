# Bloque 14. Incorporación de librerías de terceros

[← Índice de la unidad](README.md)

## 14.1. Ecosistema
| Librería | Función |
|---|---|
| django-crispy-forms | Representación de formularios |
| crispy-bootstrap5 | Plantillas Bootstrap 5 |
| django-widget-tweaks | Modificar widgets en plantillas |
| django-filter | Filtrado |
| django-select2 | Selectores avanzados |
| Pillow | Imágenes |
| HTMX | Interacciones HTTP dinámicas |

Comprueba mantenimiento, licencia, documentación y compatibilidad antes de incorporar dependencias.

## 14.2. Crispy Forms
```bash
python -m pip install django-crispy-forms crispy-bootstrap5
```
Añade a INSTALLED_APPS las entradas `crispy_forms` y `crispy_bootstrap5`, conservando las existentes.
```python
CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRISPY_TEMPLATE_PACK = "bootstrap5"
```
Carga Bootstrap 5 CSS en la plantilla base.
```html
{% load crispy_forms_tags %}
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ formulario|crispy }}
    <button class="btn btn-primary">Guardar</button>
</form>
```
## 14.3. Ampliación: FormHelper
```python
from crispy_forms.helper import FormHelper
from crispy_forms.layout import Layout, Row, Column
class EventoForm(forms.ModelForm):
    class Meta:
        model = Evento
        fields = ["nombre", "descripcion", "fecha", "precio", "plazas"]
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.helper = FormHelper()
        self.helper.form_tag = False
        self.helper.layout = Layout("nombre", "descripcion", Row(
            Column("fecha", css_class="col-md-4"),
            Column("precio", css_class="col-md-4"),
            Column("plazas", css_class="col-md-4")))
```
```html
{% load crispy_forms_tags %}
<form method="post">
    {% csrf_token %}
    {% crispy formulario %}
    <button class="btn btn-primary">Guardar</button>
</form>
```
El helper organiza campos en filas y columnas. form_tag=False evita formularios anidados.

## 14.4. Dependencias
Instala dentro del entorno virtual y registra las dependencias:
```bash
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```
## Actividad
Integra Crispy Forms y Bootstrap 5. Comprueba estilos y errores. Como ampliación, organiza campos mediante FormHelper.

---

[← Anterior](13-reutilizacion-de-codigo.md) | [Índice](README.md) | [Siguiente →](15-practica-integradora.md)
