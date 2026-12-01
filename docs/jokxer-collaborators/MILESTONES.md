# Hitos y evidencias — Jokxer Collaborators

[Índice de Collaborators](README.md) · [Plan Maestro](../../PLAN-MAESTRO.md) · [Hoja de ruta](ROADMAP.md) · [Seguridad](SECURITY.md)

_Corte documental: 28 de noviembre de 2026 (Santo Domingo; 29 de noviembre UTC)._

Los detalles de implementación y resultados de pruebas de seguridad proceden del informe del entorno de desarrollo. La observación de la interfaz procede de una captura del panel privado con una cuenta de prueba. Estas evidencias no equivalen a una auditoría independiente ni a un lanzamiento en producción.

## Fase 1 — Arquitectura y cimentación

**Completada según el informe técnico.**

- Auditoría de la SPA React/TypeScript y su infraestructura existente.
- Definición de módulos, tipos de dominio, permisos y rutas futuras.
- Modelo conceptual de colaboradores, invitaciones, proyectos, recursos, revisión, publicación y notificaciones.
- Documentación de arquitectura, seguridad, integraciones, pruebas y hoja de ruta.
- Build, verificación de tipos y lint reportados sin errores bloqueantes.
- Sin directorio público de colaboradores ni rutas activas en esta fase.

## Fase 2 — Identidades y administración

**Implementada según el informe técnico; comprobaciones de base de datos reportadas como satisfactorias.**

- Perfiles, invitaciones y auditoría con controles de acceso.
- Acceso por invitación y recuperación de cuenta.
- Panel privado de administración y panel básico del colaborador.
- Gestión administrativa de usuarios, invitaciones y auditoría.
- Rutas privadas compatibles con acceso directo, refresh e historial.
- Medidas contra abuso en el formulario de contacto.
- Typecheck, lint y build reportados como correctos.

## Revisión de Fase 2

**Se incorporaron** búsqueda en el panel, filtro de auditoría, confirmaciones para acciones delicadas y fecha de incorporación. También se añadieron avisos de activación, suspensión y reactivación, y una acción compensatoria si falla un alta.

Están documentados en la implementación; Bolt reportó el redespliegue y sus verificaciones de calidad. Eso no sustituye comprobar los avisos en el buzón ni validar recuperación o suspensión con una cuenta de prueba. No hay directorio ni perfiles públicos.

## Cómo leer la evidencia

| Tipo | Qué significa en este caso |
|---|---|
| Observado con una cuenta de prueba | Se recibió una invitación, se activó la cuenta y se abrió el panel. |
| Incorporado en el código | Se añadió búsqueda, filtro, confirmaciones y avisos; su presencia no equivale a validar la entrega del correo ni el efecto de suspender una cuenta. |
| Previsto | Edición de contenido, aprobación y perfiles públicos son fases posteriores. |

## Validación operativa observada

- El panel privado del colaborador abrió con una cuenta de prueba activa.
- La captura confirma acceso visual a ese panel, no todos los flujos de invitación ni de correo.
- **Pendiente:** ejecutar la acción de suspensión y confirmar cierre de la sesión existente, bloqueo de reingreso y denegación de operaciones directas.
- Se registró la recepción y activación de una invitación de prueba. La recuperación de acceso por correo y la prueba de suspensión siguen pendientes.

### Mapa del flujo de acceso

![Administración invita; el colaborador activa y abre su panel. Recuperación y suspensión por validar; perfiles públicos en fase futura.](../../assets/diagramas/flujo-collaborators.svg)

El dibujo distingue responsabilidades y estados. La tabla siguiente conserva el criterio de cada prueba.

### Flujos de prueba

| Flujo | Estado | Criterio |
|---|---|---|
| Invitar | **Validado en una cuenta de prueba** | Invitación recibida. |
| Activar | **Validado en una cuenta de prueba** | La invitación permitió activar la cuenta. |
| Entrar al panel | **Validado en una cuenta de prueba** | Se observó el panel privado con la cuenta activa. |
| Recuperar acceso por correo | **Pendiente de validar** | Completar la recuperación y verificar el reingreso. |
| Suspender | **Pendiente de validar** | Confirmar cierre de sesión, bloqueo de reingreso y denegación de operaciones protegidas. |

**Indicador: 3 de 5 flujos con evidencia**, corte al 25 de noviembre de 2026. Es el alcance de esta lista de pruebas, no un porcentaje de avance del proyecto ni un lanzamiento a público.

## Cómo cerrar los dos flujos pendientes

Estos son criterios para una futura validación con una cuenta desechable en un entorno controlado, no resultados nuevos.

| Flujo | Evidencia mínima para marcarlo probado | Caso que no debe pasar |
|---|---|---|
| Recuperación de acceso | La cuenta de prueba solicita la recuperación, cambia la credencial y vuelve a entrar desde una sesión nueva. Registrar qué se observó y a qué hora, sin guardar enlaces o secretos. | Un enlace vencido o consumido no debe permitir otro cambio de credencial. |
| Suspensión | Con una sesión ya abierta, suspender la cuenta de prueba desde el panel administrativo. Comprobar la pérdida de acceso protegido, el bloqueo del reingreso y la denegación de una operación de prueba permitida antes de suspenderla. | Una sesión anterior no debe continuar accediendo a datos u operaciones protegidos tras constatar la revocación. |

Al cerrar cada flujo, registrar el entorno, fecha y resultado de cada comprobación. Hasta entonces, el indicador permanece en **3 de 5 flujos con evidencia**.

## Publicación

El sitio personal sigue separado del módulo privado. No se publican perfiles de colaboradores, datos de cuenta, tokens, instrucciones privilegiadas ni detalles internos de infraestructura.

[Volver a la vitrina pública](../../README.md#jokxer-collaborators).

## Siguiente evidencia que ampliaría el indicador

- **Recuperación:** observar correo en el buzón de prueba, recuperar acceso en una sesión nueva y confirmar que el enlace usado no permite repetir el cambio. La pantalla de confirmación no prueba entrega.
- **Suspensión:** observar rechazo tanto desde una sesión ya abierta como en un nuevo inicio, y confirmar en el servidor que una operación protegida no sigue disponible. El panel de administración por sí solo no demuestra el bloqueo.

Hasta completar ambos casos se mantiene **3 de 5**. La evidencia pública se limita a escenario y resultado, sin correos ni enlaces de acceso. [Ver estado de los cinco flujos](#flujos-de-prueba).
