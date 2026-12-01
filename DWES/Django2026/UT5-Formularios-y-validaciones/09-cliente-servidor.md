# 9. Validación en cliente y servidor

[Inicio](README.md) · [Anterior](08-dinamicos.md) · [Siguiente](10-librerias.md)

## Validación HTML5
```html
<input type="email" name="email" required>
<input type="number" name="asistentes" min="1" max="5" required>
```
## JavaScript
```html
<form id="reserva" method="post">
    {% csrf_token %}
    <input id="asistentes" name="asistentes" type="number" min="1" max="5" required>
    <button>Reservar</button>
</form>
<script>
document.getElementById("reserva").addEventListener("submit", function(e) {
    const n = Number(document.getElementById("asistentes").value);
    if (!Number.isInteger(n) || n < 1 || n > 5) {
        e.preventDefault();
        alert("Indica entre 1 y 5 asistentes.");
    }
});
</script>
```
## Servidor
```python
asistentes = forms.IntegerField(min_value=1, max_value=5)
```
La validación del cliente mejora la experiencia, pero puede ser manipulada. La validación del servidor es imprescindible. Las restricciones de base de datos complementan la validación.

## Actividad
Elimina el atributo max con las herramientas de desarrollo e intenta enviar 10 asistentes. Comprueba que Django rechaza el dato.

---

[Inicio](README.md) · [Anterior](08-dinamicos.md) · [Siguiente](10-librerias.md)
