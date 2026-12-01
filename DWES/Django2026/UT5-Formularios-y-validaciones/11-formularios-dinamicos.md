# Bloque 11. Generación dinámica de formularios

[← Índice de la unidad](README.md)

## 11.1. Campos relacionados
```python
from django import forms
from django.utils import timezone
from .models import Evento
class ReservaForm(forms.Form):
    evento = forms.ModelChoiceField(queryset=Evento.objects.none())
    asistentes = forms.IntegerField(min_value=1, max_value=5)
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields["evento"].queryset = Evento.objects.filter(fecha__gte=timezone.localdate())
```
ModelChoiceField devuelve un objeto del modelo; ModelMultipleChoiceField permite seleccionar varios. El queryset limita tanto las opciones visibles como los valores aceptados.

## 11.2. Parámetros adicionales
Si Evento tiene un campo creador:
```python
class SeleccionarEventoForm(forms.Form):
    evento = forms.ModelChoiceField(queryset=Evento.objects.none())
    def __init__(self, *args, usuario, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields["evento"].queryset = Evento.objects.filter(creador=usuario)
```
En GET: `SeleccionarEventoForm(usuario=request.user)`; en POST: `SeleccionarEventoForm(request.POST, usuario=request.user)`. Aplica el mismo filtro al mostrar y validar.

## 11.3. Campos dinámicos
```python
class InscripcionForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    def __init__(self, *args, requiere_autorizacion=False, **kwargs):
        super().__init__(*args, **kwargs)
        if requiere_autorizacion:
            self.fields["autorizacion"] = forms.FileField(label="Autorización firmada")
```
La necesidad de autorización debe determinarse también en el servidor. Si el navegador muestra campos adicionales mediante JavaScript, ello no sustituye a esta comprobación.

## 11.4. Ampliación: formsets
```python
from django.forms import formset_factory
class ParticipanteForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    edad = forms.IntegerField(min_value=0)
ParticipanteFormSet = formset_factory(ParticipanteForm, extra=3, max_num=5, validate_max=True)
```
```python
def participantes(request):
    if request.method == "POST":
        formset = ParticipanteFormSet(request.POST)
        if formset.is_valid():
            for datos in formset.cleaned_data:
                if datos:
                    print(datos)  # Procesar participante
            return redirect("lista_eventos")
    else:
        formset = ParticipanteFormSet()
    return render(request, "participantes.html", {"formset": formset})
```
```html
<form method="post">
    {% csrf_token %}
    {{ formset.management_form }}
    {{ formset.non_form_errors }}
    {% for formulario in formset %}
        <h3>Participante {{ forloop.counter }}</h3>
        {{ formulario.as_p }}
    {% endfor %}
    <button>Guardar</button>
</form>
```
management_form contiene los contadores necesarios. ModelFormSet trabaja con varios objetos de un modelo; InlineFormSet con objetos relacionados mediante una clave externa.

## Actividad
Crea una reserva que muestre únicamente eventos futuros. Como ampliación, recoge varios participantes mediante un formset.

---

[← Anterior](10-carga-y-tratamiento-de-ficheros.md) | [Índice](README.md) | [Siguiente →](12-validacion-cliente-servidor.md)
