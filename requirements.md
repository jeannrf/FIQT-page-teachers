# Documento de Requerimientos - FIQT Rank

Este documento detalla las especificaciones funcionales y no funcionales del proyecto **FIQT Rank**, una plataforma de evaluación docente para la comunidad de la Facultad de Ingeniería Química y Textil.

---

## 🎯 1. Requerimientos Funcionales

### A. Gestión de Profesores y Cursos
- **Directorio de Docentes:** El sistema debe contar con un listado completo de los docentes de la FIQT, incluyendo fotografía/avatar, nombre completo y los cursos que tienen asignados.
- **Buscador y Filtros:** El usuario debe poder buscar docentes mediante una barra de búsqueda (por nombre/apellido) y aplicar filtros por:
  - **Especialidad/Escuela:** Ingeniería Química o Ingeniería Textil.
  - **Ciclo Académico:** 1er al 10mo ciclo, electivos.
  - **Curso:** Nombre específico del curso.
- **Perfil Detallado:** El sistema debe mostrar una vista dedicada por docente, exponiendo sus estadísticas promedio y un historial de las evaluaciones recibidas.

### B. Sistema de Evaluación (Métricas)
El sistema debe permitir a los alumnos calificar al docente en los siguientes rubros:
- **Calificación General:** Puntuación global del docente en una escala de 1 a 5 estrellas.
- **Nivel de Dificultad:** Un selector numérico (escala 1-10) que se refleje visualmente (ej. gráfica tipo velocímetro) para indicar la exigencia del curso.
- **Nivel de Aprendizaje:** Un selector numérico para medir qué tanto conocimiento se adquiere cursando con el docente.
- **Factor de Retorno:** Una respuesta de *"Sí / No"* a la pregunta: *"¿Lo volverías a llevar?"*, mostrada en el perfil como porcentaje.
- **Etiquetas Rápidas (Tags):** El usuario podrá seleccionar entre 1 y 3 etiquetas predefinidas para caracterizar al docente (Ej: `"Ponderable"`, `"Toma Asistencia"`, `"Buena Onda"`, `"Parciales Difíciles"`, etc.).

### C. Interacción y Roles de Usuario
- **Autenticación Institucional:** Es obligatorio el registro o inicio de sesión mediante el correo institucional (`@uni.pe`) usando Google OAuth para poder visualizar y dejar reseñas.
- **Publicación de Comentarios:** El usuario autenticado debe poder redactar texto para detallar su experiencia académica.
- **Opción de Anonimato:** Al publicar una reseña, debe existir un _checkbox_ para publicar de manera anónima. El autor será invisible para el resto de alumnos, pero su UID quedará registrado en backend por motivos de moderación.
- **Sistema de Upvotes:** Los usuarios podrán marcar los comentarios de otros alumnos como "Útiles" o "No Útiles" (`Upvote / Downvote`).
- **Límite de Reseñas:** Un usuario solo puede dejar **una** reseña por docente por ciclo para evitar _review bombing_.

### D. Moderación
- **Reporte de Comentarios:** Cualquier usuario debe poder reportar una reseña inapropiada, especificando un motivo.
- **Panel de Administración:** Un rol especial (Admin) para aprobar/eliminar comentarios reportados y gestionar la lista maestra de cursos/docentes.

---

## ⚙️ 2. Requerimientos No Funcionales (Técnicos)

### UI / UX (Interfaz y Experiencia de Usuario)
- **Modo Oscuro (Dark Mode):** El diseño debe estar optimizado nativamente para _Dark Mode_, considerando que es la preferencia del usuario objetivo.
- **Diseño Responsivo (Mobile First):** La plataforma debe ser completamente funcional y verse estructurada correctamente tanto en resoluciones móviles como en pantallas de escritorio.
- **Accesibilidad y Legibilidad:** Contraste adecuado y tipografía clara.

### Seguridad
- **Filtro de Contenido Inapropiado:** Implementar validación en el frontend y backend para filtrar ofensas directas o _spam_ antes de guardar el comentario en la base de datos.
- **Protección de Datos:** La base de datos no debe exponer correos electrónicos ni nombres reales en la capa de vista del foro (si el alumno eligió usar anonimato).

### Rendimiento
- **Carga de Imágenes Optimizada:** Usar tecnologías como WebP o Lazy Loading para que el renderizado de la lista de docentes sea casi instantáneo (menos de 2 segundos de tiempo de carga inicial).
- **Consultas Ágiles:** Optimización de queries (paginación de comentarios y creación de índices) para no ralentizar el buscador conforme existan miles de reseñas de alumnos.

### Escalabilidad (Preparación para el Futuro)
- **Arquitectura Modular:** El diseño de la base de datos y la lógica debe estar modelada considerando "Facultades" o "Escuelas" como entidades genéricas. De manera que, si en el futuro se desea expandir a otras facultades de la UNI (FIS, FIIS, FIC), la estructura soporte la adición de nuevas ramas sin requerir refactorización profunda.