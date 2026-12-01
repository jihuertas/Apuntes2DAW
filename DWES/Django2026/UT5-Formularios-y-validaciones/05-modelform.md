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

---

[Inicio](README.md) · [Anterior](04-validacion.md) · [Siguiente](06-crud-csrf.md)
