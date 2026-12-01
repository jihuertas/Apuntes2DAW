# Bloque 3. Clase Form, campos y widgets

[Volver al índice](README.md)

## **5. Formularios en Django: clase Form**

### **5.1. Introducción a los formularios de Django**

Django dispone de un sistema de formularios que permite definir los campos de un formulario mediante clases de Python.

La clase `Form` se encarga de:

- Generar el código HTML correspondiente a los campos.
- Recuperar los datos enviados por el usuario.
- Convertir los datos recibidos a tipos de Python.
- Validar la información.
- Generar mensajes de error.
- Mantener los valores introducidos cuando existen errores.

Para organizar nuestro código, crearemos un archivo llamado `forms.py` dentro de nuestra aplicación.


### **5.2. Creación de nuestro primer Form**

**Archivo forms.py**

```
from django import forms


class InscripcionForm(forms.Form):

    nombre = forms.CharField(max_length=100)

    email = forms.EmailField()

    asistentes = forms.IntegerField(
        min_value=1,
        max_value=5
    )

    observaciones = forms.CharField(
        required=False,
        widget=forms.Textarea
    )

    aceptar = forms.BooleanField()
```

Cada atributo de la clase representa un campo del formulario.

A diferencia de los modelos, los campos de un `Form` no representan directamente columnas de una tabla de la base de datos.

### **5.3. Mostrar un formulario desde una vista**

**Archivo views.py**

```
from django.shortcuts import render
from .forms import InscripcionForm

def inscripcion(request):
    formulario = InscripcionForm()
    return render(request, "inscripcion.html", {
                "formulario": formulario
                })
```

**Plantilla inscripcion.html**

```
<h1>Inscripción a un evento</h1>

<form method="post">

    {% csrf_token %}

    {{ formulario.as_p }}

    <button type="submit">Inscribirme</button>

</form>
```

Django generará automáticamente el código HTML de los campos, incluyendo sus etiquetas y atributos.

### **5.4. Métodos de representación de formularios**

Django ofrece diferentes formas de representar un formulario.

| Expresión                   | Representación                             |
| --------------------------- | ------------------------------------------ |
| `{{ formulario.as_p }}`     | Campos dentro de párrafos.                 |
| `{{ formulario.as_table }}` | Campos organizados en filas de una tabla.  |
| `{{ formulario.as_ul }}`    | Campos dentro de elementos de una lista.   |
| `{{ formulario.as_div }}`   | Campos organizados mediante elementos div. |
| `{{ formulario }}`          | Representación predeterminada.             |

Por ejemplo:

```
<form method="post">

    {% csrf_token %}

    <table>
        {{ formulario.as_table }}
    </table>

    <button type="submit">Enviar</button>

</form>
```

Django genera los campos, pero no genera automáticamente la etiqueta `<form>` ni el botón de envío.

### **5.5. Formularios vinculados y no vinculados**

Un formulario puede encontrarse en dos estados:

**Formulario no vinculado (unbound):**

```
formulario = InscripcionForm()
```

No contiene datos enviados por el usuario.

**Formulario vinculado (bound):**

```
formulario = InscripcionForm(request.POST)
```

Contiene los datos recibidos y puede ser validado.

Podemos comprobar este estado mediante:

```
formulario.is_bound
```

### **5.6. Procesamiento completo de un formulario**

Para procesar correctamente un formulario debemos distinguir entre las peticiones GET y POST.

```
from django.shortcuts import render, redirect
from .forms import InscripcionForm


def inscripcion(request):

    if request.method == "POST":

        formulario = InscripcionForm(request.POST)

        if formulario.is_valid():

            nombre = formulario.cleaned_data["nombre"]
            email = formulario.cleaned_data["email"]
            asistentes = formulario.cleaned_data["asistentes"]

            # Procesar la información recibida

            return redirect("inscripcion_correcta")

    else:

        formulario = InscripcionForm()

    return render(request, "inscripcion.html", {
        "formulario": formulario
    })
```

La URL denominada `inscripcion_correcta` deberá estar definida en nuestra aplicación.

### **5.7. Flujo de procesamiento**

```mermaid
flowchart TD
    A{"Método HTTP"}
    A -->|GET| B["Crear un formulario sin vincular"]
    A -->|POST| C["Vincular el formulario a request.POST"]
    B --> D["Mostrar el formulario"]
    C --> E{"¿El formulario es válido?"}
    E -->|Sí| F["Procesar cleaned_data y redirigir"]
    E -->|No| G["Volver a mostrar el formulario con sus datos y errores"]
```

Este patrón se repetirá constantemente durante el desarrollo de aplicaciones con Django.

### **5.8. El método is_valid()**

El método:

```
formulario.is_valid()
```

comprueba si los datos recibidos cumplen las restricciones establecidas.

Devuelve `True` si todos los datos son válidos y `False` si existe algún error.

### **5.9. El atributo cleaned_data**

Una vez validado el formulario, podemos recuperar los datos mediante:

```
formulario.cleaned_data
```

Este atributo contiene un diccionario con los datos validados y convertidos a los tipos de Python correspondientes.

Por ejemplo, si el usuario envía:

```
{
    "nombre": "Ana",
    "email": "ana@example.com",
    "asistentes": "3",
    "observaciones": "",
    "aceptar": "on"
}
```

Django puede generar el siguiente diccionario en `cleaned_data`:

```
{
    "nombre": "Ana",
    "email": "ana@example.com",
    "asistentes": 3,
    "observaciones": "",
    "aceptar": True
}
```

Observa cómo el número de asistentes se ha convertido en un entero y la aceptación de las condiciones en un booleano.

**Debemos utilizar los datos de&#x20;**`cleaned_data`**&#x20;en lugar de recuperar directamente los valores de&#x20;**`request.POST`**&#x20;cuando trabajamos con formularios de Django.**

---

## **6. Tipos de campos y widgets**

### **6.1. Tipos de campos**

Django proporciona diferentes clases para representar y validar los datos de un formulario.

| Campo Django               | Tipo de información                      |
| -------------------------- | ---------------------------------------- |
| `CharField`                | Cadenas de texto                         |
| `IntegerField`             | Números enteros                          |
| `FloatField`               | Números decimales en coma flotante       |
| `DecimalField`             | Números decimales de precisión fija      |
| `EmailField`               | Correos electrónicos                     |
| `URLField`                 | Direcciones URL                          |
| `BooleanField`             | Valores booleanos                        |
| `DateField`                | Fechas                                   |
| `TimeField`                | Horas                                    |
| `DateTimeField`            | Fechas y horas                           |
| `ChoiceField`              | Selección de una opción                  |
| `MultipleChoiceField`      | Selección de varias opciones             |
| `ModelChoiceField`         | Selección de un objeto de un modelo      |
| `ModelMultipleChoiceField` | Selección de varios objetos de un modelo |
| `FileField`                | Archivos                                 |
| `ImageField`               | Imágenes                                 |

### **6.2. Parámetros de los campos**

Podemos personalizar el comportamiento de cada campo mediante diferentes parámetros.

| Parámetro        | Función                             |
| ---------------- | ----------------------------------- |
| `label`          | Etiqueta que se muestra al usuario. |
| `required`       | Indica si es obligatorio.           |
| `initial`        | Valor inicial.                      |
| `help_text`      | Texto de ayuda.                     |
| `max_length`     | Longitud máxima.                    |
| `min_length`     | Longitud mínima.                    |
| `max_value`      | Valor numérico máximo.              |
| `min_value`      | Valor numérico mínimo.              |
| `choices`        | Opciones disponibles.               |
| `disabled`       | Deshabilita el campo.               |
| `error_messages` | Personaliza los mensajes de error.  |
| `validators`     | Validadores adicionales.            |
| `widget`         | Representación HTML del campo.      |

Ejemplo:

```
nombre = forms.CharField(
    label="Nombre completo",
    max_length=100,
    min_length=3,
    required=True,
    help_text="Introduce tu nombre y apellidos.",
    error_messages={
        "required": "Debes introducir tu nombre.",
        "min_length": "Introduce al menos 3 caracteres."
    }
)
```

### **6.3. ¿Qué es un widget?**

Un widget determina cómo se representa un campo en HTML.

Es importante diferenciar entre campo y widget:

**Campo (Field)**

Define el tipo de dato y las reglas de validación.

`forms.CharField`

**Widget**

Define cómo se introduce y representa el dato en HTML.

`forms.Textarea`

Un mismo tipo de campo puede representarse utilizando diferentes widgets.

```
descripcion = forms.CharField(
    widget=forms.Textarea
)
```

En este ejemplo, el campo sigue siendo una cadena de texto, pero se representa mediante un área de texto.

### **6.4. Principales widgets**


Django proporciona diferentes widgets que permiten
controlar la representación HTML de los campos de
un formulario.

En la siguiente imagen podemos observar el aspecto
visual de los principales widgets disponibles.

![Principales widgets de Django](imagenes/widgets-django.png)

| Widget | Representación HTML |
|---|---|
| `TextInput` | Entrada de texto |
| `Textarea` | Texto multilínea |
| `PasswordInput` | Campo de contraseña |
| `NumberInput` | Entrada numérica |
| `Select` | Lista desplegable |
| `RadioSelect` | Selección única |
| `CheckboxInput` | Casilla de verificación |
| `DateInput` | Entrada de fecha |


### **6.5. Personalización de widgets**

Podemos añadir atributos HTML mediante el parámetro `attrs`.

```
nombre = forms.CharField(
    widget=forms.TextInput(attrs={
        "class": "form-control",
        "placeholder": "Introduce tu nombre"
    })
)
```

Otro ejemplo:

```
observaciones = forms.CharField(
    required=False,
    widget=forms.Textarea(attrs={
        "class": "form-control",
        "rows": 4,
        "placeholder": "Escribe tus observaciones"
    })
)
```

Para mostrar un selector de fechas nativo del navegador:

```
fecha = forms.DateField(
    widget=forms.DateInput(attrs={
        "type": "date",
        "class": "form-control"
    })
)
```

### **6.6. Campos de selección**

```
class PreferenciasForm(forms.Form):

    TIPOS = [
        ("concierto", "Concierto"),
        ("teatro", "Teatro"),
        ("taller", "Taller"),
    ]

    tipo = forms.ChoiceField(
        choices=TIPOS
    )
```

Cada opción contiene dos valores: el primero es el valor interno que recibe el servidor y el segundo es el texto que se muestra al usuario.

Podemos cambiar su representación:

```
tipo = forms.ChoiceField(
    choices=TIPOS,
    widget=forms.RadioSelect
)
```

Para permitir seleccionar varias opciones:

```
tipos = forms.MultipleChoiceField(
    choices=TIPOS,
    widget=forms.CheckboxSelectMultiple
)
```

### **Actividad 3. Formulario de preferencias**

Crea un formulario que permita recoger las preferencias de un usuario respecto a las actividades navideñas.

Debe incluir el nombre, correo electrónico, tipos de actividades favoritas, fecha preferida, turno de mañana o tarde, presupuesto máximo y observaciones.

Personaliza las etiquetas, los widgets y los textos de ayuda.

---

[Volver al índice](README.md) · [Siguiente bloque](04-validacion-y-errores.md) · [Bloque anterior](02-procesamiento-formularios-django.md)
