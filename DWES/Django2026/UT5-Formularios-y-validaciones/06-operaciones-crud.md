# Bloque 6. Creación, modificación y eliminación de registros

[Volver al índice](README.md)

## **10. Procesamiento y almacenamiento de la información**

### **10.1. Crear un registro mediante ModelForm**

Los formularios asociados a modelos disponen del método `save()`, que permite almacenar los datos directamente en la base de datos.

```
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import EventoForm


def crear_evento(request):

    if request.method == "POST":

        formulario = EventoForm(request.POST)

        if formulario.is_valid():

            evento = formulario.save()

            messages.success(
                request,
                "Evento creado correctamente."
            )

            return redirect("lista_eventos")

    else:

        formulario = EventoForm()

    return render(request, "evento_form.html", {
        "formulario": formulario,
        "titulo": "Crear evento"
    })
```

La instrucción:

```
evento = formulario.save()
```

crea una instancia del modelo `Evento` y la almacena en la base de datos.

### **10.2. Guardar información adicional: commit=False**

En ocasiones, necesitamos completar la información del modelo antes de almacenarlo.

Supongamos que nuestro modelo dispone de un campo `creador` asociado al usuario que ha creado el evento, pero no queremos que dicho campo aparezca en el formulario.

```python
evento = formulario.save(commit=False)

evento.creador = request.user

evento.save()
```

`commit=False` crea la instancia del modelo sin guardarla todavía en la base de datos.

```mermaid
flowchart LR
    A["<b>Formulario</b><br/>Datos validados"]
    B["<b>Objeto Evento</b><br/>Aún sin guardar"]
    C["<b>Base de datos</b><br/>Registro guardado"]

    A -->|"save(commit=False)"| B
    B -->|"evento.save()"| C
```

> **Podemos completar el objeto antes de guardarlo.**


Si el formulario contiene relaciones `ManyToManyField`, después de guardar el objeto debemos ejecutar:

```
formulario.save_m2m()
```

Esto es necesario cuando utilizamos `commit=False` porque las relaciones necesitan que el objeto exista previamente en la base de datos.

### **10.3. Modificar un registro existente**

Para editar un registro debemos recuperar previamente el objeto y asociarlo al formulario mediante el parámetro `instance`.

```
from django.shortcuts import get_object_or_404


def editar_evento(request, id):

    evento = get_object_or_404(Evento, pk=id)

    if request.method == "POST":

        formulario = EventoForm(
            request.POST,
            instance=evento
        )

        if formulario.is_valid():

            formulario.save()

            messages.success(
                request,
                "Evento actualizado correctamente."
            )

            return redirect("lista_eventos")

    else:

        formulario = EventoForm(instance=evento)

    return render(request, "evento_form.html", {
        "formulario": formulario,
        "titulo": "Editar evento"
    })
```

La diferencia fundamental entre crear y modificar un registro es la utilización de `instance`.

```
# Crear un nuevo registro

EventoForm(request.POST)
```

```
# Modificar un registro existente

EventoForm(request.POST, instance=evento)
```

Si olvidamos indicar `instance` al editar un registro, podemos terminar creando un nuevo registro en lugar de modificar el existente.

### **10.4. Reutilización de plantillas**

Podemos utilizar una misma plantilla para crear y editar eventos.

**evento_form.html**

```
<h1>{{ titulo }}</h1>

<form method="post">

    {% csrf_token %}

    {{ formulario.as_p }}

    <button type="submit">Guardar</button>

    <a href="{% url 'lista_eventos' %}">
        Cancelar
    </a>

</form>
```

De esta forma, evitamos duplicar código HTML.

### **10.5. Eliminar registros mediante formularios**

Para eliminar un registro debemos utilizar POST y solicitar una confirmación al usuario.

```
def eliminar_evento(request, id):

    evento = get_object_or_404(Evento, pk=id)

    if request.method == "POST":

        evento.delete()

        messages.success(
            request,
            "Evento eliminado correctamente."
        )

        return redirect("lista_eventos")

    return render(request, "evento_confirmar.html", {
        "evento": evento
    })
```

**evento_confirmar.html**

```
<h1>Eliminar evento</h1>

<p>
    ¿Estás seguro de que deseas eliminar
    el evento {{ evento.nombre }}?
</p>

<form method="post">

    {% csrf_token %}

    <button type="submit">
        Confirmar eliminación
    </button>

    <a href="{% url 'lista_eventos' %}">
        Cancelar
    </a>

</form>
```

En una aplicación real, las vistas de creación, modificación y eliminación deben comprobar también que el usuario tiene los permisos necesarios.

### **10.6. Patrón Post/Redirect/Get (PRG)**

Después de procesar correctamente un formulario POST, es recomendable realizar una redirección en lugar de devolver directamente una plantilla.

| Paso | Intercambio | Resultado |
| --- | --- | --- |
| 1 | El navegador envía un POST a Django. | La vista valida y guarda los datos. |
| 2 | Django devuelve una redirección. | El navegador recibe la URL de destino. |
| 3 | El navegador solicita el destino con GET. | Django devuelve la página que se puede recargar. |

Este patrón evita que, al actualizar la página desde el navegador, se vuelva a enviar el formulario y se repita accidentalmente la operación.

### **Actividad 5. CRUD completo de eventos**

Implementa las funcionalidades de listado, creación, consulta, modificación y eliminación de eventos utilizando los modelos de la UT4.

Reutiliza la plantilla de creación y edición, incorpora validaciones personalizadas, muestra mensajes de confirmación y aplica el patrón Post/Redirect/Get.

---

## **11. Protección CSRF**

### **11.1. ¿Qué es CSRF?**

CSRF significa *Cross-Site Request Forgery* o falsificación de peticiones entre sitios.

Es un tipo de ataque en el que una página externa intenta provocar que el navegador de un usuario realice una operación no deseada en otra aplicación en la que tiene una sesión iniciada.

Por ejemplo, un usuario que tiene iniciada una sesión en nuestra aplicación podría visitar una página maliciosa que intentase enviar una petición para modificar sus datos.

### **11.2. Protección mediante tokens**

Django incorpora un mecanismo de protección basado en tokens CSRF.

```mermaid
flowchart TD
    A["Django renderiza el formulario con el token"]
    B["El navegador envía los datos y el token en el POST"]
    C{"¿La petición supera las comprobaciones CSRF?"}
    A --> B --> C
    C -->|Sí| D["La vista recibe la petición"]
    C -->|No| E["Django devuelve HTTP 403"]
```

### **11.3. Utilización en Django**

Para proteger un formulario POST debemos incluir:

```
{% csrf_token %}
```

Por ejemplo:

```
<form method="post">

    {% csrf_token %}

    {{ formulario.as_p }}

    <button type="submit">Guardar</button>

</form>
```

Django generará un campo oculto similar al siguiente:

```
<input type="hidden"
       name="csrfmiddlewaretoken"
       value="TOKEN_GENERADO_POR_DJANGO">
```

La protección se realiza mediante el middleware:

```
django.middleware.csrf.CsrfViewMiddleware
```

Este middleware está incluido normalmente en la configuración inicial de Django.

### **11.4. Error CSRF verification failed**

Si enviamos un formulario POST sin incluir correctamente el token CSRF, Django puede devolver un error HTTP 403.

No debemos solucionar este problema desactivando la protección CSRF.

### **11.5. CSRF, autenticación y autorización**

Son mecanismos diferentes y complementarios.

| Mecanismo     | Finalidad                                              |
| ------------- | ------------------------------------------------------ |
| Autenticación | Identificar al usuario.                                |
| Autorización  | Comprobar qué operaciones puede realizar.              |
| CSRF          | Proteger frente a determinadas peticiones no deseadas. |
| Validación    | Comprobar que los datos recibidos son correctos.       |
| HTTPS         | Proteger la información durante la transmisión.        |

### **Actividad 6. Experimentación con CSRF**

En el entorno de desarrollo, elimina temporalmente la etiqueta `csrf_token` de un formulario POST. Intenta enviarlo, observa el error generado por Django y explica por qué se produce.

Finalmente, restaura la etiqueta y comprueba que el formulario funciona correctamente.

---

[Volver al índice](README.md) · [Siguiente bloque](07-carga-de-ficheros.md) · [Bloque anterior](05-modelform.md)
