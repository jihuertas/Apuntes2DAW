# Bloque 5. Formularios asociados a modelos: ModelForm

[Volver al índice](README.md)

## **9. Formularios asociados a modelos: ModelForm**

### **9.1. Introducción**

Hasta ahora hemos utilizado la clase `Form` para definir manualmente los campos de nuestros formularios.

Sin embargo, en muchas ocasiones necesitamos formularios cuyos campos coinciden con los atributos de un modelo de nuestra aplicación.

Django proporciona la clase `ModelForm`, que permite generar formularios a partir de modelos existentes.

### **9.2. Modelo de ejemplo**

Para los ejemplos de este bloque utilizaremos un modelo simplificado de evento.

```
from django.db import models


class Evento(models.Model):

    nombre = models.CharField(max_length=100)

    descripcion = models.TextField()

    fecha = models.DateField()

    precio = models.DecimalField(
        max_digits=6,
        decimal_places=2
    )

    plazas = models.PositiveIntegerField()

    def __str__(self):

        return self.nombre
```

En el proyecto de clase utilizaremos los modelos desarrollados en la UT4, adaptando los nombres de los campos cuando sea necesario.

### **9.3. Creación de un ModelForm**

```
from django import forms
from .models import Evento


class EventoForm(forms.ModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas"
        ]
```

La clase interna `Meta` permite indicar el modelo asociado y los campos que aparecerán en el formulario.

También podemos utilizar:

```
fields = "__all__"
```

O excluir determinados campos:

```
exclude = ["precio"]
```

Sin embargo, es recomendable indicar explícitamente los campos que el usuario puede modificar, especialmente por motivos de seguridad.

### **9.4. Personalización de un ModelForm**

```
class EventoForm(forms.ModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas"
        ]

        labels = {
            "nombre": "Nombre del evento",
            "plazas": "Número de plazas"
        }

        widgets = {
            "descripcion": forms.Textarea(
                attrs={"rows": 4}
            ),

            "fecha": forms.DateInput(
                attrs={"type": "date"},
                format="%Y-%m-%d"
            ),

            "nombre": forms.TextInput(
                attrs={"placeholder": "Nombre del evento"}
            )
        }

        help_texts = {
            "precio": "Introduce 0 si el evento es gratuito."
        }
```

### **9.5. Validación de un ModelForm**

Los formularios asociados a modelos también permiten utilizar validadores y métodos personalizados.

```
class EventoForm(forms.ModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas"
        ]

    def clean_precio(self):

        precio = self.cleaned_data["precio"]

        if precio < 0:

            raise forms.ValidationError(
                "El precio no puede ser negativo."
            )

        return precio

    def clean_plazas(self):

        plazas = self.cleaned_data["plazas"]

        if plazas < 1:

            raise forms.ValidationError(
                "Debe existir al menos una plaza."
            )

        return plazas
```

Además de las validaciones del formulario, `ModelForm` realiza validaciones relacionadas con el modelo, incluyendo determinadas restricciones de unicidad y otras restricciones aplicables a los campos incluidos.

### **9.6. Diferencias entre Form y ModelForm**

| Característica                  | Form               | ModelForm                  |
| ------------------------------- | ------------------ | -------------------------- |
| Definición manual de campos     | Sí                 | No necesariamente          |
| Asociado a un modelo            | No directamente    | Sí                         |
| Validación automática           | Sí                 | Sí                         |
| Validación del modelo           | No automáticamente | Sí                         |
| Método `save()`                 | No                 | Sí                         |
| Formularios de búsqueda         | Muy adecuado       | Generalmente innecesario   |
| Creación y edición de registros | Manual             | Muy adecuado               |
| Formularios de contacto         | Muy adecuado       | Depende de si se almacenan |

### **9.7. ¿Cuándo utilizar cada uno?**

| Formulario                        | Clase recomendada |
| --------------------------------- | ----------------- |
| Buscador de eventos               | `Form`            |
| Alta de un evento                 | `ModelForm`       |
| Modificación de una actividad     | `ModelForm`       |
| Filtro por precio y fecha         | `Form`            |
| Calculadora de presupuestos       | `Form`            |
| Registro de una inscripción en BD | `ModelForm`       |
| Envío de un correo de contacto    | `Form`            |

---

[Volver al índice](README.md) · [Siguiente bloque](06-operaciones-crud.md) · [Bloque anterior](04-validacion-y-errores.md)
