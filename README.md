# Portafolio - Diana Hinestroza

Portafolio web personal de Diana Hinestroza, ingeniera electrónica y desarrolladora Full Stack. Presenta mi perfil, habilidades, experiencia, formación, proyectos y datos de contacto.

 **Sitio web:** [catheleen94h.github.io/portafolio](https://catheleen94h.github.io/portafolio/)

##  Secciones

| Sección         | Contenido |
|-----------------|-----------|
| **Inicio**      | Presentación, GIF de saludo, accesos a Proyectos y Contacto, y carrusel de habilidades blandas |
| **Sobre mí**    | Perfil, descarga de la hoja de vida, experiencia, formación y cursos |
| **Habilidades** | Tecnologías, electrónica y automatización, metodologías, habilidades blandas e idiomas |
| **Proyectos**   | Proyectos de software y electrónica, con filtros por categoría |
| **Contacto**    | Correo, LinkedIn, GitHub y ubicación |

##  Características

- Diseño responsivo para computador, tableta y celular.
- Barra de navegación reutilizable, cargada con `fetch`, y menú hamburguesa en pantallas pequeñas.
- Filtro de proyectos: Todos, Software y Electrónica.
- Animaciones con CSS, como el carrusel de habilidades y la entrada de las tarjetas.
- Soporte para la preferencia de movimiento reducido (`prefers-reduced-motion`) en Habilidades, Proyectos y Contacto.
- Botón para descargar la hoja de vida en PDF.

##  Tecnologías

- HTML5
- CSS3 (variables, Flexbox, Grid, animaciones y media queries)
- JavaScript sin frameworks (DOM, eventos y Fetch API)
- Google Fonts (Poppins)
- GitHub Pages

## Estructura del proyecto

```
portafolio/
├── assets/
│   ├── docs/        # Hoja de vida en PDF
│   └── img/         # Imágenes, GIF e iconos
├── componentes/     # Navbar y páginas internas
├── css/             # Estilos
├── js/              # Interactividad
└── index.html       # Página de inicio
```

## Ejecución local

1. Clona el repositorio:

   ```bash
   git clone https://github.com/catheleen94h/portafolio.git
   cd portafolio
   ```

2. Abre la carpeta en VS Code.

3. Haz clic derecho sobre `index.html` y selecciona **Open with Live Server**.

> Usa un servidor local. Si abres `index.html` con doble clic, el navegador normalmente bloquea la carga de la barra de navegación con `fetch`.

