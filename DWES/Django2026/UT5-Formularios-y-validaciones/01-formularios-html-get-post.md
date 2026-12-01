# Bloque 1. Formularios HTML, GET y POST

[Volver al índice](README.md)

## **2. Formularios en aplicaciones web**

### **2.1. ¿Qué es un formulario?**

Un formulario es un elemento de una página web que permite recoger información introducida por el usuario y enviarla al servidor para su procesamiento.

Algunos ejemplos habituales son los formularios de inicio de sesión, registro de usuarios, búsqueda de productos, reserva de entradas o publicación de comentarios.

### **2.2. Ciclo de funcionamiento de un formulario**

![Ciclo de un formulario. El usuario introduce los datos, el navegador envía una petición HTTP, la vista de Django recupera y valida los datos, se realizan las operaciones con el ORM y la respuesta HTTP muestra el resultado.](imagenes/ciclo-funcionamiento-formulario.webp)

Si los datos no son válidos, el servidor normalmente vuelve a mostrar el formulario indicando los errores que deben corregirse.

### **2.3. Formularios HTML**

En HTML, los formularios se definen mediante la etiqueta `<form>`.

```
<form action="/buscar/" method="get">

    <label for="nombre">Nombre del evento:</label>

    <input type="text" id="nombre" name="nombre">

    <button type="submit">Buscar</button>

</form>
```

Los principales atributos de un formulario son:

| Atributo  | Descripción                                        |
| --------- | -------------------------------------------------- |
| `action`  | URL a la que se envían los datos.                  |
| `method`  | Método HTTP utilizado para enviar los datos.       |
| `enctype` | Codificación utilizada para enviar la información. |

En los campos del formulario, el atributo `name` es especialmente importante, ya que identifica el dato que recibirá el servidor.

No debemos confundirlo con el atributo `id`, que permite identificar el elemento dentro del documento HTML.

### **2.4. Principales elementos de un formulario**

| Elemento HTML           | Utilidad                         |
| ----------------------- | -------------------------------- |
| `input type="text"`     | Introducir texto.                |
| `input type="number"`   | Introducir números.              |
| `input type="email"`    | Introducir correos electrónicos. |
| `input type="password"` | Introducir contraseñas.          |
| `input type="date"`     | Seleccionar fechas.              |
| `input type="checkbox"` | Activar o desactivar opciones.   |
| `input type="radio"`    | Seleccionar una opción.          |
| `input type="file"`     | Seleccionar archivos.            |
| `textarea`              | Introducir textos extensos.      |
| `select`                | Mostrar una lista de opciones.   |
| `button`                | Enviar el formulario.            |

### **2.5. Ejemplo de formulario de inscripción**

```
<form method="post">

    <label>Nombre:</label>
    <input type="text" name="nombre" required>

    <label>Correo electrónico:</label>
    <input type="email" name="email" required>

    <label>Número de asistentes:</label>
    <input type="number" name="asistentes" min="1" max="5">

    <label>Observaciones:</label>
    <textarea name="observaciones"></textarea>

    <label>
        <input type="checkbox" name="aceptar" required>
        Acepto las condiciones
    </label>

    <button type="submit">Inscribirme</button>

</form>
```

---

## **3. Métodos GET y POST**

El protocolo HTTP define diferentes métodos para realizar peticiones al servidor. En los formularios HTML utilizaremos principalmente GET y POST.

### **3.1. Método GET**

El método GET envía los datos como parámetros de la URL.

Por ejemplo, si realizamos una búsqueda de eventos que contengan la palabra Navidad:

```
http://localhost:8000/eventos/buscar/?nombre=Navidad
```

Si enviamos varios parámetros:

```
/eventos/buscar/?nombre=Navidad&precio=10
```

GET se utiliza principalmente para consultar información, realizar búsquedas, aplicar filtros, ordenar resultados o paginar listados.

Una de sus ventajas es que podemos guardar o compartir la URL junto con los parámetros de búsqueda.

### **3.2. Método POST**

El método POST envía los datos en el cuerpo de la petición HTTP, en lugar de incluirlos en la URL.

Se utiliza principalmente para realizar operaciones que modifican el estado de la aplicación, como crear registros, modificar información, realizar inscripciones o subir archivos.

### **3.3. Diferencias entre GET y POST**

| Característica                             | GET                   | POST                  |
| ------------------------------------------ | --------------------- | --------------------- |
| Ubicación de los datos                     | URL                   | Cuerpo de la petición |
| Uso habitual                               | Consultar             | Crear o modificar     |
| Parámetros visibles en URL                 | Sí                    | No                    |
| Permite compartir la búsqueda mediante URL | Sí                    | No directamente       |
| Subida de archivos mediante formularios    | No                    | Sí                    |
| Protección CSRF en Django                  | No requerida para GET | Requerida             |
| Modificación de datos                      | No debería            | Sí                    |

**Importante:** utilizar POST no significa que los datos estén cifrados. Para proteger la información durante su transmisión debemos utilizar HTTPS.

Tampoco debemos utilizar GET para eliminar o modificar información de la base de datos.

---

[Volver al índice](README.md) · [Siguiente bloque](02-procesamiento-formularios-django.md)
