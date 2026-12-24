# Nitro

Landing page y portafolio web para **Nitro**, una agencia de desarrollo web y móvil construida con HTML5, CSS3 y JavaScript puro, enfocada en presentar proyectos realizados, servicios, planes de desarrollo, equipo, reseñas, preguntas frecuentes y contacto directo por WhatsApp.

![Vista previa de Nitro](https://github.com/user-attachments/assets/068d27d2-97da-460b-88be-606c1e3484ad)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Boxicons](https://img.shields.io/badge/Boxicons-2.1.4-24292F?style=flat-square)](https://boxicons.com/)

---

## ¿Qué hace?

Nitro presenta la oferta comercial y el portafolio de la agencia en una sola página responsiva:

- **Barra de navegación fija (`#navbar`)**: Enlaces a las secciones principales y cambio de estilo al hacer scroll.
- **Sección hero (`#home`)**: Propuesta de valor, llamadas a la acción hacia WhatsApp y planes, y bloque de prueba social.
- **Carrusel infinito de proyectos (`#proyectos`)**: Muestra trabajos terminados (*Dental*, *ServiComida*, *Medix*, *Shopy*, *LM - Monitor de Dólar*, *EvilIP* y *Quantum*) con vista previa en imágenes, etiquetas de tecnologías, enlaces a demo/repositorio y navegación con flechas mediante clonación de nodos en JavaScript.
- **Servicios en diseño bento (`#sobre-nosotros`)**: Resumen de desarrollo de aplicaciones a medida, tecnologías modernas (React Native, Laravel, PHP y móvil), desarrollo full-stack e integración con APIs e IA.
- **Planes de desarrollo (`#planes`)**: Comparativa en tres niveles (*Bronce - Landing Page*, *Plata - Web Corporativa* y *Oro - Sistema Web / App*) con precios de referencia, entregables y botones de solicitud directa por WhatsApp.
- **Equipo (`#equipo`)**: Tarjetas de presentación de los integrantes con rol, breve biografía y enlaces a GitHub/LinkedIn.
- **Reseñas en marquee**: Cinta de opiniones de clientes con desplazamiento continuo.
- **Preguntas frecuentes (`#faq`)**: Acordeón interactivo con atributos `aria-expanded` que cierra automáticamente los demás ítems al abrir uno nuevo.
- **Contacto directo (`#contacto`)**: Banner de llamado a la acción y botón flotante de WhatsApp con mensajes predefinidos.

## Requisitos y stack

No requiere backend ni proceso de compilación; solo un navegador web moderno (y opcionalmente un servidor estático local).

| Capa | Herramienta | Uso práctico |
| :--- | :--- | :--- |
| Estructura | HTML5 | Maquetado semántico de todas las secciones en `index.html` |
| Estilos | CSS3 (`style.css` / `style.min.css`) | Diseño responsivo, hero geométrico, tarjetas glass/bento, planes, marquee y animaciones |
| Interactividad | JavaScript (`main.js` / `main.min.js`) | Navbar al hacer scroll, carrusel infinito con controles y acordeón de preguntas frecuentes |
| Iconografía | Boxicons 2.1.4 (CDN) | Iconos de interfaz, redes sociales, WhatsApp y controles |
| Tipografía | Google Fonts (`Nunito`) | Fuente principal del sitio (`400`, `600`, `800`) |
| Assets | Imágenes locales (`img/`) | Favicon/logo, capturas de proyectos y retratos del equipo |

## Instalación local

```bash
git clone https://github.com/CristianXDev/nitrov2.git
cd nitrov2
```

Abre `index.html` directamente en tu navegador, o levanta un servidor estático local si prefieres probarlo por HTTP:

```bash
# Con Python 3
python3 -m http.server 8000

# O con Node.js (npx)
npx serve .
```

Luego visita `http://localhost:8000` (o el puerto que indique `serve`).

> Si realizas cambios en `css/style.css` o `js/main.js`, recuerda actualizar también sus versiones minificadas (`css/style.min.css` y `js/main.min.js`), ya que `index.html` carga los archivos `.min`.

## Secciones principales

| Ancla | Descripción |
| :--- | :--- |
| `#home` | Hero principal con propuesta de valor, botones de acción y prueba social |
| `#proyectos` | Carrusel interactivo de proyectos terminados con enlaces a demo y repositorio |
| `#sobre-nosotros` | Tarjetas bento de servicios y tecnologías |
| `#planes` | Planes de desarrollo (*Bronce*, *Plata* y *Oro*) con contacto por WhatsApp |
| `#equipo` | Miembros del equipo y sus enlaces profesionales |
| `#faq` | Acordeón de preguntas frecuentes |
| `#contacto` | Banner de cierre para iniciar un proyecto por WhatsApp |

## Estructura destacada

```text
nitrov2/
├── css/
│   ├── style.css       # Estilos fuente del sitio
│   └── style.min.css   # Estilos minificados cargados por index.html
├── img/
│   ├── favicon/        # Logo y favicon (logo.png)
│   ├── others/         # Recursos gráficos adicionales (bloub.gif)
│   ├── project/        # Capturas de los proyectos del portafolio
│   └── team/           # Fotografías de los integrantes del equipo
├── js/
│   ├── main.js         # Lógica fuente (navbar, carrusel y FAQ)
│   └── main.min.js     # Script minificado cargado por index.html
├── index.html          # Página principal con todas las secciones
└── README.md
```

## Licencia

Este repositorio no incluye actualmente un archivo `LICENSE`.
