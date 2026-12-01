# Bloque 05. Validación de formularios

[← Índice de la unidad](README.md)

## 5.1. Restricciones de campos
Validar significa comprobar que los datos cumplen las reglas de la aplicación. Django incorpora restricciones como `required`, `min_length`, `max_length`, `min_value` y `max_value`.
```python
class InscripcionForm(forms.Form):
    nombre = forms.CharField(min_length=3, max_length=100)
    email = forms.EmailField()
    asistentes = forms.IntegerField(min_value=1, max_value=5)
```
## 5.2. Validadores
Son funciones que reciben un valor y lanzan ValidationError si es incorrecto. Django incluye MinValueValidator, MaxValueValidator y RegexValidator.
```python
from django.core.validators import RegexValidator
telefono = forms.CharField(validators=[RegexValidator(r"^[0-9]{9}$", "Introduce 9 cifras.")])
```
## 5.3. Validadores reutilizables
**validators.py**
```python
from django.core.exceptions import ValidationError
from django.utils import timezone

def validar_fecha_futura(valor):
    if valor < timezone.localdate():
        raise ValidationError("La fecha no puede ser anterior a hoy.")
```
```python
from .validators import validar_fecha_futura
fecha = forms.DateField(validators=[validar_fecha_futura])
```
## 5.4. clean_campo()
Permite validar o normalizar un campo concreto. Debe devolver el valor resultante.
```python
class InscripcionForm(forms.Form):
    nombre = forms.CharField(max_length=100)
    email = forms.EmailField()

    def clean_email(self):
        email = self.cleaned_data["email"]
        if not email.lower().endswith("@example.com"):
            raise forms.ValidationError("Utiliza el correo autorizado.")
        return email

    def clean_nombre(self):
        return self.cleaned_data["nombre"].strip().title()
```
## 5.5. clean()
Compara varios campos. Usa get porque un campo puede haber fallado antes.
```python
class PeriodoForm(forms.Form):
    fecha_inicio = forms.DateField()
    fecha_fin = forms.DateField()

    def clean(self):
        datos = super().clean()
        inicio = datos.get("fecha_inicio")
        fin = datos.get("fecha_fin")
        if inicio and fin and fin < inicio:
            raise forms.ValidationError("La fecha final no puede ser anterior a la inicial.")
        return datos
```
Para asociar el error al campo final, sustituye el raise por `self.add_error("fecha_fin", "Fecha final incorrecta")`. Django retira ese campo de cleaned_data.

## 5.6. Orden de validación
```mermaid
flowchart TD
 A[to_python] --> B[validate]
 B --> C[run_validators]
 C --> D[clean_campo]
 D --> E[clean del formulario]
```
Las primeras cuatro fases se ejecutan por campo; clean se ejecuta al final. ModelForm añade validación del modelo.

| Necesidad | Mecanismo |
|---|---|
| Restricción simple | Parámetros |
| Regla reutilizable | Validador |
| Regla específica | clean_campo |
| Comparación | clean |
| Error localizado | add_error |
| Integridad persistente | Restricciones de BD |

## Actividad
Amplía la inscripción con teléfono, fecha futura, nombre de tres caracteres y asistentes entre 1 y 5. Añade un validador reutilizable, clean_campo y clean. Prueba casos válidos, inválidos y límites.

---

[← Anterior](04-campos-y-widgets.md) | [Índice](README.md) | [Siguiente →](06-gestion-de-errores.md)
