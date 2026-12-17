# Jokxer.dev · Sitio público

[Volver a la vitrina](../README.md) · [Plan Maestro](../PLAN-MAESTRO.md) · [Abrir Jokxer.dev](https://jokxer.dev/)

[Ver mapa de la web](../README.md#mapa-de-la-web) · [Qué se puede comprobar](evidencia-y-alcance.md).

El portafolio reúne Personal, Profesional, Gamer, Fútbol y Contacto. Conserva una identidad visual por sección; Most Wanted tiene una vista interna desde Gamer. La navegación selecciona secciones dentro de la aplicación y no presenta todas como páginas de búsqueda independientes.

| Tecnología | Qué aporta |
|---|---|
| React, TypeScript, Vite y Tailwind CSS | Componentes, navegación y estilos adaptables. |
| Bolt y Cloudflare | Bolt aloja la aplicación; Cloudflare gestiona el dominio y DNS. |
| Search Console | Permite seguir la presencia en Google; no se publica un recuento de posiciones o clics. |
| Resend | Correo transaccional del sitio y del módulo privado, con validación por tipo de mensaje. |

El código incorpora la portada canónica, sitemap, reglas de rastreo y una imagen profesional para compartir mediante Open Graph. Eso no garantiza cómo se mostrará en cada red ni un resultado de indexación. Quedan por repetir la revisión de accesibilidad en móvil y teclado, y las pruebas de vista previa y del formulario.

El portal académico y el piloto de HomeLab son proyectos separados. Tailscale no es un requisito para visitar el portafolio.

## Reseña: de una página Gamer a un portafolio con identidad propia

[Ver la galería de identidades Jokxer](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/docs/diseno/identidades-jokxer.md).

El punto de partida fue una página en Google Sites enfocada en videojuegos. Cuando pasé a Bolt conservé el trabajo editorial que ya tenía, como la serie de *Most Wanted*, pero no copié el diseño. Construí un portafolio en React que permite saltar entre mis proyectos, mi trayectoria y mis intereses sin mezclar sus contenidos.

| Hito | Qué cambió |
|---|---|
| Octubre · Base | La versión inicial en Bolt organizó Personal, Profesional y Gamer. El sitio dejó de depender de la estructura del portal Gamer anterior. |
| 25 de octubre · Dominio e identidad de pestaña | La **J ámbar y dorada sobre negro** sustituyó al icono de Vite. El HTML referencia formatos para pestañas y dispositivos, incluida la variante táctil. |
| Noviembre · Navegación y servicios | La web pasó a cinco secciones: Personal, Profesional, Gamer, Fútbol y Contacto. Preparé metadatos y sitemap; Resend atiende el correo transaccional. El espacio separado de Collaborators avanzó por invitación y sigue privado. |
| 7 de diciembre · Evidencia visual | Se incorporaron la captura de la sección Personal y el diseño original de su favicon. Es evidencia del diseño, no una fecha nueva de lanzamiento. |

### La portada y su marca en el navegador

[![Vista real de Personal en Jokxer.dev: retrato a la izquierda, presentación a la derecha y cinco secciones en la navegación](../assets/identidad/jokxer-dev-vista-personal.png)](../assets/identidad/jokxer-dev-vista-personal.png)

*Vista de escritorio de la sección Personal. El retrato y el bloque de presentación organizan la portada en dos columnas; la navegación superior mantiene a la vista las otras cuatro secciones.*

<img src="../assets/identidad/favicon-jokxer.png" alt="Diseño original del favicon: una J ornamental ámbar sobre fondo negro" width="112">

**Qué hace reconocible el diseño.** Un fondo oscuro común mantiene la continuidad. Personal y Contacto usan acentos ámbar, Profesional azul, Gamer verde lima y Fútbol verde bosque. La J de la pestaña permanece estable aunque cambie el color de la sección. El favicon identifica el sitio en el navegador; no es la tarjeta Open Graph que se ve al compartir un enlace.

Las fechas describen hitos de producto y diseño, no versiones semánticas. La captura no sustituye una comprobación en otro navegador, una revisión en móvil o una medición de indexación.

## Tres recorridos para conocer el sitio

1. **Visitar:** abrir la portada pública, recorrer las cinco vistas y abrir Most Wanted desde Gamer. Esto muestra navegación, no cinco URL independientes.
2. **Verificar:** consultar el [registro de Collaborators](jokxer-collaborators/MILESTONES.md#cómo-leer-la-evidencia) para distinguir lo observado del trabajo futuro.
3. **Entender el despliegue:** revisar el [Plan Maestro](../PLAN-MAESTRO.md#tecnologías-y-para-qué-las-uso); el dominio, el hosting y el correo cumplen funciones diferentes.
