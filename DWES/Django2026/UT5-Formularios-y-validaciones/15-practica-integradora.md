# Bloque 15. Práctica integradora: Navidad en la ciudad

[← Índice de la unidad](README.md)

## 15.1. Objetivo
Amplía la aplicación de UT4 para que los usuarios puedan consultar, gestionar y reservar eventos mediante formularios.

| Funcionalidad | Contenido |
|---|---|
| Buscador y filtros | GET, Form, ORM |
| Alta y edición | ModelForm, instance |
| Eliminación | POST, confirmación |
| Inscripción | Validación |
| Eventos disponibles | ModelChoiceField |
| Carteles | ImageField, FILES |
| Errores y mensajes | Plantillas |
| Diseño | Widgets, Crispy Forms |
| Seguridad | CSRF, permisos |

## 15.2. Organización
```mermaid
flowchart TD
 A[Navidad en la ciudad] --> B[Consultar]
 A --> C[Gestionar]
 A --> D[Inscribirse]
 B --> E[Listado, filtros y detalle]
 C --> F[Alta, edición, eliminación y cartel]
 D --> G[Evento, participantes y confirmación]
```
## 15.3. Requisitos
Impide fechas pasadas en nuevas reservas, precios negativos y plazas iniciales inferiores a uno. Comprueba que las reservas no superan las plazas disponibles. Para evitar sobreaforo ante peticiones simultáneas se necesitan transacciones y mecanismos de concurrencia apropiados. Comprueba permisos por objeto.

## 15.4. Lista de comprobación
- [ ] Buscador GET y filtros combinables.
- [ ] Form y ModelForm correctamente utilizados.
- [ ] Alta, edición sin duplicados y eliminación POST.
- [ ] Validadores, clean_campo y clean.
- [ ] Errores junto a campos y conservación de datos.
- [ ] Protección CSRF y permisos.
- [ ] Subida y visualización de imágenes.
- [ ] Formulario dinámico.
- [ ] Patrón PRG y mensajes.
- [ ] Librería externa y requirements.txt.

## 15.5. Pruebas
Comprueba entradas válidas, campos vacíos, límites, archivos demasiado grandes, intentos de editar registros ajenos y recarga tras guardar. Documenta los resultados. Como ampliación, incorpora formsets y miniaturas.

---

[← Anterior](14-librerias-de-terceros.md) | [Índice](README.md) | [Siguiente →](16-resumen-y-repaso.md)
