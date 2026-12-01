# Bloque 06. Gestión y presentación de errores

[← Índice de la unidad](README.md)

## 6.1. Recuperar errores
```python
if formulario.is_valid():
    print(formulario.cleaned_data)
else:
    print(formulario.errors)
    print(formulario.errors.get("email"))
    print(formulario.non_field_errors())
```
Los errores pueden pertenecer a un campo o al formulario completo.

## 6.2. Representación manual
```html
<form method="post">
    {% csrf_token %}
    {{ formulario.non_field_errors }}
    <div>{{ formulario.nombre.label_tag }} {{ formulario.nombre }} {{ formulario.nombre.errors }}</div>
    <div>{{ formulario.email.label_tag }} {{ formulario.email }} {{ formulario.email.errors }}</div>
    <button>Enviar</button>
</form>
```
## 6.3. Plantilla reutilizable
```html
<form method="post">
    {% csrf_token %}
    {{ formulario.non_field_errors }}
    {% for campo in formulario.hidden_fields %}
        {{ campo }} {{ campo.errors }}
    {% endfor %}
    {% for campo in formulario.visible_fields %}
        <div class="mb-3">
            {{ campo.label_tag }} {{ campo }}
            {% if campo.help_text %}<small>{{ campo.help_text }}</small>{% endif %}
            {% for error in campo.errors %}<div class="text-danger">{{ error }}</div>{% endfor %}
        </div>
    {% endfor %}
    <button>Enviar</button>
</form>
```
Las clases CSS son de Bootstrap. Conserva el formulario vinculado cuando falla is_valid; no lo reemplaces por uno vacío. Los archivos deberán seleccionarse nuevamente.

## 6.4. Mensajes
```python
from django.contrib import messages
# Después de completar correctamente la operación:
messages.success(request, "Inscripción realizada correctamente.")
return redirect("lista_eventos")
```
Niveles: success, error, warning, info y debug. En la plantilla base:
```html
{% for mensaje in messages %}
    <div class="mensaje {{ mensaje.tags }}">{{ mensaje }}</div>
{% endfor %}
```
Los mensajes son útiles después de redireccionar; los errores de campos deben permanecer en el formulario.

## Actividad
Personaliza la plantilla de inscripción para mostrar errores junto a cada campo, ayudas y mensajes de éxito. Comprueba que conserva los valores tras un error.

---

[← Anterior](05-validacion-de-formularios.md) | [Índice](README.md) | [Siguiente →](07-modelform.md)
