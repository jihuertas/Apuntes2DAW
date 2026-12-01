# Bloque 2. Procesamiento de formularios en Django

[Volver al índice](README.md)

## **4. Procesamiento de formularios en Django**

Django permite recuperar los datos enviados por el cliente mediante el objeto `request` que reciben las vistas.

### **4.1. El objeto HttpRequest**

Cada vez que un cliente realiza una petición, Django crea un objeto `HttpRequest` que contiene información sobre dicha petición.

| Propiedad         | Información                                  |
| ----------------- | -------------------------------------------- |
| `request.method`  | Método HTTP utilizado.                       |
| `request.GET`     | Parámetros de la URL.                        |
| `request.POST`    | Datos de formularios enviados mediante POST. |
| `request.FILES`   | Archivos enviados.                           |
| `request.user`    | Usuario asociado a la petición.              |
| `request.path`    | Ruta solicitada.                             |
| `request.headers` | Cabeceras HTTP.                              |

### **4.2. Recuperar información mediante GET**

Vamos a crear un formulario que permita buscar eventos por su nombre.

**Plantilla: buscar_eventos.html**

```
<h1>Buscar eventos</h1>

<form method="get">

    <input type="text" name="nombre" 
           placeholder="Nombre del evento"
           value="{{ nombre }}">

    <button type="submit">Buscar</button>

</form>

{% for evento in eventos %}

    <p>{{ evento.nombre }}</p>

{% empty %}

    <p>No se han encontrado eventos.</p>

{% endfor %}
```

**Vista: views.py**

```
from django.shortcuts import render
from .models import Evento


def buscar_eventos(request):

    nombre = request.GET.get("nombre", "")

    eventos = Evento.objects.all()

    if nombre:
        eventos = eventos.filter(nombre__icontains=nombre)

    contexto = {
        "eventos": eventos,
        "nombre": nombre,
    }

    return render(request, "buscar_eventos.html", contexto)
```

**URL: urls.py**

```
from django.urls import path
from . import views

urlpatterns = [
    path("eventos/buscar/", views.buscar_eventos, name="buscar_eventos"),
]
```

La expresión:

```
request.GET.get("nombre", "")
```

recupera el parámetro `nombre` enviado por el usuario. Si no existe, devuelve una cadena vacía.

A continuación, utilizamos el ORM de Django para filtrar los eventos:

```
Evento.objects.filter(nombre__icontains=nombre)
```

### **4.3. Recuperar información mediante POST**

Vamos a crear un formulario sencillo que permita registrar una inscripción.

**Plantilla: inscripcion.html**

```
<h1>Realizar inscripción</h1>

<form method="post">

    {% csrf_token %}

    <label>Nombre:</label>
    <input type="text" name="nombre" required>

    <label>Correo electrónico:</label>
    <input type="email" name="email" required>

    <button type="submit">Enviar</button>

</form>

{% if mensaje %}
    <p>{{ mensaje }}</p>
{% endif %}
```

**Vista: views.py**

```
def inscripcion(request):

    mensaje = ""

    if request.method == "POST":

        nombre = request.POST.get("nombre", "")
        email = request.POST.get("email", "")

        mensaje = f"Inscripción recibida de {nombre}"

    return render(request, "inscripcion.html", {
        "mensaje": mensaje
    })
```

En este ejemplo, los datos se recuperan, pero todavía no se validan en el servidor ni se almacenan en la base de datos.

### **4.4. Diferencia entre acceder mediante corchetes y get()**

Podemos recuperar un dato de dos formas:

```
nombre = request.POST["nombre"]
```

```
nombre = request.POST.get("nombre", "")
```

La primera produce una excepción si el parámetro no existe. La segunda permite establecer un valor por defecto.

### **4.5. Recuperar campos con varios valores**

Cuando varios campos tienen el mismo atributo `name`, podemos utilizar el método `getlist()`.

```
<input type="checkbox" name="actividades" value="concierto">
<input type="checkbox" name="actividades" value="teatro">
<input type="checkbox" name="actividades" value="taller">
```

```
actividades = request.POST.getlist("actividades")
```

Resultado posible:

```
["concierto", "taller"]
```

Los objetos `request.GET` y `request.POST` son instancias de `QueryDict`, una estructura de Django que permite almacenar varios valores asociados a una misma clave.

### **4.6. Limitaciones del procesamiento manual**

Si utilizamos exclusivamente formularios HTML y recuperamos manualmente sus valores, tendremos que encargarnos de comprobar los campos obligatorios, convertir los tipos de datos, validar correos electrónicos, generar mensajes de error y recuperar los valores introducidos cuando se produzca un error.

Django proporciona un sistema de formularios que automatiza gran parte de estas tareas.

### **Actividad 2. Buscador avanzado de eventos**

Amplía el buscador anterior para permitir filtrar los eventos por nombre, fecha y precio máximo.

Los filtros deberán poder utilizarse de forma independiente o simultánea. Utiliza los campos equivalentes de los modelos de la UT4 y comprueba que los parámetros recibidos son válidos antes de realizar las consultas.

---

[Volver al índice](README.md) · [Siguiente bloque](03-form-campos-widgets.md) · [Bloque anterior](01-formularios-html-get-post.md)
