# Bloque 10. Librerías y componentes de terceros

[Volver al índice](README.md)

## **15. Utilización y reutilización de librerías de código**

### **15.1. Reutilización de código en Django**

Uno de los objetivos del desarrollo de aplicaciones es evitar duplicar código y facilitar su mantenimiento.

Podemos organizar los componentes relacionados con los formularios de la siguiente forma:

```text
📁 eventos/
├── 📄 models.py             # Modelos de datos
├── 📄 views.py              # Procesamiento de peticiones
├── 📄 forms.py              # Definición de formularios
├── 📄 validators.py         # Validadores reutilizables
├── 📄 utils.py              # Funciones auxiliares
├── 📄 urls.py               # Rutas de la aplicación
└── 📁 templates/
    └── 📄 formulario_base.html
```


### **15.2. Reutilización de validadores**

**validators.py**

```
from django.core.exceptions import ValidationError


def validar_precio_positivo(valor):

    if valor < 0:

        raise ValidationError(
            "El precio no puede ser negativo."
        )
```

**forms.py**

```
from .validators import validar_precio_positivo


class PresupuestoForm(forms.Form):

    presupuesto = forms.DecimalField(
        validators=[validar_precio_positivo]
    )
```

### **15.3. Herencia de formularios**

También podemos utilizar la herencia para reutilizar campos y comportamientos comunes.

```
class DatosPersonalesForm(forms.Form):

    nombre = forms.CharField(max_length=100)

    email = forms.EmailField()


class InscripcionForm(DatosPersonalesForm):

    asistentes = forms.IntegerField(min_value=1)


class ContactoForm(DatosPersonalesForm):

    mensaje = forms.CharField(
        widget=forms.Textarea
    )
```

Los dos formularios heredan los campos `nombre` y `email`.

### **15.4. Creación de una clase base para ModelForm**

Podemos crear una clase que aplique automáticamente estilos CSS a los campos de nuestros formularios.

```
class BootstrapModelForm(forms.ModelForm):

    def __init__(self, *args, **kwargs):

        super().__init__(*args, **kwargs)

        for campo in self.fields.values():

            widget = campo.widget

            if isinstance(widget, forms.HiddenInput):
                continue

            if isinstance(widget, forms.CheckboxInput):

                clase = "form-check-input"

            elif isinstance(widget, forms.Select):

                clase = "form-select"

            elif isinstance(
                widget,
                (forms.RadioSelect, forms.CheckboxSelectMultiple)
            ):

                continue

            else:

                clase = "form-control"

            clase_anterior = widget.attrs.get("class", "")

            widget.attrs["class"] = (
                f"{clase_anterior} {clase}".strip()
            )
```

A partir de esta clase podemos definir nuestros formularios:

```
class EventoForm(BootstrapModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas"
        ]
```

De esta forma evitamos repetir la configuración de los widgets.

### **15.5. Incorporación de librerías de terceros**

El ecosistema de Python y Django dispone de numerosas librerías que permiten ampliar las funcionalidades de nuestras aplicaciones.

| Librería               | Funcionalidad                                        |
| ---------------------- | ---------------------------------------------------- |
| `django-crispy-forms`  | Personalización de la representación de formularios. |
| `crispy-bootstrap5`    | Integración de Crispy Forms con Bootstrap 5.         |
| `django-widget-tweaks` | Modificación de widgets desde las plantillas.        |
| `django-filter`        | Creación de formularios de filtrado.                 |
| `django-select2`       | Selectores avanzados con búsqueda.                   |
| `Pillow`               | Tratamiento y procesamiento de imágenes.             |
| `HTMX`                 | Interacciones dinámicas mediante peticiones HTTP.    |

Antes de incorporar una librería debemos comprobar su documentación, mantenimiento, licencia y compatibilidad con las versiones de Python y Django utilizadas.

---

## **16. Personalización de formularios con Django Crispy Forms**

### **16.1. Introducción**

Django Crispy Forms es una librería que facilita la representación y personalización de formularios HTML.

Permite integrar los formularios de Django con frameworks CSS como Bootstrap sin tener que escribir manualmente todo el código HTML de cada campo.


### **16.2. Instalación**

```
python -m pip install django-crispy-forms crispy-bootstrap5
```

### **16.3. Configuración**

En `settings.py` añadimos las aplicaciones:

```
INSTALLED_APPS = [
    # Aplicaciones existentes
    "crispy_forms",
    "crispy_bootstrap5",
]
```

También debemos indicar el paquete de plantillas:

```
CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"

CRISPY_TEMPLATE_PACK = "bootstrap5"
```

La plantilla base debe cargar los estilos CSS de Bootstrap 5.

### **16.4. Utilización en las plantillas**

```
{% load crispy_forms_tags %}

<h1>Crear evento</h1>

<form method="post" enctype="multipart/form-data">

    {% csrf_token %}

    {{ formulario|crispy }}

    <button type="submit" class="btn btn-primary">
        Guardar
    </button>

</form>
```

La expresión:

```
{{ formulario|crispy }}
```

genera los campos del formulario utilizando las plantillas de Bootstrap configuradas.

### **16.5. Personalización mediante FormHelper**

Crispy Forms permite definir la distribución de los campos desde Python.

```
from crispy_forms.helper import FormHelper
from crispy_forms.layout import Layout, Row, Column


class EventoForm(forms.ModelForm):

    class Meta:

        model = Evento

        fields = [
            "nombre",
            "descripcion",
            "fecha",
            "precio",
            "plazas"
        ]

    def __init__(self, *args, **kwargs):

        super().__init__(*args, **kwargs)

        self.helper = FormHelper()

        self.helper.form_tag = False

        self.helper.layout = Layout(

            "nombre",

            "descripcion",

            Row(
                Column("fecha", css_class="col-md-4"),
                Column("precio", css_class="col-md-4"),
                Column("plazas", css_class="col-md-4")
            )
        )
```

En la plantilla:

```
{% load crispy_forms_tags %}

<form method="post">

    {% csrf_token %}

    {% crispy formulario %}

    <button type="submit" class="btn btn-primary">
        Guardar
    </button>

</form>
```


### **16.6. Gestión de dependencias**

Las librerías externas deben instalarse dentro del entorno virtual del proyecto.

Podemos generar un archivo con las dependencias instaladas:

```
python -m pip freeze > requirements.txt
```

Otro desarrollador podrá instalar las dependencias mediante:

```
python -m pip install -r requirements.txt
```

De esta forma facilitamos la instalación y distribución de nuestras aplicaciones.

### **Actividad 10. Mejora de la interfaz**

Instala Django Crispy Forms y Bootstrap 5 en el proyecto. Adapta los formularios de creación, edición e inscripción de eventos para mejorar su apariencia.

Organiza los campos en filas y columnas y comprueba que los errores de validación se muestran correctamente.

---

## **17. Errores habituales al trabajar con formularios**

| Error                                | Posible causa o solución                                      |
| ------------------------------------ | ------------------------------------------------------------- |
| Error HTTP 403                       | Falta el token CSRF o existe un problema en su configuración. |
| No aparecen los datos enviados       | El campo HTML no tiene atributo `name`.                       |
| `cleaned_data` no está disponible    | No se ha ejecutado `is_valid()`.                              |
| Los datos no se guardan              | Falta ejecutar `save()`.                                      |
| Se crea un registro al editar        | Falta el parámetro `instance`.                                |
| El formulario pierde los datos       | Se ha creado un formulario vacío después de un error.         |
| No se reciben los archivos           | Falta `multipart/form-data` o `request.FILES`.                |
| No se muestran las imágenes          | Revisar `MEDIA_URL`, almacenamiento y rutas.                  |
| Se duplica un registro al recargar   | No se ha aplicado el patrón PRG.                              |
| Se pierde una relación ManyToMany    | Falta `save_m2m()` tras utilizar `commit=False`.              |
| Se aceptan datos incorrectos         | Solo se está validando en el navegador.                       |
| Un usuario modifica registros ajenos | No se han comprobado los permisos en la vista.                |

---

## **18. Práctica integradora de la unidad**

### **Proyecto: Navidad en la ciudad — Gestión de eventos e inscripciones**

El objetivo de esta práctica es ampliar la aplicación desarrollada en la UT4 incorporando una interfaz completa para gestionar los datos mediante formularios.

### **18.1. Funcionalidades que se deben implementar**

| Funcionalidad                         | Contenidos trabajados      |
| ------------------------------------- | -------------------------- |
| Buscador de eventos                   | GET y clase Form           |
| Filtros por fecha, categoría y precio | GET, validación y ORM      |
| Creación de eventos                   | ModelForm y POST           |
| Edición de eventos                    | ModelForm e instance       |
| Eliminación de eventos                | POST y confirmación        |
| Inscripción de participantes          | Formularios y validaciones |
| Selección de eventos disponibles      | ModelChoiceField           |
| Subida de carteles                    | ImageField y request.FILES |
| Presentación de errores               | Validación y plantillas    |
| Mensajes de confirmación              | Framework de mensajes      |
| Diseño de formularios                 | Widgets y Crispy Forms     |
| Protección de operaciones             | CSRF y permisos            |

### **18.2. Organización de la aplicación**

| Componente de `eventos/` | Responsabilidad |
| --- | --- |
| `models.py` | Define los modelos de eventos e inscripciones. |
| `forms.py` | Define los formularios de búsqueda, gestión e inscripción. |
| `validators.py` | Reúne las reglas de validación reutilizables. |
| `views.py` | Procesa las peticiones, gestiona los permisos y coordina las operaciones sobre los datos. |
| `urls.py` | Conecta las rutas con las vistas. |
| `templates/` | Contiene las plantillas. `evento_form.html` se reutiliza para crear y editar. `evento_confirmar.html` muestra la confirmación de eliminación. |

### **18.3. Requisitos de validación**

La aplicación deberá impedir la creación de eventos con fechas pasadas, precios negativos o sin plazas disponibles inicialmente.

Las inscripciones deberán comprobar que el evento todavía admite reservas y que el número de asistentes solicitado no supera las plazas disponibles.

Para garantizar que no se produzcan reservas simultáneas que superen el aforo, una aplicación real necesitaría además controlar la concurrencia mediante transacciones y mecanismos apropiados de base de datos.

### **18.4. Lista de comprobación de la práctica**

### **Progreso de la práctica**


Utiliza la siguiente lista de verificación para comprobar
que has completado correctamente todos los objetivos de
la práctica antes de realizar la entrega.

#### Formularios y operaciones CRUD

- [ ] He implementado un buscador mediante `GET`.
- [ ] Utilizo `Form` y `ModelForm` correctamente.
- [ ] Puedo crear eventos.
- [ ] Puedo editar eventos sin duplicarlos.
- [ ] Puedo eliminar eventos mediante `POST`.

#### Validación y gestión de errores

- [ ] He implementado validadores personalizados.
- [ ] Utilizo los métodos `clean_campo()` y `clean()`.
- [ ] Los errores aparecen junto a los campos correspondientes.
- [ ] Los formularios conservan los datos cuando existen errores.

#### Seguridad y procesamiento

- [ ] He incluido la protección CSRF.
- [ ] Compruebo los permisos de las operaciones.
- [ ] Utilizo el patrón Post/Redirect/Get (PRG).

#### Funcionalidades avanzadas

- [ ] Puedo subir y visualizar imágenes.
- [ ] He implementado un formulario dinámico.

#### Librerías y dependencias

- [ ] He incorporado una librería de terceros.
- [ ] He actualizado el archivo `requirements.txt`.

---

> [!IMPORTANT]
> Antes de entregar la práctica, comprueba que has completado
> los 16 objetivos y que todas las funcionalidades funcionan
> correctamente, tanto con datos válidos como con datos incorrectos.

---

## **21. Documentación de referencia**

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

**Consideraciones para la impartición:** he planteado los apuntes como una continuación práctica de la UT4, aumentando progresivamente la complejidad y manteniendo el proyecto *Navidad en la ciudad* como hilo conductor. He utilizado un modelo `Evento` simplificado, ya que no dispongo aquí de la definición completa de los modelos de la práctica anterior. La temporalización de 24 horas es orientativa.

Recomendaría impartir los apartados 1 al 12 como contenidos fundamentales y reservar los formsets, la generación de miniaturas y la personalización avanzada con FormHelper como contenidos de ampliación, dependiendo del ritmo del alumnado. Los ejemplos de código son didácticos y no se han ejecutado sobre el proyecto real de la UT4.

---

[Volver al índice](README.md) · [Siguiente bloque](11-practica-final.md) · [Bloque anterior](09-validacion-cliente-servidor.md)
