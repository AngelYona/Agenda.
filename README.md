# Agenda profesional del formador

## Contenido
- Inicio con resumen.
- Calendario (estructura inicial).
- Cursos y grupos.
- Planificación de clases.
- Tareas y seguimiento.
- Materiales y recursos.
- Contactos con teléfonos, correos, empresa, categoría, dirección y observaciones.
- Festivos.

## Publicación en GitHub
1. Crea un repositorio nuevo en https://github.com/new, por ejemplo `agenda-formador`.
2. Sube estos archivos a la raíz del repositorio.
3. En Settings → Pages, selecciona Deploy from a branch, rama `main` y carpeta `/ (root)`.
4. Abre la URL publicada.

## Estado de esta entrega
Esta es una **primera maqueta funcional**: permite navegar, añadir y eliminar registros. Los datos se guardan en el almacenamiento local del navegador de ese dispositivo.

**Todavía no incluye inicio de sesión real, base de datos en la nube ni sincronización bidireccional con Google Calendar.** El archivo `firebase-config.example.js` es solo una plantilla; no activa la autenticación por sí mismo. La conexión con Firebase y Google Calendar requiere crear y configurar los proyectos, OAuth y reglas de seguridad antes de utilizar información personal.

No guardes datos sensibles ni datos reales del alumnado en esta versión inicial. GitHub Pages publica la web; ocultar el repositorio no convierte automáticamente la web en privada.
