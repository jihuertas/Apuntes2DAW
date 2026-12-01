# Bloque 02. Procesamiento de formularios en Django

[← Índice de la unidad](README.md)

## 2.1. HttpRequest
Cada vista recibe un objeto `request` con información de la petición.

| Propiedad | Contenido |
|---|---|
| method | Método HTTP |
| GET | Parámetros de URL |
| POST | Datos del formulario |
| FILES | Archivos |
| user | Usuario |
| path | Ruta |
| headers | Cabeceras |

## 2.2. Búsqueda mediante GET
**views.py**
```python
from django.shortcuts import render
from .models import Evento

def buscar_eventos(request):
    nombre = request.GET.get("nombre", "")
    eventos = Evento.objects.all()
    if nombre:
        eventos = eventos.filter(nombre__icontains=nombre)
    return render(request, "buscar_eventos.html", {"eventos": eventos, "nombre": nombre})
```
**buscar_eventos.html**
```html
<form method="get">
    <input name="nombre" value="{{ nombre }}">
    <button>Buscar</button>
</form>
{% for evento in eventos %}
    <p>{{ evento.nombre }}</p>
{% empty %}
    <p>No se han encontrado eventos.</p>
{% endfor %}
```
**urls.py**
```python
from django.urls import path
from . import views
urlpatterns = [path("eventos/buscar/", views.buscar_eventos, name="buscar_eventos")]
```
## 2.3. POST
```python
def inscripcion(request):
    mensaje = ""
    if request.method == "POST":
        nombre = request.POST.get("nombre", "")
        email = request.POST.get("email", "")
        mensaje = f"Inscripción recibida de {nombre}"
    return render(request, "inscripcion.html", {"mensaje": mensaje})
```
Utiliza el formulario del bloque anterior y muestra `{{ mensaje }}`. Este ejemplo todavía no valida ni guarda los datos.

## 2.4. QueryDict
`request.POST["nombre"]` produce una excepción si no existe la clave; `request.POST.get("nombre", "")` devuelve un valor por defecto. GET y POST son objetos QueryDict que admiten varias entradas por clave.
```html
<input type="checkbox" name="actividades" value="concierto">
<input type="checkbox" name="actividades" value="teatro">
```
```python
actividades = request.POST.getlist("actividades")
```
El resultado puede ser `["concierto", "teatro"]`. Con `get()` solo recuperaríamos el último valor.

## 2.5. Limitaciones
El procesamiento manual exige convertir tipos, comprobar campos obligatorios, conservar datos y generar errores. La clase Form automatiza estas tareas.

## Actividad
Amplía el buscador con fecha y precio máximo. Permite combinar filtros y comprueba los tipos antes de consultar el ORM.

---

[← Anterior](01-formularios-html-get-post.md) | [Índice](README.md) | [Siguiente →](03-formularios-django-form.md)
