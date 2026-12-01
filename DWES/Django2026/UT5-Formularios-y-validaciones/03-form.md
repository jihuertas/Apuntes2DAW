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


## Fundamentos: qué aporta Form

Una clase Form declara el contrato de entrada de la vista: nombres, tipos, obligatoriedad y restricciones. Django genera controles HTML, convierte los datos a tipos Python y registra errores. No crea una tabla ni guarda automáticamente registros. Es apropiada para búsquedas, contactos o cálculos.

### Ciclo completo

1. GET: se instancia un formulario no vinculado y se muestra.
2. POST: se instancia con los datos recibidos, incluso si están vacíos.
3. `is_valid()` ejecuta la validación.
4. Si es válido, se utilizan los datos limpios y se redirige.
5. Si es inválido, se renderiza la misma instancia para conservar entradas y errores.

```python
f = InscripcionForm({"nombre": "Ana", "email": "ana@example.com",
                     "asistentes": "2", "aceptar": "on"})
if f.is_valid():
    print(f.cleaned_data["asistentes"])  # entero 2
```

No confundas `initial` con un valor por defecto de datos enviados: sirve para presentar valores iniciales en formularios no vinculados. `required=False` permite ausencia; un CharField opcional normalmente produce una cadena vacía. `disabled=True` hace que Django ignore el valor enviado y utilice el inicial.

### Complementario: formulario de búsqueda tipado

```python
class BusquedaForm(forms.Form):
    nombre = forms.CharField(required=False, max_length=100)
    fecha = forms.DateField(required=False,
        widget=forms.DateInput(attrs={"type": "date"}))
    precio = forms.DecimalField(required=False, min_value=0,
        max_digits=6, decimal_places=2)
```

```python
formulario = BusquedaForm(request.GET)
eventos = Evento.objects.all()
if formulario.is_valid():
    datos = formulario.cleaned_data
    if datos["nombre"]:
        eventos = eventos.filter(nombre__icontains=datos["nombre"])
    if datos["fecha"] is not None:
        eventos = eventos.filter(fecha=datos["fecha"])
    if datos["precio"] is not None:
        eventos = eventos.filter(precio__lte=datos["precio"])
else:
    eventos = eventos.none()
```

Este fragmento sustituye el procesamiento manual del bloque anterior. Se comprueba `is not None` para aceptar el precio cero. Un campo DecimalField devuelve Decimal, DateField devuelve date y BooleanField devuelve bool.

### Widgets y opciones

```python
class PreferenciasForm(forms.Form):
    TIPOS = [("teatro", "Teatro"), ("taller", "Taller")]
    tipos = forms.MultipleChoiceField(choices=TIPOS,
        widget=forms.CheckboxSelectMultiple)
    presupuesto = forms.DecimalField(min_value=0, decimal_places=2)
    comentarios = forms.CharField(required=False,
        widget=forms.Textarea(attrs={"rows": 3, "placeholder": "Opcional"}))
```

Las opciones contienen valor interno y etiqueta visible. Un ChoiceField comprueba que el valor pertenezca a las opciones permitidas. Cambiar el widget no cambia las reglas del campo. Por ejemplo, añadir `max` a un NumberInput no equivale a declarar `max_value` en IntegerField.

### Comprobación práctica

Envía el formulario de inscripción vacío, con correo incorrecto y con seis asistentes. Después envía datos válidos. Comprueba los tipos de `cleaned_data` y cambia el widget de observaciones sin modificar la vista. Evita acceder a datos limpios antes de validar.


---

[Inicio](README.md) · [Anterior](02-procesamiento.md) · [Siguiente](04-validacion.md)
