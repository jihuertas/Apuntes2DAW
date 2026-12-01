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


## Fundamentos: formularios dependientes de datos

ModelChoiceField presenta registros de un queryset y valida que la clave enviada pertenezca a ese conjunto. Esto permite restringir opciones en función de la fecha, usuario o estado. No basta con ocultar opciones en HTML: el queryset debe ser el mismo al validar POST.

```python
# Ejemplo alternativo si Evento tiene una relación creador
class EventoPropioForm(forms.Form):
    evento = forms.ModelChoiceField(queryset=Evento.objects.none())

    def __init__(self, *args, usuario, **kwargs):
        super().__init__(*args, **kwargs)
        if usuario.is_authenticated:
            self.fields["evento"].queryset = Evento.objects.filter(creador=usuario)
```

```python
if request.method == "POST":
    formulario = EventoPropioForm(request.POST, usuario=request.user)
else:
    formulario = EventoPropioForm(usuario=request.user)
```

El argumento usuario se obtiene de la sesión, no de un campo oculto. `super().__init__()` crea los campos de la instancia; modificar `self.fields` permite personalizar un formulario sin alterar los demás.

### Complementario: campos condicionales

En el ejemplo de autorización, la vista debe pasar `requiere_autorizacion` tanto en GET como en POST, calculado a partir de una regla fiable. Si el formulario incluye un archivo, debe usar multipart y request.FILES. JavaScript puede mostrar u ocultar controles, pero Django decide si son obligatorios.

### Ampliación: formsets

Un formset gestiona varias instancias del mismo formulario en una petición. Cada campo tiene un prefijo como `form-0-nombre`. El management_form informa de cuántos formularios se envían; no debe omitirse. `extra` indica formularios adicionales mostrados, `min_num` y `max_num` configuran límites, y `validate_min`/`validate_max` activan su comprobación.

Los formularios extra completamente vacíos pueden ignorarse. Para guardar participantes relacionados con una reserva, primero valida tanto la reserva como el formset y después guarda las instancias dentro de una transacción. ModelFormSet trabaja con un conjunto de registros e InlineFormSet con objetos relacionados mediante una ForeignKey.

### Práctica

Comprueba que un evento pasado no aparece y que enviar manualmente su pk tampoco es válido. Como ampliación, crea un formset de participantes y prueba cero, uno y seis participantes. Si añades filas con JavaScript, actualiza TOTAL_FORMS y utiliza el prefijo correcto.


---

[Inicio](README.md) · [Anterior](07-ficheros.md) · [Siguiente](09-cliente-servidor.md)
