
## **11. Práctica integradora de la unidad**

### **Proyecto: Navidad en la ciudad — Gestión de eventos e inscripciones**

El objetivo de esta práctica es ampliar la aplicación desarrollada en la UT4 incorporando una interfaz completa para gestionar los datos mediante formularios.

### **11.1. Funcionalidades que se deben implementar**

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

### **11.2. Organización de la aplicación**

| Componente de `eventos/` | Responsabilidad |
| --- | --- |
| `models.py` | Define los modelos de eventos e inscripciones. |
| `forms.py` | Define los formularios de búsqueda, gestión e inscripción. |
| `validators.py` | Reúne las reglas de validación reutilizables. |
| `views.py` | Procesa las peticiones, gestiona los permisos y coordina las operaciones sobre los datos. |
| `urls.py` | Conecta las rutas con las vistas. |
| `templates/` | Contiene las plantillas. `evento_form.html` se reutiliza para crear y editar. `evento_confirmar.html` muestra la confirmación de eliminación. |

### **11.3. Requisitos de validación**

La aplicación deberá impedir la creación de eventos con fechas pasadas, precios negativos o sin plazas disponibles inicialmente.

Las inscripciones deberán comprobar que el evento todavía admite reservas y que el número de asistentes solicitado no supera las plazas disponibles.

Para garantizar que no se produzcan reservas simultáneas que superen el aforo, una aplicación real necesitaría además controlar la concurrencia mediante transacciones y mecanismos apropiados de base de datos.

### **11.4. Lista de comprobación de la práctica**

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


---

[Volver al índice](README.md) · [Bloque anterior](10-librerias-y-componentes.md)
