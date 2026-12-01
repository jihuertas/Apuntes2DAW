# 4. Validación de datos y gestión de errores

[Inicio](README.md) · [Anterior](03-form.md) · [Siguiente](05-modelform.md)

## Validadores reutilizables
```python
from django.core.exceptions import ValidationError
from django.core.validators import RegexValidator
from django.utils import timezone

def validar_fecha_futura(valor):
    if valor < timezone.localdate():
        raise ValidationError("La fecha no puede ser anterior a hoy.")
```

```python
from django import forms

class PeriodoForm(forms.Form):
    nombre = forms.CharField(min_length=3, max_length=100)
    telefono = forms.CharField(validators=[RegexValidator(r"^[0-9]{9}$", "Introduce 9 cifras.")])
    fecha_inicio = forms.DateField(validators=[validar_fecha_futura])
    fecha_fin = forms.DateField()

    def clean_nombre(self):
        return self.cleaned_data["nombre"].strip()

    def clean(self):
        datos = super().clean()
        inicio = datos.get("fecha_inicio")
        fin = datos.get("fecha_fin")
        if inicio and fin and fin < inicio:
            self.add_error("fecha_fin", "No puede ser anterior al inicio.")
        return datos
```

Orden por campo: `to_python()`, `validate()`, `run_validators()`, `clean_campo()`. Después se ejecuta `clean()` del formulario. ModelForm añade validaciones del modelo.

## Errores y representación manual
`formulario.errors` contiene los errores y `non_field_errors()` los generales. Devuelve el mismo formulario vinculado cuando no sea válido.

```html
<form method="post">
    {% csrf_token %}
    {{ formulario.non_field_errors }}
    {% for campo in formulario.hidden_fields %}
        {{ campo }} {{ campo.errors }}
    {% endfor %}
    {% for campo in formulario.visible_fields %}
        <div class="mb-3">
            {{ campo.label_tag }} {{ campo }}
            <small>{{ campo.help_text }}</small>
            {% for error in campo.errors %}
                <div class="text-danger">{{ error }}</div>
            {% endfor %}
        </div>
    {% endfor %}
    <button>Enviar</button>
</form>
```

## Mensajes
```python
from django.contrib import messages
messages.success(request, "Operación realizada correctamente.")
```

```html
{% for mensaje in messages %}
    <div class="{{ mensaje.tags }}">{{ mensaje }}</div>
{% endfor %}
```

También existen `error`, `warning`, `info` y `debug`.

## Actividad
Valida teléfono, fechas y número de asistentes. Implementa un validador reutilizable, `clean_campo()` y `clean()`; comprueba que se conservan los datos incorrectos.

---

[Inicio](README.md) · [Anterior](03-form.md) · [Siguiente](05-modelform.md)
