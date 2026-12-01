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

---

[Inicio](README.md) · [Anterior](01-formularios-html.md) · [Siguiente](03-form.md)
