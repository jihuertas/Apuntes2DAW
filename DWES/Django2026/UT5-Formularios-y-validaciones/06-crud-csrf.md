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


## Fundamentos: persistencia y seguridad

Crear y editar comparten formulario y plantilla. La diferencia esencial es `instance`: sin ella se crea una nueva instancia; con ella se actualiza la existente. En GET de edición se carga la instancia para mostrar sus valores y en POST se vuelve a pasar para guardar sobre el mismo registro.

```html
<form method="post">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button type="submit">Guardar</button>
    <a href="{% url 'lista_eventos' %}">Cancelar</a>
</form>
```

### Rutas de ejemplo

```python
from django.urls import path
from . import views

urlpatterns = [
    path("crear/", views.crear_evento, name="crear_evento"),
    path("<int:pk>/editar/", views.editar_evento, name="editar_evento"),
    path("<int:pk>/eliminar/", views.eliminar_evento, name="eliminar_evento"),
]
```

Adapta los nombres a las funciones de tu proyecto. `get_object_or_404()` devuelve HTTP 404 si no existe el registro, pero no comprueba por sí solo la autorización. Para restringir la edición a propietarios, si existe el campo creador, filtra el queryset por `creador=request.user` y exige autenticación. Para gestión administrativa, utiliza permisos de Django apropiados.

### Post/Redirect/Get

Tras un POST válido, redirigir a una página GET evita que una recarga normal vuelva a enviar el formulario. Ante errores no se redirige: se renderiza el formulario vinculado. El patrón no garantiza por sí solo que dos peticiones simultáneas no dupliquen una operación.

### CSRF explicado

Un sitio externo podría intentar enviar una petición al servidor donde el usuario ya tiene sesión iniciada. El navegador puede adjuntar credenciales automáticamente. Django utiliza un secreto CSRF y comprueba el token y las condiciones de origen pertinentes para peticiones inseguras. `{% csrf_token %}` genera el campo oculto en la plantilla. No desactives CsrfViewMiddleware para resolver un 403. CSRF no sustituye autenticación, autorización, HTTPS ni protección contra XSS.

### Complementario: guardado diferido

Si necesitas asignar atributos controlados por el servidor, usa `save(commit=False)`, modifica la instancia y llama a `save()`. Si hay relaciones muchos a muchos incluidas en el formulario, llama después a `save_m2m()`; requieren que la instancia tenga clave primaria. No permitas que el cliente elija arbitrariamente el propietario.

### Práctica y comprobaciones

Crea un evento, anota su pk, edítalo y verifica que conserva la pk y que no aumenta el número de registros. Prueba cancelar una eliminación, confirmar mediante POST y recargar tras guardar. Comprueba que una petición sin token es rechazada y que un usuario sin permiso no puede modificar un registro ajeno.


---

[Inicio](README.md) · [Anterior](05-modelform.md) · [Siguiente](07-ficheros.md)
