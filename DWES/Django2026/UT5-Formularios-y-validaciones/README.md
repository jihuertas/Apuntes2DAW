# **UT5. Formularios y validaciones en Django**

**Módulo:** Desarrollo Web en Entorno Servidor (DWES)\
**Curso:** 2.º de Desarrollo de Aplicaciones Web (DAW)

## **1. Introducción**

En la unidad anterior hemos aprendido a trabajar con la persistencia de datos en Django, utilizando modelos, migraciones y el ORM para realizar operaciones sobre una base de datos.

Hasta ahora, gran parte de la información que hemos almacenado se ha introducido mediante el panel de administración de Django, la consola interactiva o directamente desde el código de nuestras aplicaciones.

En esta unidad vamos a permitir que sean los propios usuarios quienes introduzcan, modifiquen y envíen información a nuestras aplicaciones web mediante formularios.

Aprenderemos a recuperar esta información, comprobar que es correcta, mostrar mensajes de error y almacenarla de forma segura en la base de datos.

### **1.1. Objetivos de aprendizaje**

Al finalizar esta unidad, seremos capaces de:

- Crear formularios HTML y procesarlos desde Django.
- Comprender las diferencias entre los métodos GET y POST.
- Utilizar las clases `Form` y `ModelForm`.
- Personalizar los campos y la apariencia de los formularios.
- Implementar diferentes mecanismos de validación.
- Gestionar y presentar errores al usuario.
- Proteger los formularios frente a ataques CSRF.
- Procesar y almacenar información y archivos.
- Generar formularios dinámicamente.
- Incorporar librerías de terceros para ampliar la funcionalidad de Django.

### **1.2. Organización de la unidad**

Utilizaremos como hilo conductor una ampliación del proyecto **Navidad en la ciudad**, incorporando funcionalidades que permitan gestionar eventos, realizar inscripciones, buscar actividades y subir imágenes.

De esta forma, aprovecharemos los conocimientos adquiridos en la unidad anterior sobre modelos y ORM.

| Bloque | Contenidos                                        |
| ------ | ------------------------------------------------- |
| 1 | [Formularios HTML, GET y POST](01-formularios-html-get-post.md) |
| 2 | [Procesamiento de formularios en Django](02-procesamiento-formularios-django.md) |
| 3 | [Clase Form, campos y widgets](03-form-campos-widgets.md) |
| 4 | [Validación de datos y gestión de errores](04-validacion-y-errores.md) |
| 5 | [Formularios asociados a modelos: ModelForm](05-modelform.md) |
| 6 | [Creación, modificación y eliminación de registros](06-operaciones-crud.md) |
| 7 | [Carga y tratamiento de ficheros](07-carga-de-ficheros.md) |
| 8 | [Formularios dinámicos](08-formularios-dinamicos.md) |
| 9 | [Validación en cliente y servidor](09-validacion-cliente-servidor.md) |
| 10 | [Librerías y componentes de terceros](10-librerias-y-componentes.md) |
| 11 | [Práctica Final](11-practica-final.md) |

## **1.3. Proyecto para esta unidad**
```mermaid
erDiagram
    Lugar ||--o{ Actividad : acoge
    Organizador }o--o{ Actividad : organiza
    Actividad ||--o| FichaActividad : tiene
    Actividad ||--o{ Inscripcion : recibe

    Lugar {
        int id PK
        string nombre UK
        string direccion
        int aforo
    }
    Organizador {
        int id PK
        string nombre UK
        string email
        boolean activo
    }
    Actividad {
        int id PK
        string nombre UK
        date fecha
        decimal precio
        boolean cancelada
        int lugar_id FK
        string categoria
        int plazas
        string imagen
    }
    FichaActividad {
        int id PK
        int actividad_id FK,UK
        text descripcion
        int edad_minima
        boolean requiere_inscripcion
    }
    Inscripcion {
        int id PK
        int actividad_id FK
        string nombre
        string email
        int asistentes
        text observaciones
    }
```

| Relación | Cardinalidad |
| --- | --- |
| Lugar–Actividad | Una actividad se celebra en un único lugar. Un lugar puede acoger de cero a muchas actividades. |
| Organizador–Actividad | Una actividad puede tener varios organizadores y cada organizador puede participar en varias actividades. |
| Actividad–FichaActividad | Una actividad puede tener cero o una ficha. Cada ficha pertenece a una única actividad. |
| Actividad–Inscripción | Una actividad puede recibir de cero a muchas inscripciones. Cada inscripción corresponde a una única actividad. |

## **1.4. Documentación de referencia**

- [Documentación oficial de Django: Working with forms](https://docs.djangoproject.com/en/stable/topics/forms/?utm_source=chatgpt.com)
- [Campos de formularios](https://docs.djangoproject.com/en/stable/ref/forms/fields/?utm_source=chatgpt.com)
- [Widgets](https://docs.djangoproject.com/en/stable/ref/forms/widgets/?utm_source=chatgpt.com)
- [Validación de formularios](https://docs.djangoproject.com/en/stable/ref/forms/validation/?utm_source=chatgpt.com)
- [ModelForm](https://docs.djangoproject.com/en/stable/topics/forms/modelforms/?utm_source=chatgpt.com)
- [Formsets](https://docs.djangoproject.com/en/stable/topics/forms/formsets/?utm_source=chatgpt.com)
- [Protección CSRF](https://docs.djangoproject.com/en/stable/howto/csrf/?utm_source=chatgpt.com)
- [Subida de archivos](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/?utm_source=chatgpt.com)
- [Django Crispy Forms](https://django-crispy-forms.readthedocs.io/?utm_source=chatgpt.com)
- [Pillow](https://pillow.readthedocs.io/?utm_source=chatgpt.com)


