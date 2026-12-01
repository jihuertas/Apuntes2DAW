# Bloque 9. Validación en cliente y servidor

[Volver al índice](README.md)

## **14. Validación en cliente y servidor**

### **14.1. Validación en el cliente**

La validación en el cliente se realiza en el navegador antes de enviar la información al servidor.

Podemos realizarla mediante HTML5 o JavaScript.

```
<input type="email" name="email" required>

<input type="number" name="asistentes"
       min="1" max="5" required>

<input type="text" name="nombre"
       minlength="3" maxlength="100">
```

Esta validación permite mejorar la experiencia de usuario, mostrando errores de forma inmediata.

### **14.2. Validación mediante JavaScript**

Podemos realizar validaciones adicionales mediante JavaScript.

```
<form id="reserva" method="post">

    {% csrf_token %}

    <input type="number"
           id="asistentes"
           name="asistentes"
           min="1"
           max="5"
           required>

    <button type="submit">Reservar</button>

</form>

<script>

    const formulario = document.getElementById("reserva");

    formulario.addEventListener("submit", function(evento) {

        const asistentes = Number(
            document.getElementById("asistentes").value
        );

        if (asistentes < 1 || asistentes > 5) {

            evento.preventDefault();

            alert("Debes indicar entre 1 y 5 asistentes.");

        }

    });

</script>
```

### **14.3. Validación en el servidor**

La validación en el servidor se realiza después de recibir la petición HTTP.

En Django utilizaremos los mecanismos estudiados anteriormente:

```
if formulario.is_valid():    formulario.save()
```

### **14.4. Diferencias entre ambas validaciones**

| Característica                      | Cliente           | Servidor          |
| ----------------------------------- | ----------------- | ----------------- |
| Lugar de ejecución                  | Navegador         | Servidor          |
| Tecnologías                         | HTML y JavaScript | Python y Django   |
| Respuesta inmediata                 | Sí                | Requiere petición |
| Acceso a la base de datos           | No directamente   | Sí                |
| Puede ser manipulada por el usuario | Sí                | No directamente   |
| Mejora la experiencia de usuario    | Sí                | Sí                |
| Imprescindible para la seguridad    | No es suficiente  | Sí                |

**Nunca debemos confiar exclusivamente en la validación realizada en el navegador.**

Un usuario puede modificar el código HTML, desactivar JavaScript o enviar peticiones directamente al servidor sin utilizar el formulario.

### **Actividad 9. Comprobación de la validación**

Crea un formulario que permita introducir un número comprendido entre 1 y 5. Utiliza las herramientas de desarrollo del navegador para eliminar el atributo `max` del campo HTML e intenta enviar un valor superior.

Comprueba que Django sigue rechazando el dato gracias a la validación realizada en el servidor.

---

[Volver al índice](README.md) · [Siguiente bloque](10-librerias-y-componentes.md) · [Bloque anterior](08-formularios-dinamicos.md)
