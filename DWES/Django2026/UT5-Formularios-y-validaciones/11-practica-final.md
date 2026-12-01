# 11. Práctica integradora y repaso

[Inicio](README.md) · [Anterior](10-librerias.md)

## Navidad en la ciudad
Amplía el proyecto UT4 con una interfaz de gestión de eventos e inscripciones.

- [ ] Buscador GET con filtros validados.
- [ ] CRUD mediante ModelForm y POST para escritura.
- [ ] Validadores reutilizables, clean_campo() y clean().
- [ ] Errores junto a los campos y mensajes de confirmación.
- [ ] CSRF, permisos y patrón PRG.
- [ ] Carteles opcionales y validación de archivos.
- [ ] Selección dinámica de eventos futuros y participantes.
- [ ] Bootstrap/Crispy Forms y requirements.txt.

Impide precios negativos, fechas pasadas y reservas superiores al aforo. Para reservas concurrentes se necesitan transacciones y mecanismos de integridad apropiados.

## Errores frecuentes
| Síntoma | Revisar |
|---|---|
| HTTP 403 | CSRF |
| Datos ausentes | name y método HTTP |
| Registro duplicado al editar | instance |
| Datos perdidos tras error | Formulario vinculado |
| Archivo ausente | enctype y request.FILES |
| Duplicación al recargar | PRG |
| Relaciones perdidas | save_m2m() |

## Preguntas de repaso
1. ¿En qué se diferencian GET y POST?
2. ¿Qué diferencia hay entre Form y ModelForm?
3. ¿Qué diferencia hay entre campo y widget?
4. ¿Qué devuelve cleaned_data?
5. ¿Cuándo utilizar clean_campo() y clean()?
6. ¿Para qué sirven instance y commit=False?
7. ¿Qué protege CSRF?
8. ¿Cómo se reciben archivos?
9. ¿Por qué no basta la validación cliente?
10. ¿Cómo se reutilizan formularios y dependencias?

## Temporalización orientativa
15 horas distribuidas según el plan del README.


## Desarrollo incremental de la práctica

No comiences un proyecto nuevo: reutiliza las rutas, modelos y plantillas de Navidad en la ciudad. Los nombres de campos de estos apuntes son didácticos y deben adaptarse al proyecto real.

### Fase 1. Búsqueda

Crea BusquedaForm y una vista GET. Permite combinar filtros, conservar sus valores y mostrar un mensaje si no hay resultados. Prueba precio cero y fechas incorrectas.

### Fase 2. Gestión de eventos

Crea EventoForm con campos explícitos. Implementa alta, edición y confirmación de eliminación. Usa mensajes tras operaciones correctas, PRG y permisos. Comprueba que editar no duplica registros.

### Fase 3. Inscripciones

Utiliza un formulario con evento, correo y asistentes. Valida el intervalo de asistentes y que el evento sea futuro. Comprueba el aforo según las reservas existentes. Si el proyecto ya dispone de un modelo de inscripción, persiste en él; si no, acuerda su estructura antes de crear migraciones. No simules el guardado con un mensaje de éxito.

### Fase 4. Carteles y presentación

Añade una imagen opcional, configura media y limita el tamaño. Mejora la presentación con Bootstrap y crispy. Mantén visibles los errores y los valores válidos tras un envío incorrecto.

### Casos de aceptación

| Caso | Resultado esperado |
|---|---|
| Búsqueda vacía | Listado sin filtros |
| Precio negativo | Error de validación |
| Edición válida | Misma clave primaria |
| POST sin CSRF | Rechazo de la petición |
| Usuario sin permiso | Operación denegada |
| Archivo no válido | Error junto al campo |
| Evento pasado manipulado | Reserva rechazada |
| Recarga tras guardar | No repite el POST |

### Entrega y autoevaluación

Entrega código, migraciones necesarias, requirements.txt y un README con instrucciones de instalación y pruebas. No incluyas credenciales, entorno virtual ni archivos personales subidos. Explica qué reglas has implementado, dónde se ejecutan y cómo las has probado.

La práctica de clase consolida lo construido durante las sesiones; las extensiones (formsets, miniaturas, concurrencia avanzada) pueden realizarse de manera autónoma. No se presupone que una aplicación completa se construya desde cero en los últimos 90 minutos.


---

[Inicio](README.md) · [Anterior](10-librerias.md)
