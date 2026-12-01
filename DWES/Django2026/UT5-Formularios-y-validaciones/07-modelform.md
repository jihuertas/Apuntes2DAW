# Bloque 07. Formularios asociados a modelos: ModelForm

[← Índice de la unidad](README.md)

## 7.1. Modelo de referencia
ModelForm genera campos a partir de un modelo existente. Utilizaremos un modelo simplificado; adapta los nombres al proyecto UT4.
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
## 7.2. Clase Meta
```python
from django import forms
from .models import Evento
class EventoForm(forms.ModelForm):
    class Meta:
        model = Evento
        fields = ["nombre", "descripcion", "fecha", "precio", "plazas"]
        labels = {"nombre": "Nombre del evento", "plazas": "Número de plazas"}
        widgets = {
            "descripcion": forms.Textarea(attrs={"rows": 4}),
            "fecha": forms.DateInput(attrs={"type": "date"}, format="%Y-%m-%d"),
            "nombre": forms.TextInput(attrs={"placeholder": "Nombre del evento"}),
        }
        help_texts = {"precio": "Introduce 0 si es gratuito."}

    def clean_precio(self):
        precio = self.cleaned_data["precio"]
        if precio < 0:
            raise forms.ValidationError("El precio no puede ser negativo.")
        return precio

    def clean_plazas(self):
        plazas = self.cleaned_data["plazas"]
        if plazas < 1:
            raise forms.ValidationError("Debe existir al menos una plaza.")
        return plazas
```
También existen `fields = "__all__"` y `exclude = [...]`, pero una lista explícita evita exponer accidentalmente campos sensibles. ModelForm incorpora validaciones del modelo y restricciones aplicables; si sobrescribes clean llama a super().clean().

## 7.3. Comparación
| Característica | Form | ModelForm |
|---|---|---|
| Asociado a modelo | No directamente | Sí |
| Validación | Sí | Sí, también del modelo |
| save | No | Sí |
| Búsquedas y cálculos | Adecuado | Generalmente innecesario |
| Alta y edición | Manual | Adecuado |

## Actividad
Crea un ModelForm para uno de los modelos de UT4. Selecciona explícitamente los campos editables, personaliza etiquetas y añade una validación.

---

[← Anterior](06-gestion-de-errores.md) | [Índice](README.md) | [Siguiente →](08-procesamiento-y-persistencia.md)
