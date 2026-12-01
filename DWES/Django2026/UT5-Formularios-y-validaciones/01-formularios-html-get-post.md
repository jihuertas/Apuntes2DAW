# Bloque 01. Formularios HTML, GET y POST

[← Índice de la unidad](README.md)

## 1.1. Introducción
Un formulario recoge información del usuario y la envía al servidor. El servidor interpreta los datos, los valida y devuelve una respuesta. Ejemplos: búsquedas, reservas, registro y edición de eventos.

```mermaid
flowchart TD
 A[Usuario] --> B[Navegador]
 B --> C[Petición HTTP]
 C --> D[Vista Django]
 D --> E[Validación y procesamiento]
 E --> F[Respuesta HTTP]
```

## 1.2. Formularios HTML
```html
<form action="/eventos/buscar/" method="get">
    <label for="nombre">Nombre del evento</label>
    <input id="nombre" name="nombre" type="text">
    <button type="submit">Buscar</button>
</form>
```
`action` indica el destino; `method`, el método HTTP; `enctype`, la codificación. El atributo `name` identifica el dato enviado; `id` identifica el elemento en el documento. Los campos deshabilitados y las casillas no marcadas normalmente no se envían.

| Elemento | Utilidad |
|---|---|
| text, email, password | Texto, correo y contraseña |
| number, date | Número y fecha |
| checkbox, radio | Selección múltiple o única |
| textarea | Texto extenso |
| select | Lista de opciones |
| file | Archivo |

## 1.3. Inscripción
```html
<form method="post">
    {% csrf_token %}
    <label>Nombre <input name="nombre" required></label>
    <label>Correo <input type="email" name="email" required></label>
    <label>Asistentes <input type="number" name="asistentes" min="1" max="5"></label>
    <textarea name="observaciones"></textarea>
    <label><input type="checkbox" name="aceptar" required> Acepto las condiciones</label>
    <button>Inscribirme</button>
</form>
```
## 1.4. GET y POST
GET incorpora parámetros a la URL: `/eventos/buscar/?nombre=Navidad&precio=10`. Es adecuado para consultas, filtros, ordenación y paginación. POST envía los datos en el cuerpo de la petición y se utiliza para crear, editar, eliminar o subir archivos.

| Característica | GET | POST |
|---|---|---|
| Datos | URL | Cuerpo |
| Uso | Consulta | Modificación |
| URL compartible | Sí | No directamente |
| Archivos en formularios | No | Sí |
| CSRF en Django | No | Sí |

> [!IMPORTANT]
> POST no cifra los datos. Utiliza HTTPS. GET no debe modificar el estado de la aplicación.

## Actividad
Clasifica como GET o POST: buscar eventos, registrar usuarios, filtrar por precio, modificar eventos, subir fotografías, eliminar inscripciones, ordenar por fecha y reservar plazas.

---

[Índice](README.md) | [Siguiente →](02-procesamiento-formularios.md)
