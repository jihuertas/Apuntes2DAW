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


## Fundamentos: niveles de validación

Las restricciones declarativas son la primera opción: `required`, `min_length`, `max_length`, `min_value` y `max_value`. Un validador es una función que recibe un valor ya convertido y lanza ValidationError si incumple una regla. Puede compartirse entre campos de distintos formularios y modelos.

```python
email = forms.EmailField(error_messages={
    "required": "Introduce tu correo.",
    "invalid": "El correo no tiene un formato válido.",
})
```

### Validación específica de un campo

```python
class ContactoForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()

    def clean_email(self):
        email = self.cleaned_data["email"]
        if email.rsplit("@", 1)[-1].lower() != "example.com":
            raise forms.ValidationError("Utiliza el correo de ejemplo.", code="dominio")
        return email
```

La regla de dominio es ficticia, solo para practicar. `clean_email()` se ejecuta después de validar el campo y debe devolver el valor final. Si falla la validación anterior, no se ejecuta para ese campo. `clean()` se ejecuta para comprobar relaciones entre campos, incluso si existen errores previos; por eso usamos `get()` y no acceso directo a claves que pueden faltar.

### Diferencia entre error de campo y general

`raise forms.ValidationError(...)` dentro de `clean()` genera un error general. `self.add_error("fecha_fin", ...)` lo asocia al campo y elimina ese campo de cleaned_data. Para conservar las validaciones heredadas, llama a `super().clean()`.

### Complementario: pruebas automatizadas

```python
from django.test import SimpleTestCase
from .forms import ContactoForm

class ContactoFormTests(SimpleTestCase):
    def test_dominio_incorrecto(self):
        form = ContactoForm({"nombre": "Ana", "email": "ana@otro.com"})
        self.assertFalse(form.is_valid())
        self.assertIn("email", form.errors)

    def test_dominio_correcto(self):
        form = ContactoForm({"nombre": "Ana", "email": "ana@example.com"})
        self.assertTrue(form.is_valid())
```

Ejecuta `python manage.py test`. Prueba límites exactos, datos ausentes y combinaciones incompatibles. No confundas mensajes de éxito (framework messages, normalmente tras redirigir) con errores de validación (pertenecen al formulario vinculado). Para Bootstrap, la etiqueta `error` de messages puede necesitar mapearse a `danger`.

### Actividad guiada

Construye una matriz de pruebas para PeriodoForm: teléfono de ocho cifras, inicio pasado, fin anterior al inicio, fecha imposible y caso correcto. Indica qué nivel detecta cada error. Comprueba que el formulario muestra todos los errores pertinentes y no guarda datos inválidos.


---

[Inicio](README.md) · [Anterior](03-form.md) · [Siguiente](05-modelform.md)
