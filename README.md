# Copal Inc — Website

Sitio web corporativo de **Copal Inc**, una empresa de transformación digital, desarrollo y consultoría con sede en Ciudad de México. Construido como un único archivo HTML estático, desplegado en GitHub Pages con dominio personalizado.

---

## Tecnologías

| Herramienta | Uso |
|---|---|
| HTML5 + CSS3 + JavaScript | Todo el sitio, sin frameworks ni build |
| [FormSubmit.co](https://formsubmit.co) | Envío del formulario de contacto sin backend |
| Google Fonts | Familjen Grotesk |
| GitHub Pages | Hosting estático |

---

## Estructura del proyecto

```
website/
├── index.html           # Todo el sitio (HTML + CSS + JS)
├── img/copal_tree.svg   # Logo y favicon
├── img/copal_logo.png   # Logo original
├── img/team/            # Fotos del equipo (480×600, JPG)
├── CNAME                # Dominio personalizado: copalinc.com
└── README.md
```

---

## Secciones del sitio

1. **Hero**: promesa principal y árbol
2. **Servicios**: Transformación digital, Desarrollo, Consultoría
3. **Proyectos**: casos sin nombre de cliente ni enlaces
4. **Proceso**: 5 pasos
5. **Nosotros**: quiénes son y cómo trabajan
6. **Equipo**
7. **Contacto**: formulario y datos

---

## Bilingüe (ES / EN)

El idioma inicial es inglés si el navegador está en inglés y español en cualquier otro caso. Al usar el toggle **ES / EN**, la preferencia se guarda en `localStorage` (`copal-lang`).

Para editar un texto, cambia el español directamente en el HTML y el inglés en el objeto `en` al final de `index.html`, con la misma clave que el atributo `data-i18n`.

---

## Formulario de contacto

El formulario usa **[FormSubmit.co](https://formsubmit.co)**, un servicio gratuito que reenvía submissions a tu email sin necesidad de backend ni registro previo.

### Configuración (solo una vez)

1. La primera vez que alguien envíe el formulario, FormSubmit enviará un **correo de activación** a `contacto@copalinc.com`
2. Haz clic en el link de activación en ese correo
3. A partir de ahí, todos los mensajes del formulario llegarán automáticamente

### Cambiar el email de destino

Busca `contacto@copalinc.com` en `index.html` y reemplaza todas las apariciones.

### Campos del formulario

| Campo | Nombre | Requerido |
|---|---|---|
| Nombre | `nombre` | Sí |
| Empresa | `empresa` | No |
| Email | `email` | Sí |
| Servicio | `servicio` | No |
| Mensaje | `mensaje` | Sí |

---

## Desarrollo local

No requiere build ni dependencias. Basta con abrir `index.html` en un navegador, o servir con cualquier servidor HTTP estático:

```bash
# Con Python
python3 -m http.server 8000

# Con Node.js (npx)
npx serve .

# Con VS Code: extensión Live Server
```

---

## Despliegue (GitHub Pages)

El sitio se despliega automáticamente en cada push a la rama `main`.

- **Repositorio:** `github.com/[usuario]/website`
- **Dominio:** `copalinc.com` (configurado en `CNAME`)
- **Rama de despliegue:** `main` (raíz del repositorio)

### Configurar dominio personalizado

1. El archivo `CNAME` ya contiene `copalinc.com`
2. En el proveedor de DNS, apunta los registros A a las IPs de GitHub Pages:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
3. En la configuración del repositorio → Pages → Custom domain → ingresa `copalinc.com`

---

## Actualizar contenido

### Agregar un miembro del equipo

Duplica un `<li>` dentro de `<ul class="people">` en `index.html`, cambia las claves `data-i18n` y agrega su traducción en `en`. La foto debe ser vertical 4:5 (480×600), con la cara centrada; el CSS la pasa a blanco y negro.

### Modificar servicios

Edita la sección `<!-- ===== SERVICES ===== -->` y las claves `svc_*` del objeto `en`.

---

## Contacto

- **Email:** contacto@copalinc.com
- **Instagram:** [@copal.inc](https://instagram.com/copal.inc)
- **LinkedIn:** [Eithan Treviño](https://linkedin.com/in/eithan-trevino)
