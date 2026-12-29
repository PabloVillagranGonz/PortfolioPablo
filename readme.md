<p align="center">
  <img src="assets/img/apple-touch-icon.png" alt="Pablo Villagrán González" width="120">
</p>

<h1 align="center">Pablo Villagrán González — Portfolio</h1>

<p align="center">
  <strong>Desarrollador Full-Stack</strong> · Java y Spring Boot · Angular · Flutter · APIs REST
</p>

<p align="center">
  <a href="https://pablovillagrangonz.github.io/PortfolioPablo/">🌐 Ver Portfolio</a> ·
  <a href="https://www.linkedin.com/in/pablo-villagrán-gonzález-98b4683a1">💼 LinkedIn</a> ·
  <a href="https://github.com/PabloVillagranGonz">🐙 GitHub</a>
</p>

---

## ⚡ Sobre mí

Desarrollador full-stack con base en **Java y Spring Boot** y experiencia profesional en frontend con **Angular** (Luce IT). Diseño de APIs REST seguras, bases de datos SQL y desarrollo multiplataforma con **Flutter**. Formación en DAM y estudios profesionales de música en el Conservatorio de Valladolid.

## 🛠️ Stack tecnológico

| Categoría | Tecnologías |
|-----------|-------------|
| **Backend** | Java · Spring Boot · Hibernate / JPA · APIs REST · JWT · WebSocket · Swagger |
| **Frontend** | Angular · TypeScript · React · Tailwind · HTML · CSS · JavaScript |
| **Móvil** | Flutter · Dart · React Native · Expo |
| **Bases de datos** | MySQL · PostgreSQL · MongoDB · Supabase |
| **Herramientas** | Git · GitHub |

## 🚀 Proyectos destacados

### 🦷 [Laboral](projects/laboral/laboral.html)
Proyecto propio: sistema **full-stack** de gestión de pedidos para laboratorios dentales ([demo](https://laboral-demo.vercel.app/login)).
Pizarra digital en tiempo real (tabla, Kanban, calendario, por técnico), notificaciones automáticas vía WebSocket y control de acceso por roles.
> Angular · Spring Boot · MySQL · JWT · WebSocket

### 📅 [Mi Día](projects/midia/midia.html)
App de **rutina diaria** con planificación dominical, en uso diario como PWA instalable ([demo](https://mi-dia-app-seven.vercel.app)).
Vista «ahora y después», rutina base por día, tareas que se arrastran, eventos que recortan la rutina, avisos Web Push, sincronización con Google Calendar y modo sin conexión.
> TypeScript · React Native (Expo) · Supabase · PostgreSQL · Jest

### 🎓 [PentaNet](projects/pentaNet/pentaNet.html)
Aplicación **full-stack** para gestionar conservatorios y escuelas de música ([demo](https://pentanet-demo.vercel.app)).
Cuatro roles (dirección, conserjería, profesorado y alumnado), notas y faltas en hoja tipo Excel, cabinas de estudio, mensajería interna con adjuntos y modo claro/oscuro.
> Flutter · Spring Boot 3 · Java 17 · MySQL · Flyway · JWT · Docker

### 🎵 [La Liga](projects/laliga/ligaweb.html)
SPA para grupo musical con secciones de inicio, biografía, calendario, galería y contacto; diseño responsive y componentes reutilizables.
> React · Tailwind · JavaScript

## 📂 Estructura del proyecto

```
Portfolio/
├── index.html              # Página principal
├── styles.css              # Estilos globales
├── assets/
│   ├── img/                # Imágenes y capturas
│   ├── js/                 # Scripts (lightbox, pestañas, menú, tema)
│   ├── emailJS/            # Integración EmailJS
│   └── archivos/           # CV descargable
├── sitemap.xml             # Mapa del sitio para buscadores
└── projects/
    ├── laboral/            # Detalle Laboral
    ├── midia/              # Detalle Mi Día
    ├── pentaNet/           # Detalle PentaNet (Inc. Gestión de Aulas)
    ├── laliga/             # Detalle La Liga
    └── project-detail.css  # Estilos compartidos
```

## 🔄 Mantenimiento reciente

**Septiembre 2026** — QA completa de responsive design (móvil, tablet y desktop) en las 5 páginas del sitio:
- Menú móvil: corregido el botón de cierre y el overlay del panel lateral.
- Páginas de proyecto (Laboral, PentaNet): corregido un bug que dejaba el contenido invisible en móvil hasta hacer scroll.
- Modo claro/oscuro: la preferencia ahora persiste correctamente al navegar entre páginas.
- Ajustes menores de imágenes y de cache-busting de estilos.

**Octubre 2026** — Revisión de diseño y coherencia de contenido:
- Tarjetas de proyecto: tecnologías como etiquetas discretas y botones de acción con icono, claramente diferenciados.
- Hero en tablet/móvil: foto junto al saludo; header de tablet en una sola línea.
- Trayectoria: fechas con meses en texto, descripción plegable por entrada y formato uniforme (puesto · empresa/centro · ciudad).
- Perfil unificado como Full-Stack, tecnologías alineadas con los proyectos y CV renombrado a `PabloVillagran_CV.pdf`.
- Tecnologías agrupadas en tarjetas por categoría (Backend, Frontend, Móvil, Datos y herramientas).
- Mismo header y menú en todas las páginas; contexto (fecha y autoría) en cada proyecto.
- Rendimiento: foto del hero en WebP (de 4,3 MB a 31 KB) y tema aplicado antes de pintar.
- SEO y accesibilidad: `sitemap.xml`, imágenes JPG para compartir en redes, contraste mínimo 4.5:1 en etiquetas y limpieza de CSS.
- Páginas de proyecto rediseñadas: hero con contexto y acciones, ficha rápida, funcionalidades en tarjetas, galería con pie de foto (pestañas por rol en PentaNet) y cierre con "Siguiente proyecto".

**Noviembre 2026** — Nuevo proyecto **Mi Día**: tarjeta en la portada, página de detalle con galería de capturas de móvil y enlace a la demo; tecnologías ampliadas con React Native, Expo, PostgreSQL y Supabase.

## 📄 Licencia

© Pablo Villagrán González — Todos los derechos reservados.
