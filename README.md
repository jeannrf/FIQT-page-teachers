# 🎓 FIQT Rank

> **Plataforma de evaluación y recomendación docente para la FIQT - UNI.**

[![Estado](https://img.shields.io/badge/Estado-En_Desarrollo-yellow.svg)]()
[![Facultad](https://img.shields.io/badge/Facultad-FIQT_UNI-blue.svg)]()

La plataforma es una aplicación web de tipo **Directorio Participativo** diseñada para centralizar la experiencia académica de los estudiantes de Ingeniería Química e Ingeniería Textil. Su objetivo principal es **reducir la incertidumbre al momento de la matrícula** mediante el intercambio de reseñas y calificaciones verificadas.

---

## 🚀 Componentes Principales de la Página

### 1. Home (Buscador Central)
- **Interfaz:** Un diseño limpio y moderno en **Dark Mode**, centrado en una barra de búsqueda prominente.
- **Funcionalidad:** Búsqueda ágil de docentes por **nombre, curso o especialidad** de la facultad. Accesos directos a las secciones de "Profesores", "Cursos" y "About Us".

### 2. Sistema de Autenticación Institucional
- **Control de Acceso:** Para garantizar la veracidad de las reseñas, es obligatorio iniciar sesión usando **Google OAuth**.
- **Restricción de Dominio:** Solo se permiten cuentas de correo con el dominio institucional **`@uni.pe`**, asegurando que únicamente alumnos de la UNI participen.

### 3. Perfil del Docente y Métricas
- **Panel Estadístico:** Cada profesor cuenta con un perfil público donde se visualizan sus métricas clave.
- **Calificación General:** Promedio de estrellas (1 a 5) otorgadas por los estudiantes.
- **Indicadores Visuales:** Gráficas o barras de progreso (tipo velocímetro) para calificar:
  - Nivel de Dificultad (¿Qué tan pesado es?)
  - Nivel de Aprendizaje (¿Qué tanto aprendes?)
- **Tasa de Retorno:** Porcentaje de alumnos que responden *"Sí"* a la pregunta: *"¿Lo volverías a llevar?"*.
- **Etiquetas Rápidas (Tags):** Atributos predefinidos como `"Ponderable"`, `"Exigente"`, `"Toma asistencia"`, para identificar rápidamente el estilo del docente.

### 4. Módulo de Reseñas y Recomendaciones
- **Feed de Comentarios:** Historial donde los alumnos detallan su experiencia con el profesor de manera justificada.
- **Interacción y Utilidad:** Los usuarios pueden votar las reseñas (`"Útil"` / `"No útil"`), priorizando y destacando las opiniones más constructivas en la parte superior.

### 5. Backend & Persistencia
- **Arquitectura de Datos:** Almacenamiento centralizado y seguro en una base de datos relacional (ej. PostgreSQL / Supabase).
- **Consultas Optimizadas:** Relaciones bien estructuradas para manejar miles de evaluaciones cruzadas entre estudiantes, cursos y docentes de manera rápida.

---

## 🗺️ User Journey (Flujo del Usuario)

1. **Búsqueda:** El alumno ingresa a la página de inicio y realiza la búsqueda de un docente o curso específico.
2. **Visualización Pública:** Puede ver de manera superficial los perfiles (nombre y cursos).
3. **Autenticación:** Para ver detalles profundos, métricas y leer/escribir reseñas, el sistema requiere **Iniciar Sesión con Google (@uni.pe)**.
4. **Análisis:** Autenticado, el alumno consulta estadísticas consolidadas y filtra comentarios.
5. **Aporte:** El estudiante llena un formulario rápido (estrellas, tags, métricas y comentario opcional). Automáticamente, sus datos se validan y persisten en la base de datos, actualizando el promedio del profesor.

---

## 🛠️ Tecnologías Sugeridas (Stack Teórico)

- **Frontend:** React / Next.js, Tailwind CSS (para el Dark Mode y diseño UI/UX).
- **Backend:** Node.js / Next.js API Routes, Supabase o Firebase.
- **Base de Datos:** PostgreSQL.
- **Autenticación:** NextAuth.js o Supabase Auth (Google OAuth).

---

> Hecho con ❤️ para la comunidad de la FIQT - UNI.