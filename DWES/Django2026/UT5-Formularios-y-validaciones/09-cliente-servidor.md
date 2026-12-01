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


## Fundamentos: dos capas con responsabilidades diferentes

| Regla | Cliente | Servidor |
|---|---|---|
| Correo con formato correcto | type=email | EmailField |
| Número entre 1 y 5 | min y max | IntegerField |
| Fecha posterior a hoy | JavaScript | Validador Python |
| Evento disponible | Información orientativa | Consulta y regla de negocio |
| Permiso para editar | Ocultar botón | Autorización en vista |

HTML5 permite comprobaciones inmediatas sin enviar una petición. JavaScript permite reglas que dependen de varios controles y actualizaciones de interfaz. Ambas capas se ejecutan en un entorno que controla el usuario. Una petición puede construirse sin utilizar el formulario original.

### Experimento guiado

1. Abre el formulario de inscripción y prueba introducir seis asistentes.
2. Observa el mensaje del navegador.
3. Desde el inspector elimina el atributo max y, si existe, la comprobación JavaScript (o utiliza un formulario de prueba sin ella).
4. Envía el valor seis manteniendo el token CSRF.
5. Verifica que Django devuelve un error y no procesa la inscripción.

El atributo `novalidate` en el formulario desactiva la validación HTML nativa, no las reglas Python ni necesariamente los manejadores JavaScript. Puede ser útil temporalmente para observar los errores de Django.

### Complementario: integridad y concurrencia

Comprobar el aforo en clean() ofrece un mensaje útil, pero dos usuarios podrían superar el aforo simultáneamente. La operación definitiva debe proteger la integridad con transacciones y mecanismos apropiados a la base de datos. Una regla de permisos debe verificarse incluso cuando la interfaz no muestra el botón correspondiente.

### Preguntas

¿Por qué `required` no basta? ¿Qué diferencia existe entre validar una fecha y autorizar una edición? ¿Qué reglas deben comprobarse de nuevo justo antes de guardar?


---

[Inicio](README.md) · [Anterior](08-dinamicos.md) · [Siguiente](10-librerias.md)
