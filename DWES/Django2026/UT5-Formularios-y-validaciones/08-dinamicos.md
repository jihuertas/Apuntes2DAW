# 8. Generación dinámica de formularios

[Inicio](README.md) · [Anterior](07-ficheros.md) · [Siguiente](09-cliente-servidor.md)

## Opciones dependientes del contexto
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
`cleaned_data["evento"]` devuelve un objeto Evento. Podemos recibir parámetros adicionales en `__init__`, como `usuario`, y filtrar por creador si el modelo dispone de esa relación. Aplica el mismo filtro en GET y POST.

## Campos dinámicos
```python
class InscripcionForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    def __init__(self, *args, requiere_autorizacion=False, **kwargs):
        super().__init__(*args, **kwargs)
        if requiere_autorizacion:
            self.fields["autorizacion"] = forms.FileField()
```
La condición debe comprobarse en el servidor; para mostrar campos instantáneamente en el navegador se necesita JavaScript o una petición adicional.

## Formsets
```python
from django.forms import formset_factory

class ParticipanteForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    edad = forms.IntegerField(min_value=0)

ParticipanteFormSet = formset_factory(ParticipanteForm, extra=3,
    min_num=1, validate_min=True, max_num=5, validate_max=True)
```
```python
def participantes(request):
    if request.method == "POST":
        formset = ParticipanteFormSet(request.POST)
        if formset.is_valid():
            for datos in formset.cleaned_data:
                if datos:
                    print(datos)  # Sustituir por procesamiento real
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
        {{ formulario.as_p }}
    {% endfor %}
    <button>Guardar</button>
</form>
```
Existen también ModelFormSet e InlineFormSet.

## Actividad
Crea una reserva de eventos futuros con varios participantes.

---

[Inicio](README.md) · [Anterior](07-ficheros.md) · [Siguiente](09-cliente-servidor.md)
