# Plan Maestro público · Jokxer.dev y Jokxer Collaborators

[Vista visual: Cómo evolucionó el portafolio](README.md#cómo-evolucionó-el-portafolio)

[Inicio](README.md) · [Jokxer.dev](https://jokxer.dev/) · [Hitos de Collaborators](docs/jokxer-collaborators/MILESTONES.md) · [Hoja de ruta](docs/jokxer-collaborators/ROADMAP.md)

## Propósito y alcance

Construir un portafolio web que conecte mi trabajo, intereses y proyectos, y preparar un espacio para que colaboradores invitados presenten su propio trabajo con revisión previa. Esta vitrina explica las decisiones y la evidencia sin distribuir la implementación privada ni ofrecer acceso a cuentas de prueba.

## Estado actual

**Corte documental:** 28 de noviembre de 2026 (Santo Domingo; 29 de noviembre UTC). Jokxer.dev permanece en Bolt; el piloto de hosting del NAS es independiente. Collaborators sigue privado, sin perfiles publicados. La revisión de Fase 2 amplió la administración y los avisos, pero la evidencia operativa sigue en **3 de 5 flujos** de la misma cuenta de prueba. Recuperación y suspensión no se dan por aprobadas.

**Evidencia visual del 7 de diciembre:** la [reseña del sitio](docs/sitio-web.md#reseña-de-una-página-gamer-a-un-portafolio-con-identidad-propia) documenta los hitos desde Google Sites, la J de la pestaña y la paleta de las cinco secciones. No cambia el estado de Collaborators.

## Historia y decisiones por fase

| Fase | Qué hice | Resultado y límite |
|---|---|---|
| Portafolio web | Reuní las secciones Personal, Profesional, Gamer, Fútbol y Contacto, con navegación adaptable y un estilo distinto por área. | Sitio público; el módulo privado no forma parte de la navegación pública. |
| Contacto y SEO | Integré un formulario con correo transaccional y preparé señales para buscadores, como metadatos y sitemap. | No se publican métricas de tráfico ni se supone que toda la web esté indexada. |
| Identidad de Collaborators | Diseñé la invitación como entrada al panel, sin autorregistro. | Una cuenta de prueba recibió y activó la invitación y entró al panel. |
| Edición y revisión | Definí la secuencia de perfil, portafolio, revisión y publicación. | Son entregas futuras. No se muestran perfiles públicos de colaboradores. |
| Revisión de Fase 2 | Búsqueda de colaboradores, filtro de auditoría, confirmaciones, fecha de incorporación y avisos de cuenta. | [Hitos de la revisión](docs/jokxer-collaborators/MILESTONES.md#revisión-de-fase-2); no sube el indicador de flujos. |

## Tecnologías y para qué las uso

| Tecnología | Uso en el proyecto |
|---|---|
| React, TypeScript, Vite y Tailwind CSS | Construir la interfaz, mantener componentes y adaptar el diseño a distintas pantallas. |
| Bolt | Alojar Jokxer.dev y aprovechar la infraestructura gestionada del proyecto. |
| Cloudflare | Gestionar el dominio y sus registros DNS; no se presenta como el proveedor de hosting de Jokxer.dev. |
| Google Search Console | Dar seguimiento a la presencia de Jokxer.dev en la búsqueda de Google y revisar señales de indexación y sitemap. |
| Resend | Enviar correo del formulario y las invitaciones de Collaborators; la entrega de una invitación fue documentada. |

Tailscale se utiliza en la [infraestructura privada de HomeLab](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/PLAN-MAESTRO.md), no para visitar el portafolio ni iniciar sesión como colaborador.

## Resultados y evidencia

- [Jokxer.dev](https://jokxer.dev/): portafolio público. [Diseño, navegación y SEO](docs/sitio-web.md).
- [Hitos y pruebas](docs/jokxer-collaborators/MILESTONES.md#flujos-de-prueba): 3 de 5 flujos con evidencia acotada. Este indicador no es un porcentaje de desarrollo ni un lanzamiento.
- [Arquitectura](docs/jokxer-collaborators/ARCHITECTURE.md) y [seguridad](docs/jokxer-collaborators/SECURITY.md): diseño y límites del módulo.

## Pendientes priorizados y próximos hitos

1. **Cerrar pruebas de acceso.** Documentar recuperación y suspensión con cuentas de prueba antes de abrir nuevas funciones.
2. **Desarrollar perfiles y portafolios.** Verificar edición por el titular y privacidad de los recursos.
3. **Habilitar revisión editorial.** Probar borrador, aprobación y reversión antes de publicar un perfil.
4. **Preparar el lanzamiento controlado.** Validar recepción de avisos y accesibilidad; publicar solo tras revisión y autorización.

## Sugerencias

- Publicar un hito cuando haya un resultado comprobable y enlazar su evidencia.
- Revisar el portafolio en móvil y con teclado antes de añadir nuevas vistas.
