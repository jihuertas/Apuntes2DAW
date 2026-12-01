# Bloque 09. Protección CSRF

[← Índice de la unidad](README.md)

## 9.1. Concepto
Cross-Site Request Forgery es una falsificación de peticiones entre sitios. Una página externa puede intentar provocar operaciones no deseadas aprovechando la sesión del usuario en otra aplicación.

## 9.2. Protección Django
```mermaid
sequenceDiagram
 Navegador->>Django: GET formulario
 Django-->>Navegador: HTML con token CSRF
 Navegador->>Django: POST datos y token
 Django->>Django: Verificar token y origen cuando corresponda
 Django-->>Navegador: Respuesta o 403
```
```html
<form method="post">
    {% csrf_token %}
    {{ formulario.as_p }}
    <button>Guardar</button>
</form>
```
Django genera un input oculto llamado csrfmiddlewaretoken. El middleware `django.middleware.csrf.CsrfViewMiddleware` realiza las comprobaciones correspondientes y está normalmente habilitado por defecto.

## 9.3. Error 403
Si falta el token o falla la comprobación, Django puede devolver HTTP 403. Revisa la plantilla, cookies y configuración de orígenes de confianza si procede. No desactives la protección para resolver el error.

| Mecanismo | Finalidad |
|---|---|
| Autenticación | Identificar al usuario |
| Autorización | Comprobar permisos |
| CSRF | Evitar peticiones falsificadas |
| Validación | Comprobar datos |
| HTTPS | Proteger la transmisión |

## Actividad
En desarrollo, elimina temporalmente csrf_token de un formulario POST, observa el error y restaura la etiqueta. Explica por qué CSRF no sustituye a los permisos.

---

[← Anterior](08-procesamiento-y-persistencia.md) | [Índice](README.md) | [Siguiente →](10-carga-y-tratamiento-de-ficheros.md)
