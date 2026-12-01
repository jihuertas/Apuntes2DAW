# 6. Creación, edición, eliminación y protección CSRF

[Inicio](README.md) · [Anterior](05-modelform.md) · [Siguiente](07-ficheros.md)

## Crear y editar
```python
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from .models import Evento
from .forms import EventoForm

def crear_evento(request):
    if request.method == "POST":
        formulario = EventoForm(request.POST)
        if formulario.is_valid():
            formulario.save()
            messages.success(request, "Evento creado.")
            return redirect("lista_eventos")
    else:
        formulario = EventoForm()
    return render(request, "evento_form.html", {"formulario": formulario})

def editar_evento(request, id):
    evento = get_object_or_404(Evento, pk=id)
    if request.method == "POST":
        formulario = EventoForm(request.POST, instance=evento)
        if formulario.is_valid():
            formulario.save()
            return redirect("lista_eventos")
    else:
        formulario = EventoForm(instance=evento)
    return render(request, "evento_form.html", {"formulario": formulario})
```

`instance` evita crear un registro nuevo al editar. `save(commit=False)` permite completar un objeto antes de guardarlo; si hay relaciones muchos a muchos, llama después a `save_m2m()`.

```python
# Si el modelo incluye un campo creador y el usuario está autenticado:
evento = formulario.save(commit=False)
evento.creador = request.user
evento.save()
formulario.save_m2m()
```

## Eliminar
```python
def eliminar_evento(request, id):
    evento = get_object_or_404(Evento, pk=id)
    if request.method == "POST":
        evento.delete()
        return redirect("lista_eventos")
    return render(request, "evento_confirmar.html", {"evento": evento})
```

```html
<p>¿Eliminar {{ evento.nombre }}?</p>
<form method="post">
    {% csrf_token %}
    <button>Confirmar</button>
</form>
```

Las vistas de escritura deben comprobar autenticación y permisos antes de modificar objetos. Estos ejemplos simplificados no incluyen todavía dichas comprobaciones.

## PRG y CSRF
Post/Redirect/Get: el navegador envía POST, Django guarda y redirige, el navegador solicita GET. Evita repetir el POST al recargar.

CSRF es la falsificación de peticiones entre sitios. `CsrfViewMiddleware` verifica las peticiones inseguras; incluye `{% csrf_token %}` en formularios POST internos. Si falta, puede producirse HTTP 403. No desactives la protección para resolverlo. CSRF no sustituye la autorización ni HTTPS.

## Actividad
Implementa CRUD, reutiliza la plantilla de edición y alta, añade permisos y comprueba el error 403 retirando temporalmente el token en desarrollo.

---

[Inicio](README.md) · [Anterior](05-modelform.md) · [Siguiente](07-ficheros.md)
