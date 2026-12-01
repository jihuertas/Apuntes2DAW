# Bloque 08. Procesamiento y almacenamiento de información

[← Índice de la unidad](README.md)

## 8.1. Crear y editar
```python
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from .models import Evento
from .forms import EventoForm

def crear_evento(request):
    if request.method == "POST":
        formulario = EventoForm(request.POST)
        if formulario.is_valid():
            evento = formulario.save()
            messages.success(request, "Evento creado correctamente.")
            return redirect("lista_eventos")
    else:
        formulario = EventoForm()
    return render(request, "evento_form.html", {"formulario": formulario, "titulo": "Crear evento"})

def editar_evento(request, id):
    evento = get_object_or_404(Evento, pk=id)
    if request.method == "POST":
        formulario = EventoForm(request.POST, instance=evento)
        if formulario.is_valid():
            formulario.save()
            messages.success(request, "Evento actualizado correctamente.")
            return redirect("lista_eventos")
    else:
        formulario = EventoForm(instance=evento)
    return render(request, "evento_form.html", {"formulario": formulario, "titulo": "Editar evento"})
```
`instance` identifica el objeto existente. Sin él se podría crear un registro nuevo. Define las rutas y el listado correspondiente.

## 8.2. commit=False
Si el modelo tiene un campo creador, podemos completarlo sin exponerlo en el formulario (requiere usuario autenticado):
```python
evento = formulario.save(commit=False)
evento.creador = request.user
evento.save()
formulario.save_m2m()  # Si existen relaciones muchos a muchos
```
Las relaciones necesitan un objeto guardado previamente.

## 8.3. Plantilla compartida
```html
<h1>{{ titulo }}</h1>
<form method="post">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Guardar</button>
    <a href="{% url 'lista_eventos' %}">Cancelar</a>
</form>
```
## 8.4. Eliminar
```python
def eliminar_evento(request, id):
    evento = get_object_or_404(Evento, pk=id)
    if request.method == "POST":
        evento.delete()
        messages.success(request, "Evento eliminado correctamente.")
        return redirect("lista_eventos")
    return render(request, "evento_confirmar.html", {"evento": evento})
```
```html
<p>¿Eliminar {{ evento.nombre }}?</p>
<form method="post">{% csrf_token %}<button>Confirmar eliminación</button></form>
<a href="{% url 'lista_eventos' %}">Cancelar</a>
```
> [!IMPORTANT]
> Las vistas son ejemplos didácticos. Antes de desplegarlas, comprueba autenticación y permisos de creación, edición y eliminación, incluido el acceso a cada objeto.

## 8.5. Post/Redirect/Get
```mermaid
sequenceDiagram
 participant N as Navegador
 participant D as Django
 N->>D: POST formulario
 D->>D: Validar y guardar
 D-->>N: 302 redirección
 N->>D: GET listado
 D-->>N: 200 HTML
```
Evita repetir el POST al recargar la página, aunque no garantiza por sí solo que no existan solicitudes duplicadas.

## Actividad
Implementa el CRUD de eventos de UT4 con plantilla compartida, validaciones, permisos y mensajes.

---

[← Anterior](07-modelform.md) | [Índice](README.md) | [Siguiente →](09-proteccion-csrf.md)
