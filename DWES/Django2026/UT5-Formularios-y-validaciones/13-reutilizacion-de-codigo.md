# Bloque 13. Utilización y reutilización de código

[← Índice de la unidad](README.md)

## 13.1. Organización
```text
eventos/
  models.py
  views.py
  forms.py
  validators.py
  utils.py
  urls.py
  templates/formulario_base.html
```
Separar responsabilidades facilita mantenimiento y pruebas.

## 13.2. Validadores reutilizables
```python
# validators.py
from django.core.exceptions import ValidationError
def validar_precio_positivo(valor):
    if valor < 0:
        raise ValidationError("El precio no puede ser negativo.")
```
```python
# forms.py
from django import forms
from .validators import validar_precio_positivo
class PresupuestoForm(forms.Form):
    presupuesto = forms.DecimalField(validators=[validar_precio_positivo])
```
## 13.3. Herencia
```python
class DatosPersonalesForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()
class InscripcionForm(DatosPersonalesForm):
    asistentes = forms.IntegerField(min_value=1)
class ContactoForm(DatosPersonalesForm):
    mensaje = forms.CharField(widget=forms.Textarea)
```
Ambos formularios heredan nombre y email.

## 13.4. Clase base para estilos
```python
class BootstrapModelForm(forms.ModelForm):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        for campo in self.fields.values():
            widget = campo.widget
            if isinstance(widget, (forms.HiddenInput, forms.RadioSelect, forms.CheckboxSelectMultiple)):
                continue
            if isinstance(widget, forms.CheckboxInput):
                clase = "form-check-input"
            elif isinstance(widget, forms.Select):
                clase = "form-select"
            else:
                clase = "form-control"
            anterior = widget.attrs.get("class", "")
            widget.attrs["class"] = f"{anterior} {clase}".strip()

class EventoForm(BootstrapModelForm):
    class Meta:
        model = Evento
        fields = ["nombre", "descripcion", "fecha", "precio", "plazas"]
```
## 13.5. Plantillas
Extrae la representación de campos a un fragmento y reutilízalo con `{% include "formulario_campos.html" %}`. Mantén la etiqueta form, CSRF y botón en la plantilla que lo utiliza.

## Actividad
Extrae un validador común y una plantilla de campos. Reutilízalos en dos formularios diferentes.

---

[← Anterior](12-validacion-cliente-servidor.md) | [Índice](README.md) | [Siguiente →](14-librerias-de-terceros.md)
