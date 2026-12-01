# Bloque 04. Tipos de campos y widgets

[← Índice de la unidad](README.md)

## 4.1. Campos
| Campo | Tipo |
|---|---|
| CharField | Texto |
| IntegerField | Entero |
| FloatField | Coma flotante |
| DecimalField | Decimal exacto |
| EmailField | Correo |
| URLField | URL |
| BooleanField | Booleano |
| DateField, TimeField, DateTimeField | Fecha y hora |
| ChoiceField, MultipleChoiceField | Opciones |
| ModelChoiceField, ModelMultipleChoiceField | Objetos de modelos |
| FileField, ImageField | Archivos e imágenes |

## 4.2. Parámetros
`label` define la etiqueta; `required` la obligatoriedad; `initial` el valor inicial; `help_text` la ayuda; `disabled` deshabilita el campo también en servidor; `validators` añade validadores. Según el campo se pueden utilizar `min_length`, `max_length`, `min_value`, `max_value` y `choices`.
```python
nombre = forms.CharField(label="Nombre completo", min_length=3, max_length=100,
    help_text="Introduce nombre y apellidos.",
    error_messages={"required": "Debes introducir tu nombre."})
```
## 4.3. Campo frente a widget
El campo determina el tipo y validación; el widget determina el HTML. Un CharField puede representarse con TextInput o Textarea.

| Widget | Representación |
|---|---|
| TextInput | Texto |
| Textarea | Texto multilínea |
| PasswordInput | Contraseña |
| NumberInput | Número |
| Select | Desplegable |
| RadioSelect | Botones de opción |
| CheckboxInput | Casilla |
| CheckboxSelectMultiple | Varias casillas |
| DateInput | Fecha |

## 4.4. Personalización
```python
nombre = forms.CharField(widget=forms.TextInput(attrs={
    "class": "form-control", "placeholder": "Introduce tu nombre"}))
observaciones = forms.CharField(required=False, widget=forms.Textarea(attrs={"rows": 4}))
fecha = forms.DateField(widget=forms.DateInput(attrs={"type": "date"}, format="%Y-%m-%d"))
```
## 4.5. Selección
```python
class PreferenciasForm(forms.Form):
    TIPOS = [("concierto", "Concierto"), ("teatro", "Teatro"), ("taller", "Taller")]
    tipo = forms.ChoiceField(choices=TIPOS, widget=forms.RadioSelect)
    tipos = forms.MultipleChoiceField(choices=TIPOS, widget=forms.CheckboxSelectMultiple)
```
Cada pareja contiene el valor interno y la etiqueta visible. ChoiceField devuelve una cadena y MultipleChoiceField una lista.

## Actividad
Crea un formulario de preferencias con nombre, correo, actividades favoritas, fecha, turno, presupuesto y observaciones. Personaliza etiquetas, widgets y ayudas.

---

[← Anterior](03-formularios-django-form.md) | [Índice](README.md) | [Siguiente →](05-validacion-de-formularios.md)
