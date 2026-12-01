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


## Fundamentos: anatomía de una petición

Un formulario no ejecuta Python directamente. El navegador construye una petición HTTP, Django resuelve la URL, ejecuta la vista y devuelve una respuesta. El atributo `name` determina la clave enviada; `id` permite asociar una etiqueta y localizar el elemento desde CSS o JavaScript. Un control sin nombre no se envía. Los controles deshabilitados tampoco se envían; una casilla sin marcar normalmente no aparece en los parámetros.

```html
<form action="/inscripciones/" method="post">
    {% csrf_token %}
    <label for="correo">Correo electrónico</label>
    <input id="correo" name="email" type="email" required>
    <label for="tipo">Actividad</label>
    <select id="tipo" name="tipo">
        <option value="taller">Taller</option>
        <option value="teatro">Teatro</option>
    </select>
    <label><input type="checkbox" name="aceptar" value="si"> Acepto</label>
    <button type="submit">Inscribirse</button>
</form>
```

La etiqueta CSRF pertenece a las plantillas Django, no a HTML puro. El atributo `action` puede omitirse para enviar a la URL actual. `enctype` determina la codificación; para archivos se necesita `multipart/form-data`.

### Ejemplo de intercambio HTTP

```http
GET /eventos/buscar/?nombre=concierto&precio=10 HTTP/1.1
```

```http
POST /inscripciones/ HTTP/1.1
Content-Type: application/x-www-form-urlencoded

email=ana%40example.com&tipo=taller&aceptar=si
```

El segundo ejemplo omite cabeceras y token por claridad. GET es apropiado para operaciones de lectura que pueden repetirse sin modificar el estado. POST permite enviar datos en el cuerpo, pero no garantiza confidencialidad: HTTPS protege el transporte. No incluyas contraseñas ni datos sensibles en parámetros de URL.

### Complementario: controles y valores

Un grupo de radios comparte `name`; solo se envía el valor seleccionado. Un selector múltiple puede producir varias entradas con la misma clave. `placeholder` es una pista, no un valor ni una etiqueta accesible. `required` mejora la experiencia, pero no sustituye la validación del servidor.

### Experimentación

Abre las herramientas de desarrollo del navegador, pestaña Red. Envía un formulario GET y observa la URL; envía uno POST y examina Payload. Quita el atributo `name` de un control y comprueba qué sucede. Explica por qué una búsqueda debe poder guardarse como marcador y una eliminación no debe realizarse mediante un enlace GET.


---

[Inicio](README.md) · [Siguiente](02-procesamiento.md)
