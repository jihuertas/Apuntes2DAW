# UT5. Formularios y validaciones en Django

**Módulo:** Desarrollo Web en Entorno Servidor (DWES)  
**Curso:** 2.º DAW

## Introducción

En la UT4 hemos trabajado con modelos, migraciones y el ORM de Django. En esta unidad permitiremos que los usuarios introduzcan, modifiquen y envíen información mediante formularios web. Aprenderemos a recuperar, validar y almacenar estos datos de forma segura, así como a presentar errores y gestionar archivos.

Utilizaremos como hilo conductor el proyecto **Navidad en la ciudad**, adaptando los ejemplos a los modelos desarrollados anteriormente.

## Objetivos

- Crear formularios HTML y procesar peticiones GET y POST.
- Utilizar Form y ModelForm, campos y widgets.
- Implementar validadores y gestionar errores.
- Aplicar protección CSRF y almacenar información.
- Gestionar archivos y formularios dinámicos.
- Diferenciar validación en cliente y servidor.
- Reutilizar código e incorporar librerías externas.

## Índice de contenidos

1. [Formularios HTML y métodos GET y POST](01-formularios-html.md)
2. [Procesamiento de formularios en Django](02-procesamiento.md)
3. [Clase Form, campos y widgets](03-form.md)
4. [Validación de datos y gestión de errores](04-validacion.md)
5. [Formularios asociados a modelos: ModelForm](05-modelform.md)
6. [Creación, edición, eliminación y protección CSRF](06-crud-csrf.md)
7. [Carga y tratamiento de ficheros](07-ficheros.md)
8. [Generación dinámica de formularios](08-dinamicos.md)
9. [Validación en cliente y servidor](09-cliente-servidor.md)
10. [Reutilización de código y librerías de terceros](10-librerias.md)
11. [Práctica integradora y repaso](11-practica-final.md)

## Metodología

Cada bloque combina explicación, ejemplos de código y actividades. Se recomienda ejecutar los ejemplos en el entorno de desarrollo y adaptar los nombres de modelos, rutas y plantillas al proyecto de la UT4.

## Documentación de referencia

- [Formularios Django](https://docs.djangoproject.com/en/stable/topics/forms/)
- [Campos](https://docs.djangoproject.com/en/stable/ref/forms/fields/)
- [Widgets](https://docs.djangoproject.com/en/stable/ref/forms/widgets/)
- [Validación](https://docs.djangoproject.com/en/stable/ref/forms/validation/)
- [ModelForm](https://docs.djangoproject.com/en/stable/topics/forms/modelforms/)
- [Formsets](https://docs.djangoproject.com/en/stable/topics/forms/formsets/)
- [CSRF](https://docs.djangoproject.com/en/stable/howto/csrf/)
- [Archivos](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/)
- [Crispy Forms](https://django-crispy-forms.readthedocs.io/)

## Temporalización: 15 horas

| Semana | Sesión | Horas | Contenidos |
|---|---|---:|---|
| 1 | 1 | 2 | HTML, GET/POST, procesamiento e introducción a Form |
| 1 | 2 | 2 | Form, widgets y validación |
| 1 | 3 | 3 | Errores, ModelForm, creación y edición |
| 2 | 4 | 2 | CRUD, CSRF y validación cliente-servidor |
| 2 | 5 | 2 | Archivos e introducción a formularios dinámicos |
| 2 | 6 | 3 | Formularios dinámicos, reutilización, crispy y práctica |
| 3 | 7 | 1 | Consolidación y repaso |
| | Total | 15 | |

Los apartados fundamentales se trabajan en clase; los complementarios refuerzan conceptos y los de ampliación sirven para consulta autónoma. Las actividades se integran en el mismo proyecto. La planificación no reserva tiempo para un examen.
