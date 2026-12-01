# 1. Formularios HTML y métodos GET y POST

[Inicio](README.md) · [Siguiente](02-procesamiento.md)

## Formularios HTML
Un formulario recoge información del usuario y la envía al servidor. `action` indica el destino, `method` el método HTTP y `name` identifica cada dato.

```html
<form method="get" action="/eventos/buscar/">
    <label for="nombre">Nombre del evento</label>
    <input id="nombre" name="nombre" type="text">
    <button type="submit">Buscar</button>
</form>
```

Otros elementos habituales son `textarea`, `select`, `input` de tipo `email`, `number`, `date`, `checkbox`, `radio` y `file`.

## GET y POST
| GET | POST |
|---|---|
| Parámetros en la URL | Datos en el cuerpo de la petición |
| Consultas y filtros | Creación, modificación y eliminación |
| URL compartible | Permite subir archivos |

GET no debe modificar datos. POST no cifra la información: necesitamos HTTPS.

## Actividad
Diseña un buscador de eventos y un formulario HTML de inscripción con nombre, correo, asistentes y aceptación de condiciones. Justifica el método utilizado.

---

[Inicio](README.md) · [Siguiente](02-procesamiento.md)
