# Bloque 03. Formularios en Django: clase Form

[← Índice de la unidad](README.md)

## 3.1. Introducción
Form define campos mediante clases Python, genera HTML, convierte tipos, valida y conserva los datos y errores. Crea `forms.py` junto a `models.py` y `views.py`.
```python
from django import forms

class InscripcionForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()
    asistentes = forms.IntegerField(min_value=1, max_value=5)
    observaciones = forms.CharField(required=False, widget=forms.Textarea)
    aceptar = forms.BooleanField()
```
Los campos de Form no corresponden necesariamente a columnas de una tabla.

## 3.2. Representación
```python
from django.shortcuts import render
from .forms import InscripcionForm

def inscripcion(request):
    return render(request, "inscripcion.html", {"formulario": InscripcionForm()})
```
```html
<form method="post">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Inscribirme</button>
</form>
```
| Método | Representación |
|---|---|
| as_p | Párrafos |
| as_table | Filas (requiere table) |
| as_ul | Elementos de lista (requiere ul) |
| as_div | Divisiones |
| formulario | Predeterminada |

Django no genera automáticamente la etiqueta form ni el botón.

## 3.3. Formularios vinculados
`InscripcionForm()` es no vinculado; `InscripcionForm(request.POST)` es vinculado, incluso si POST está vacío. `is_bound` permite comprobarlo.

## 3.4. Procesamiento completo
```python
from django.shortcuts import render, redirect
from .forms import InscripcionForm

def inscripcion(request):
    if request.method == "POST":
        formulario = InscripcionForm(request.POST)
        if formulario.is_valid():
            nombre = formulario.cleaned_data["nombre"]
            email = formulario.cleaned_data["email"]
            asistentes = formulario.cleaned_data["asistentes"]
            # Procesar los datos
            return redirect("inscripcion_correcta")
    else:
        formulario = InscripcionForm()
    return render(request, "inscripcion.html", {"formulario": formulario})
```
Define la ruta `inscripcion_correcta` antes de probarlo.
```mermaid
flowchart TD
 A[Petición] --> B{POST?}
 B -->|No| C[Form vacío]
 B -->|Sí| D[Form vinculado]
 D --> E{is_valid?}
 E -->|Sí| F[Procesar y redireccionar]
 E -->|No| G[Mostrar datos y errores]
 C --> G
```
## 3.5. is_valid y cleaned_data
`is_valid()` devuelve un booleano. Tras validar correctamente, `cleaned_data` contiene valores Python: por ejemplo, asistentes pasa de `"3"` a `3`, aceptar de `"on"` a `True`. Usa estos valores en lugar de los datos brutos.

## Actividad
Transforma el formulario manual de inscripción en Form. Prueba campos vacíos, correos inválidos y números fuera de rango.

---

[← Anterior](02-procesamiento-formularios.md) | [Índice](README.md) | [Siguiente →](04-campos-y-widgets.md)
