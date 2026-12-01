# Bloque 4. Validación de datos y gestión de errores

[Volver al índice](README.md)

## **7. Validación de formularios**

### **7.1. ¿Qué es la validación?**

La validación es el proceso mediante el cual comprobamos que los datos introducidos por el usuario cumplen las condiciones necesarias para ser procesados.

Por ejemplo, en una inscripción podemos necesitar comprobar que:

- El correo electrónico tiene un formato correcto.
- El número de asistentes está comprendido entre 1 y 5.
- La fecha seleccionada no ha pasado.
- El usuario ha aceptado las condiciones.
- Existen plazas disponibles.

Django proporciona distintos niveles de validación.

### **7.2. Validación mediante los parámetros de los campos**

La forma más sencilla consiste en utilizar las restricciones que ofrecen los propios campos.

```
class InscripcionForm(forms.Form):

    nombre = forms.CharField(
        min_length=3,
        max_length=100
    )

    email = forms.EmailField()

    asistentes = forms.IntegerField(
        min_value=1,
        max_value=5
    )
```

No es necesario escribir código adicional para comprobar estas restricciones.

### **7.3. Validadores**

Los validadores son funciones que reciben un valor y comprueban si es válido.

Si el valor no es correcto, deben lanzar una excepción `ValidationError`.

Django incluye numerosos validadores en el módulo `django.core.validators`.

```
from django.core.validators import (
    MinValueValidator,
    MaxValueValidator,
    RegexValidator
)
```

Ejemplo de utilización:

```
telefono = forms.CharField(
    validators=[
        RegexValidator(
            regex=r"^[0-9]{9}$",
            message="Introduce un teléfono de 9 cifras."
        )
    ]
)
```

### **7.4. Creación de validadores personalizados**

Podemos definir nuestras propias funciones de validación.

Por ejemplo, queremos impedir que se introduzcan fechas anteriores a la fecha actual.

```
from django.core.exceptions import ValidationError
from django.utils import timezone


def validar_fecha_futura(valor):

    if valor < timezone.localdate():

        raise ValidationError(
            "La fecha no puede ser anterior a hoy."
        )
```

A continuación, podemos utilizar el validador en cualquier formulario.

```
fecha = forms.DateField(
    validators=[validar_fecha_futura]
)
```

Una de las principales ventajas de los validadores es su reutilización. Podemos almacenarlos en un archivo `validators.py` y utilizarlos desde diferentes formularios e incluso desde los modelos.

### **7.5. Validación personalizada de un campo: clean_campo()**

Cuando necesitamos realizar una validación específica de un campo, podemos definir un método con el siguiente nombre:

```
clean_nombre_del_campo()
```

Por ejemplo, queremos que el correo electrónico pertenezca a un dominio determinado.

```
class InscripcionForm(forms.Form):

    email = forms.EmailField()

    def clean_email(self):

        email = self.cleaned_data["email"]

        if not email.lower().endswith("@example.com"):

            raise forms.ValidationError(
                "Debes utilizar el correo autorizado."
            )

        return email
```

Este método debe devolver el valor validado.

También podemos aprovecharlo para normalizar la información.

```
def clean_nombre(self):

    nombre = self.cleaned_data["nombre"]

    return nombre.strip().title()
```

### **7.6. Validación de varios campos: clean()**

En ocasiones, la validez de un campo depende del valor de otro campo.

Por ejemplo, la fecha de finalización de un evento no puede ser anterior a la fecha de inicio.

```
class PeriodoForm(forms.Form):

    fecha_inicio = forms.DateField()

    fecha_fin = forms.DateField()

    def clean(self):

        cleaned_data = super().clean()

        inicio = cleaned_data.get("fecha_inicio")
        fin = cleaned_data.get("fecha_fin")

        if inicio and fin and fin < inicio:

            raise forms.ValidationError(
                "La fecha de finalización no puede "
                "ser anterior a la de inicio."
            )

        return cleaned_data
```

Utilizamos `super().clean()` para conservar el comportamiento de validación de la clase padre.

### **7.7. Asociar un error a un campo concreto**

El método `clean()` genera normalmente errores generales del formulario.

Si queremos asociar un error a un campo concreto, podemos utilizar `add_error()`.

```
def clean(self):

    cleaned_data = super().clean()

    inicio = cleaned_data.get("fecha_inicio")
    fin = cleaned_data.get("fecha_fin")

    if inicio and fin and fin < inicio:

        self.add_error(
            "fecha_fin",
            "Debe ser posterior o igual a la fecha de inicio."
        )

    return cleaned_data
```

### **7.8. Orden de ejecución de las validaciones**

| Orden | Método | Qué hace |
| --- | --- | --- |
| 1 | `to_python()` | Convierte el valor recibido al tipo de Python correspondiente. |
| 2 | `validate()` | Aplica las comprobaciones propias del campo. |
| 3 | `run_validators()` | Ejecuta los validadores del campo. |
| 4 | `clean_<campo>()` | Aplica las reglas específicas de ese campo si las comprobaciones anteriores pasan. |
| 5 | `Form.clean()` | Ejecuta la validación del formulario y permite comparar campos. |

Las primeras cuatro fases se aplican a cada campo. La última se aplica al formulario completo. ModelForm incorpora además validaciones del modelo.

### **7.9. ¿Qué mecanismo de validación debemos utilizar?**

| Situación                                      | Mecanismo recomendado               |
| ---------------------------------------------- | ----------------------------------- |
| Campo obligatorio                              | `required=True`                     |
| Longitud máxima                                | `max_length`                        |
| Número dentro de un intervalo                  | `min_value` y `max_value`           |
| Validación reutilizable                        | Validador personalizado             |
| Validación específica de un campo              | `clean_campo()`                     |
| Comparación de varios campos                   | `clean()`                           |
| Asociar un error a un campo                    | `add_error()`                       |
| Garantizar una restricción en la base de datos | Restricciones del modelo y de la BD |


### **Actividad 4. Validación de una inscripción**

Amplía el formulario de inscripción para comprobar que el nombre contiene al menos tres caracteres, el teléfono tiene nueve cifras, la fecha no ha pasado y el número de asistentes está comprendido entre 1 y 5.

Crea al menos un validador reutilizable, un método `clean_campo()` y un método `clean()` que compruebe una condición que dependa de varios campos.

---

## **8. Gestión y presentación de errores**

### **8.1. Recuperación de errores**

Cuando un formulario no es válido, podemos consultar los errores mediante:

```
formulario.errors
```

Por ejemplo:

```
if formulario.is_valid():

    print(formulario.cleaned_data)

else:

    print(formulario.errors)
```

Podemos recuperar los errores asociados a un campo concreto:

```
formulario.errors.get("email")
```

O los errores generales del formulario:

```
formulario.non_field_errors()
```

### **8.2. Representación manual de formularios**

Hasta ahora hemos utilizado:

```
{{ formulario.as_p }}
```

Sin embargo, en aplicaciones reales necesitaremos controlar cómo se representa cada campo.

```
<form method="post">

    {% csrf_token %}

    {{ formulario.non_field_errors }}

    <div>

        {{ formulario.nombre.label_tag }}

        {{ formulario.nombre }}

        {{ formulario.nombre.errors }}

    </div>

    <div>

        {{ formulario.email.label_tag }}

        {{ formulario.email }}

        {{ formulario.email.errors }}

    </div>

    <button type="submit">Enviar</button>

</form>
```

### **8.3. Recorrer dinámicamente los campos**

Podemos evitar repetir código utilizando un bucle en la plantilla.

```
<form method="post">

    {% csrf_token %}

    {{ formulario.non_field_errors }}

    {% for campo in formulario.hidden_fields %}
        {{ campo }}
        {{ campo.errors }}
    {% endfor %}

    {% for campo in formulario.visible_fields %}

        <div class="mb-3">

            {{ campo.label_tag }}

            {{ campo }}

            {% if campo.help_text %}
                <small>{{ campo.help_text }}</small>
            {% endif %}

            {% for error in campo.errors %}
                <div class="text-danger">
                    {{ error }}
                </div>
            {% endfor %}

        </div>

    {% endfor %}

    <button type="submit">Enviar</button>

</form>
```

Las clases CSS utilizadas en este ejemplo corresponden a Bootstrap.

### **8.4. Mantener los datos introducidos**

Una de las ventajas de utilizar formularios de Django es que, cuando existen errores, el usuario no tiene que volver a introducir toda la información.

Esto se consigue devolviendo a la plantilla el mismo formulario vinculado:

```
formulario = InscripcionForm(request.POST)
```

Un error habitual consiste en crear un nuevo formulario vacío después de comprobar que los datos son incorrectos.

```
# Incorrecto: se pierden los datos y los errores

if not formulario.is_valid():

    formulario = InscripcionForm()
```

### **8.5. Framework de mensajes de Django**

Django incorpora un sistema de mensajes que permite informar al usuario del resultado de una operación.

```
from django.contrib import messages
```

Los principales niveles son:

| Método               | Finalidad                          |
| -------------------- | ---------------------------------- |
| `messages.success()` | Operación realizada correctamente. |
| `messages.error()`   | Error durante una operación.       |
| `messages.warning()` | Advertencia.                       |
| `messages.info()`    | Información general.               |
| `messages.debug()`   | Información de depuración.         |

Ejemplo:

```
if formulario.is_valid():

    messages.success(
        request,
        "La inscripción se ha realizado correctamente."
    )

    return redirect("lista_eventos")
```

En nuestra plantilla base podemos mostrar los mensajes:

```
{% if messages %}

    {% for mensaje in messages %}

        <div class="mensaje {{ mensaje.tags }}">
            {{ mensaje }}
        </div>

    {% endfor %}

{% endif %}
```

Los mensajes son especialmente útiles cuando realizamos una redirección después de procesar un formulario.

---

[Volver al índice](README.md) · [Siguiente bloque](05-modelform.md) · [Bloque anterior](03-form-campos-widgets.md)
