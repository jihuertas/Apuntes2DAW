# 2. Procesamiento de formularios en Django

[Inicio](README.md) · [Anterior](01-formularios-html.md) · [Siguiente](03-form.md)

## HttpRequest
`request.method` identifica el método; `request.GET` y `request.POST` contienen parámetros; `request.FILES` contiene archivos. GET y POST son objetos QueryDict.

```python
from django.shortcuts import render
from .models import Evento

def buscar_eventos(request):
    nombre = request.GET.get("nombre", "")
    eventos = Evento.objects.all()
    if nombre:
        eventos = eventos.filter(nombre__icontains=nombre)
    return render(request, "buscar.html", {"eventos": eventos, "nombre": nombre})
```

```html
<form method="get">
    <input name="nombre" value="{{ nombre }}">
    <button>Buscar</button>
</form>
{% for evento in eventos %}
    <p>{{ evento.nombre }}</p>
{% empty %}
    <p>No hay resultados.</p>
{% endfor %}
```

## Procesamiento POST
```python
def inscripcion(request):
    mensaje = ""
    if request.method == "POST":
        nombre = request.POST.get("nombre", "")
        mensaje = f"Solicitud recibida de {nombre}"
    return render(request, "inscripcion.html", {"mensaje": mensaje})
```

```html
<form method="post">
    {% csrf_token %}
    <input name="nombre" required>
    <button>Enviar</button>
</form>
{{ mensaje }}
```

Este ejemplo todavía no valida ni guarda datos. `get()` admite un valor por defecto; los corchetes producen una excepción si falta la clave. `getlist()` recupera múltiples valores de un mismo nombre.

## Actividad
Amplía el buscador con fecha y precio máximo, comprobando los tipos antes de consultar el ORM.


## Fundamentos: ciclo de la vista

La vista recibe un objeto HttpRequest y debe devolver un HttpResponse. Los parámetros de consulta pueden existir incluso en una petición POST. `request.POST` recoge datos de formularios, no cualquier cuerpo JSON. Los valores recibidos son cadenas, aunque el control HTML sea numérico.

```python
nombre = request.GET.get("nombre", "").strip()
categorias = request.GET.getlist("categoria")
```

Si la URL contiene `?categoria=teatro&categoria=taller`, `getlist()` devuelve ambas opciones; `get()` devuelve la última. QueryDict es normalmente inmutable; utiliza `copy()` si necesitas modificar una copia.

### Filtrado progresivo con el ORM

```python
from decimal import Decimal, InvalidOperation
from datetime import date
from django.shortcuts import render
from .models import Evento

def buscar_eventos(request):
    eventos = Evento.objects.all()
    errores = []
    nombre = request.GET.get("nombre", "").strip()
    precio = request.GET.get("precio", "")
    fecha = request.GET.get("fecha", "")
    if nombre:
        eventos = eventos.filter(nombre__icontains=nombre)
    if precio:
        try:
            limite = Decimal(precio)
            if not limite.is_finite() or limite < 0:
                raise ValueError()
            eventos = eventos.filter(precio__lte=limite)
        except (InvalidOperation, ValueError):
            errores.append("Precio incorrecto")
    if fecha:
        try:
            eventos = eventos.filter(fecha=date.fromisoformat(fecha))
        except ValueError:
            errores.append("Fecha incorrecta")
    return render(request, "buscar.html", {
        "eventos": eventos, "errores": errores,
        "nombre": nombre, "precio": precio, "fecha": fecha,
    })
```

```html
<form method="get">
    <input name="nombre" value="{{ nombre }}">
    <input type="number" step="0.01" name="precio" value="{{ precio }}">
    <input type="date" name="fecha" value="{{ fecha }}">
    <button>Buscar</button>
</form>
{% for error in errores %}<p>{{ error }}</p>{% endfor %}
{% for evento in eventos %}<p>{{ evento }}</p>{% endfor %}
```

En `urls.py` de la aplicación registra `path("buscar/", views.buscar_eventos, name="buscar_eventos")`. La plantilla conserva los filtros para que el usuario pueda modificarlos. Los filtros se acumulan mediante AND. El ejemplo muestra por qué la conversión y la validación manual se vuelven repetitivas; en el siguiente bloque delegaremos ese trabajo en Django Forms.

### Pruebas y errores frecuentes

Prueba una URL sin parámetros, una búsqueda sin coincidencias, un precio negativo y una fecha imposible. No uses `request.POST` para leer un buscador GET ni conviertas directamente con `int()` sin contemplar entradas inválidas. No construyas consultas SQL concatenando texto recibido del navegador.


---

[Inicio](README.md) · [Anterior](01-formularios-html.md) · [Siguiente](03-form.md)
