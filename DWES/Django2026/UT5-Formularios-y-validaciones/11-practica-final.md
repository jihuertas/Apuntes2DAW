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
24 horas: 2 horas por cada bloque 1–10 y 4 horas para la práctica final. Ajustar al ritmo del grupo.

---

[Inicio](README.md) · [Anterior](10-librerias.md)
