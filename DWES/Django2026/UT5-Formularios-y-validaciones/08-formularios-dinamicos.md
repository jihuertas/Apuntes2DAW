# Bloque 8. Formularios dinámicos

[Volver al índice](README.md)

## **13. Generación dinámica de formularios**

### **13.1. Introducción**

No todos los formularios tienen que mostrar siempre los mismos campos ni las mismas opciones.

En ocasiones necesitamos generar o modificar formularios dependiendo del usuario, los datos de la base de datos, los permisos o el contexto de la aplicación.

### **13.2. Campos relacionados con modelos**

`ModelChoiceField` permite seleccionar un objeto existente en la base de datos.

```
class ReservaForm(forms.Form):

    evento = forms.ModelChoiceField(
        queryset=Evento.objects.all()
    )

    asistentes = forms.IntegerField(
        min_value=1,
        max_value=5
    )
```

Django genera automáticamente una lista desplegable con los objetos del modelo.

Después de validar el formulario:

```
evento = formulario.cleaned_data["evento"]
```

El valor recuperado es una instancia del modelo `Evento`, no simplemente su identificador.

### **13.3. Filtrar dinámicamente las opciones**

Supongamos que solo queremos mostrar eventos que todavía no se han celebrado.

Podemos personalizar el constructor del formulario.

```
from django.utils import timezone


class ReservaForm(forms.Form):

    evento = forms.ModelChoiceField(
        queryset=Evento.objects.none()
    )

    asistentes = forms.IntegerField(
        min_value=1,
        max_value=5
    )

    def __init__(self, *args, **kwargs):

        super().__init__(*args, **kwargs)

        self.fields["evento"].queryset = (
            Evento.objects.filter(
                fecha__gte=timezone.localdate()
            )
        )
```

El atributo:

```
self.fields
```

contiene los campos del formulario y permite modificarlos durante su inicialización.

### **13.4. Enviar parámetros adicionales a un formulario**

Supongamos que nuestro modelo `Evento` tiene una relación con un usuario creador y queremos mostrar únicamente los eventos creados por el usuario autenticado.

```
class SeleccionarEventoForm(forms.Form):

    evento = forms.ModelChoiceField(
        queryset=Evento.objects.none()
    )

    def __init__(self, *args, usuario, **kwargs):

        super().__init__(*args, **kwargs)

        self.fields["evento"].queryset = (
            Evento.objects.filter(creador=usuario)
        )
```

Desde la vista:

```
formulario = SeleccionarEventoForm(
    usuario=request.user
)
```

Cuando recibimos los datos mediante POST:

```
formulario = SeleccionarEventoForm(
    request.POST,
    usuario=request.user
)
```

Es importante aplicar el mismo filtrado tanto al mostrar el formulario como al validar los datos enviados.

### **13.5. Añadir campos dinámicamente**

Podemos añadir campos dependiendo de un parámetro recibido.

```
class InscripcionForm(forms.Form):

    nombre = forms.CharField(max_length=100)

    def __init__(
        self,
        *args,
        requiere_autorizacion=False,
        **kwargs
    ):

        super().__init__(*args, **kwargs)

        if requiere_autorizacion:

            self.fields["autorizacion"] = forms.FileField(
                label="Autorización firmada"
            )
```



### **13.6. Formsets**

Django proporciona los *formsets*, que permiten gestionar varios formularios del mismo tipo dentro de una única página.

Por ejemplo, para inscribir a varias personas en una actividad.

```
from django.forms import formset_factory


class ParticipanteForm(forms.Form):

    nombre = forms.CharField(max_length=100)

    edad = forms.IntegerField(min_value=0)


ParticipanteFormSet = formset_factory(
    ParticipanteForm,
    extra=3,
    max_num=5,
    validate_max=True
)
```

Desde la vista:

```
def participantes(request):

    if request.method == "POST":

        formset = ParticipanteFormSet(request.POST)

        if formset.is_valid():

            for datos in formset.cleaned_data:

                if datos:

                    # Procesar cada participante
                    print(datos)

            return redirect("lista_eventos")

    else:

        formset = ParticipanteFormSet()

    return render(request, "participantes.html", {
        "formset": formset
    })
```

En la plantilla:

```
<form method="post">

    {% csrf_token %}

    {{ formset.management_form }}

    {{ formset.non_form_errors }}

    {% for formulario in formset %}

        <h3>Participante {{ forloop.counter }}</h3>

        {{ formulario.as_p }}

    {% endfor %}

    <button type="submit">Guardar</button>

</form>
```

El elemento `management_form` contiene información necesaria para que Django pueda gestionar correctamente el conjunto de formularios.

También existen los `ModelFormSet` y los `InlineFormSet`, que permiten trabajar con varios objetos de modelos y con objetos relacionados.

### **Actividad 8. Reserva de actividades**

Crea un formulario de reserva que muestre únicamente los eventos futuros y permita introducir los datos de varios participantes mediante un formset.

---

[Volver al índice](README.md) · [Siguiente bloque](09-validacion-cliente-servidor.md) · [Bloque anterior](07-carga-de-ficheros.md)
