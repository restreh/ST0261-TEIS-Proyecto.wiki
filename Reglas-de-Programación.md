## Reglas Generales

- **PEP 8:**  
  Todos los miembros del equipo deben seguir las convenciones de estilo PEP 8 para Python (nombres de variables, indentación, líneas máximas, etc.).

- **Nombres descriptivos:**  
  Usar nombres claros y descriptivos para variables, funciones, clases y archivos.  
  Ejemplo: `ProductDetailView`, `cart_items`, `get_default_image_url`, etc.

- **Separación de responsabilidades:**  
  Mantener la lógica de negocio en los modelos y helpers, y dejar la lógica de presentación en las vistas y templates.  
  Evitar duplicar código, reutilizar funciones y utilizar mixins y herencia cuando sea necesario.

- **Documentación y Comentarios:**  
  Comentar el código de forma clara, concisa y precisa.

- **Configuración Sensible:**  
  Configurar datos sensibles (SECRET_KEY, credenciales, etc.) mediante variables de entorno y archivos `.env`.

---

## Modelos

- **Nombres y Verbose Names:**  
  Los modelos deben tener nombres en singular. Definir en cada modelo la clase `Meta` con los atributos `verbose_name` y `verbose_name_plural` en español.
  
- **Método `__str__`:**  
  Implementar el método `__str__` para que cada instancia tenga una representación legible.

- **Validaciones y Limpieza:**  
  Utilizar métodos `clean()` y validadores para asegurar la integridad de los datos.

- **Lógica en Modelos:**  
  Colocar métodos que encapsulen la lógica de negocio (por ejemplo, para calcular precios, generar SKU, etc.) en los modelos, evitando sobrecargar las vistas.

- **Uso de Signals:**  
  Utilizar signals (como `post_save`) para crear o actualizar objetos relacionados (por ejemplo, crear el perfil de un usuario al crearse).

---

## Vistas (Controladores)

- **Herencia de Vistas Genéricas:**  
  Siempre que sea posible, utilizar vistas genéricas de Django (ListView, DetailView, CreateView, UpdateView, DeleteView) para mantener un código limpio y reutilizable.

- **Extensión de Base:**  
  Todas las vistas deben renderizar templates que extiendan `base.html` para mantener la consistencia de la interfaz.

- **Protección de Vistas:**  
  Usar `LoginRequiredMixin` o decoradores `@login_required` en aquellas vistas que requieran autenticación.

- **Separación de Lógica:**  
  Mover la lógica de presentación a los templates y dejar la lógica de negocio en los modelos y formularios.

- **Manejo de Errores y Mensajes:**  
  Utilizar el framework de mensajes de Django para notificar errores y éxitos al usuario.

---

## Templates

- **Formato HTML:**  
  Todos los templates deben ser archivos HTML ubicados en el directorio `templates/` y deben utilizar el motor de plantillas de Django.

- **Extensión de Base:**  
  Cada template debe extender de `base.html` (o el archivo base que se haya definido) para mantener la consistencia de la interfaz.

- **Separación de Lógica:**  
  Evitar incluir lógica de negocio en los templates; concentrarse en la presentación.

- **Formularios y Seguridad:**  
  Incluir `{% csrf_token %}` en todos los formularios que utilicen métodos POST.

- **Carga de Archivos Estáticos:**  
  Usar `{% load static %}` para referenciar archivos CSS, JavaScript e imágenes.

- **JavaScript Externo:**  
  Siempre que sea posible, mover el código JavaScript a archivos externos ubicados en la carpeta `static/`, para evitar inline scripts y mejorar la seguridad.

---

## URLs / Rutas

- **Rutas Asociadas a Vistas:**  
  Toda ruta definida en `urls.py` debe estar asociada a una vista, ya sea una función o una clase.

- **Nombres de URL:**  
  Usar el atributo `name` en las rutas para facilitar la reversión de URLs en templates y vistas.

- **Organización:**  
  Agrupar las rutas por funcionalidad y, si es necesario, utilizar namespaces para separar las distintas aplicaciones.

---

## Archivos Estáticos y Media

- **Archivos Estáticos:**  
  - Colocar todos los archivos CSS, JavaScript, y recursos (como imágenes no subidas por usuarios) en la carpeta `static/`.  
  - Configurar en `settings.py`:
    ```python
    STATIC_URL = '/static/'
    STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
    STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
    ```
- **Archivos Media:**  
  - Configurar `MEDIA_URL` y `MEDIA_ROOT` para los archivos subidos por los usuarios:
    ```python
    MEDIA_URL = '/media/'
    MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
    ```

---

## Seguridad

- **CSRF Protection:**  
  Incluir siempre `{% csrf_token %}` en formularios y usar el middleware de CSRF de Django.

- **XSS:**  
  No incluir datos no escapados en los templates. Utilizar filtros de escape cuando sea necesario y mover el JavaScript a archivos externos.

---