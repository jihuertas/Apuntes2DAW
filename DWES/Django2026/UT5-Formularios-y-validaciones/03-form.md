# 3. Clase Form, campos y widgets

[Inicio](README.md) · [Anterior](02-procesamiento.md) · [Siguiente](04-validacion.md)

## Definición en forms.py
```python
from django import forms

class InscripcionForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()
    asistentes = forms.IntegerField(min_value=1, max_value=5)
    observaciones = forms.CharField(required=False, widget=forms.Textarea)
    aceptar = forms.BooleanField()
```

## Vista
```python
from django.shortcuts import render, redirect
from .forms import InscripcionForm

def inscripcion(request):
    if request.method == "POST":
        formulario = InscripcionForm(request.POST)
        if formulario.is_valid():
            datos = formulario.cleaned_data
            # Procesar los datos validados
            return redirect("lista_eventos")
    else:
        formulario = InscripcionForm()
    return render(request, "inscripcion.html", {"formulario": formulario})
```

Un formulario sin datos es no vinculado; con `request.POST` es vinculado. `is_valid()` valida y `cleaned_data` contiene valores convertidos a Python.

```html
<form method="post">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Enviar</button>
</form>
```

También existen `as_div`, `as_table` (dentro de table) y `as_ul` (dentro de ul).

## Campos y widgets
El campo define el tipo y la validación; el widget define la representación HTML.

| Campo | Widget habitual |
|---|---|
| CharField | TextInput, Textarea, PasswordInput |
| IntegerField, DecimalField, FloatField | NumberInput |
| EmailField, URLField | EmailInput, URLInput |
| DateField, TimeField, DateTimeField | DateInput, TimeInput, DateTimeInput |
| BooleanField | CheckboxInput |
| ChoiceField, ModelChoiceField | Select, RadioSelect |
| MultipleChoiceField, ModelMultipleChoiceField | SelectMultiple, CheckboxSelectMultiple |
| FileField, ImageField | ClearableFileInput |

```python
fecha = forms.DateField(widget=forms.DateInput(attrs={"type": "date"}))
nombre = forms.CharField(label="Nombre completo", min_length=3,
    help_text="Nombre y apellidos", widget=forms.TextInput(attrs={"class": "form-control"}))
tipo = forms.ChoiceField(choices=[("teatro", "Teatro"), ("taller", "Taller")], widget=forms.RadioSelect)
```

Otros parámetros: `required`, `initial`, `disabled`, `error_messages`, `validators`, `max_length`, `min_value`, `max_value`.

## Actividad
Crea un formulario de preferencias con selección múltiple, fecha, presupuesto y observaciones. Personaliza etiquetas y widgets.

---

[Inicio](README.md) · [Anterior](02-procesamiento.md) · [Siguiente](04-validacion.md)
