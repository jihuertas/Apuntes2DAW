# 5. Formularios asociados a modelos: ModelForm

[Inicio](README.md) · [Anterior](04-validacion.md) · [Siguiente](06-crud-csrf.md)

## Modelo didáctico
```python
from django.db import models

class Evento(models.Model):
    nombre = models.CharField(max_length=100)
    descripcion = models.TextField()
    fecha = models.DateField()
    precio = models.DecimalField(max_digits=6, decimal_places=2)
    plazas = models.PositiveIntegerField()

    def __str__(self):
        return self.nombre
```

Adapta los campos a los modelos reales de la UT4.

```python
from django import forms
from .models import Evento

class EventoForm(forms.ModelForm):
    class Meta:
        model = Evento
        fields = ["nombre", "descripcion", "fecha", "precio", "plazas"]
        labels = {"nombre": "Nombre del evento"}
        widgets = {"fecha": forms.DateInput(attrs={"type": "date"}, format="%Y-%m-%d"),
                   "descripcion": forms.Textarea(attrs={"rows": 4})}
        help_texts = {"precio": "Introduce 0 si es gratuito."}

    def clean_precio(self):
        precio = self.cleaned_data["precio"]
        if precio < 0:
            raise forms.ValidationError("El precio no puede ser negativo.")
        return precio
```

`Meta` define modelo, campos y presentación. Es preferible enumerar campos explícitamente frente a `fields = "__all__"` o `exclude`.

| Form | ModelForm |
|---|---|
| Independiente del modelo | Asociado a un modelo |
| Ideal para búsquedas | Ideal para altas y edición |
| Procesamiento manual | Método save() |

## Actividad
Crea ModelForm para dos modelos de la UT4 y añade restricciones específicas.


## Fundamentos: del modelo al formulario

ModelForm inspecciona los campos del modelo y genera campos de formulario compatibles. Un CharField con max_length hereda ese límite; un campo con blank=True suele convertirse en opcional. Una ForeignKey se representa normalmente mediante ModelChoiceField y una ManyToManyField mediante ModelMultipleChoiceField. El método `__str__` del modelo determina las etiquetas habituales de las opciones.

```python
formulario = EventoForm()
```

Este formulario no consulta ni modifica un registro concreto. Al recibir datos:

```python
formulario = EventoForm(request.POST)
if formulario.is_valid():
    evento = formulario.save()
    print(evento.pk)
```

`save()` devuelve la instancia persistida. No es necesario construir un Evento manualmente ni copiar todos los campos. ModelForm realiza validaciones de los campos y del modelo que correspondan a los campos incluidos, incluyendo comprobaciones de unicidad y restricciones aplicables. No sustituye las restricciones de base de datos ni los permisos.

### Personalización y reglas adicionales

Dentro de EventoForm podemos añadir:

```python
    def clean_plazas(self):
        plazas = self.cleaned_data["plazas"]
        if plazas < 1:
            raise forms.ValidationError("Debe existir al menos una plaza.")
        return plazas
```

Si una regla debe cumplirse independientemente de la interfaz utilizada, considera declararla en el modelo y, cuando sea posible, mediante una restricción de base de datos. Recuerda que llamar a `Model.save()` directamente no ejecuta automáticamente `full_clean()`.

### Complementario: formularios con distintos propósitos

```python
class EventoPrecioForm(forms.ModelForm):
    class Meta:
        model = Evento
        fields = ["precio"]
```

Un formulario limitado permite editar únicamente el precio. Enumerar campos evita exponer accidentalmente campos nuevos como propietario o estado de aprobación. Sin embargo, limitar campos no equivale a comprobar que el usuario tenga permiso sobre el registro.

### Actividad de comparación

Implementa primero un Form con nombre, fecha y precio. Después crea un ModelForm equivalente. Compara cantidad de código, tipos de campos y proceso de guardado. Decide cuál utilizarías para buscar eventos, editar eventos y enviar un mensaje de contacto.


---

[Inicio](README.md) · [Anterior](04-validacion.md) · [Siguiente](06-crud-csrf.md)
