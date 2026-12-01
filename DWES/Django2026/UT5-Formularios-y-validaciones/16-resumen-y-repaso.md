# Bloque 16. Resumen y repaso

[← Índice de la unidad](README.md)

## 16.1. Patrón fundamental
```python
def procesar_formulario(request):
    if request.method == "POST":
        formulario = MiFormulario(request.POST)
        if formulario.is_valid():
            # Procesar datos validados
            return redirect("pagina_destino")
    else:
        formulario = MiFormulario()
    return render(request, "formulario.html", {"formulario": formulario})
```
## 16.2. Referencia rápida
| Instrucción | Función |
|---|---|
| request.GET.get / POST.get | Recuperar parámetro |
| getlist | Varios valores |
| request.FILES | Archivos |
| Form / ModelForm | Formularios |
| is_valid | Validar |
| cleaned_data | Datos convertidos |
| errors | Errores |
| clean_campo / clean | Validación personalizada |
| add_error | Asociar error |
| save | Guardar |
| save(commit=False) | Instancia sin guardar |
| save_m2m | Relaciones múltiples |
| instance | Objeto existente |
| redirect | Redirección |
| csrf_token | Protección CSRF |

## 16.3. Errores frecuentes
| Problema | Solución |
|---|---|
| 403 | Revisar CSRF |
| Datos ausentes | Revisar name |
| cleaned_data ausente | Ejecutar is_valid |
| No guarda | Revisar save |
| Duplica al editar | Indicar instance |
| Pierde datos | Conservar formulario vinculado |
| No recibe archivos | multipart y FILES |
| No muestra imágenes | MEDIA y almacenamiento |
| Reenvío al recargar | PRG |
| Pierde relaciones | save_m2m |
| Acepta datos incorrectos | Validar en servidor |
| Edita registros ajenos | Comprobar permisos |

## 16.4. Preguntas de repaso
1. ¿Qué diferencias existen entre GET y POST?
2. ¿Qué diferencia existe entre request.POST y cleaned_data?
3. ¿Qué diferencia existe entre campo y widget?
4. ¿Qué ventajas proporciona Form?
5. ¿Cuándo utilizar ModelForm?
6. ¿Qué es un formulario vinculado?
7. ¿Qué hace is_valid?
8. ¿Qué diferencia existe entre clean_email y clean?
9. ¿Para qué sirve instance?
10. ¿Qué utilidad tiene commit=False?
11. ¿Qué es PRG?
12. ¿Qué función tiene CSRF?
13. ¿Por qué utilizar request.FILES?
14. ¿Qué diferencia existe entre static y media?
15. ¿Por qué no basta validar en JavaScript?
16. ¿Qué ventajas aportan las librerías externas?

## 16.5. Documentación
- [Formularios](https://docs.djangoproject.com/en/stable/topics/forms/)
- [Campos](https://docs.djangoproject.com/en/stable/ref/forms/fields/)
- [Widgets](https://docs.djangoproject.com/en/stable/ref/forms/widgets/)
- [Validación](https://docs.djangoproject.com/en/stable/ref/forms/validation/)
- [ModelForm](https://docs.djangoproject.com/en/stable/topics/forms/modelforms/)
- [Formsets](https://docs.djangoproject.com/en/stable/topics/forms/formsets/)
- [CSRF](https://docs.djangoproject.com/en/stable/howto/csrf/)
- [Archivos](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/)
- [Crispy Forms](https://django-crispy-forms.readthedocs.io/)
- [Pillow](https://pillow.readthedocs.io/)

---

[← Anterior](15-practica-integradora.md) | [Índice](README.md)
