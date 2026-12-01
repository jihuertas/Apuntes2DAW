# Bloque 12. Validación en cliente y servidor

[← Índice de la unidad](README.md)

## 12.1. HTML5
```html
<input type="email" name="email" required>
<input type="number" name="asistentes" min="1" max="5" required>
<input name="nombre" minlength="3" maxlength="100">
```
El navegador detecta errores antes de enviar la petición, mejorando la experiencia de usuario.

## 12.2. JavaScript
```html
<form id="reserva" method="post">
    {% csrf_token %}
    <input type="number" id="asistentes" name="asistentes" min="1" max="5" required>
    <button>Reservar</button>
</form>
<script>
const formulario = document.getElementById("reserva");
formulario.addEventListener("submit", function(evento) {
    const asistentes = Number(document.getElementById("asistentes").value);
    if (!Number.isInteger(asistentes) || asistentes < 1 || asistentes > 5) {
        evento.preventDefault();
        alert("Indica entre 1 y 5 asistentes.");
    }
});
</script>
```
## 12.3. Servidor
```python
if formulario.is_valid():
    formulario.save()  # Si es ModelForm
```
| Característica | Cliente | Servidor |
|---|---|---|
| Lugar | Navegador | Servidor |
| Tecnología | HTML/JS | Python/Django |
| Respuesta inmediata | Sí | Requiere petición |
| Acceso a BD | No directamente | Sí |
| Manipulable por usuario | Sí | No directamente |

```mermaid
flowchart TD
 A[HTML y JavaScript: experiencia de usuario] --> B[Django: validación obligatoria]
 B --> C[Base de datos: integridad]
```
> [!IMPORTANT]
> Nunca confíes exclusivamente en el navegador. El usuario puede modificar HTML, desactivar JavaScript o enviar peticiones directamente.

## Actividad
Elimina el atributo max de un campo numérico desde las herramientas del navegador. Envía un valor superior y verifica que Django lo rechaza.

---

[← Anterior](11-formularios-dinamicos.md) | [Índice](README.md) | [Siguiente →](13-reutilizacion-de-codigo.md)
