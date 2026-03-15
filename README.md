# FIQT Rank

> **Plataforma de evaluación y recomendación docente para la FIQT - UNI.**

[![Estado](https://img.shields.io/badge/Estado-En_Desarrollo-yellow.svg)]()
[![Facultad](https://img.shields.io/badge/Facultad-FIQT_UNI-blue.svg)]()

La plataforma es una aplicación web de tipo **Directorio Participativo** diseñada para centralizar la experiencia académica de los estudiantes de Ingeniería Química e Ingeniería Textil. Su objetivo principal es **reducir la incertidumbre al momento de la matrícula** mediante el intercambio de reseñas y calificaciones verificadas.

---

## Componentes Principales de la Página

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

## User Journey (Flujo del Usuario)

1. **Búsqueda:** El alumno ingresa a la página de inicio y realiza la búsqueda de un docente o curso específico.
2. **Visualización Pública:** Puede ver de manera superficial los perfiles (nombre y cursos).
3. **Autenticación:** Para ver detalles profundos, métricas y leer/escribir reseñas, el sistema requiere **Iniciar Sesión con Google (@uni.pe)**.
4. **Análisis:** Autenticado, el alumno consulta estadísticas consolidadas y filtra comentarios.
5. **Aporte:** El estudiante llena un formulario rápido (estrellas, tags, métricas y comentario opcional). Automáticamente, sus datos se validan y persisten en la base de datos, actualizando el promedio del profesor.

---

## Stack Tecnológico

La plataforma será construida bajo una arquitectura moderna sin servidor (Serverless), asegurando un rendimiento veloz y fácil mantenimiento.

### Frontend
- **Framework:** [Next.js (App Router)](https://nextjs.org/) - Para renderizado rápido (SSR/SSG) y optimización SEO.
- **Librería UI:** [React](https://react.dev/) - Construcción de componentes interactivos y reutilizables.
- **Estilos:** [Tailwind CSS](https://tailwindcss.com/) - Desarrollo rápido de interfaces en modo oscuro (Dark Mode).
- **Animaciones:** [Framer Motion](https://www.framer.com/motion/) (Recomendado para micro-interacciones).
- **Iconos:** [Lucide React](https://lucide.dev/) o Heroicons.

### Backend & Base de Datos (BaaS)
- **Infraestructura:** [Supabase](https://supabase.com/) - Alternativa Open Source a Firebase, que nos brinda un Backend as a Service completo.
- **Base de Datos:** PostgreSQL (Alojada en Supabase). Manejo eficiente de relaciones complejas (Docentes -> Cursos -> Reseñas -> Usuarios).
- **Autenticación:** Supabase Auth (Integración directa con Google OAuth `@uni.pe`).
- **Storage:** Supabase Storage (Para almacenar avatares o materiales si se requiere a futuro).

### Despliegue (Deployment)
- **Hosting:** [Vercel](https://vercel.com/) - Excelente integración nativa con Next.js y despliegues automáticos desde GitHub.

---

## Arquitectura del Proyecto (Patrón Modular)

Para mantener el código escalable conforme se añaden más facultades, utilizaremos una estructura basada en "Features" (características) dentro del App Router de Next.js:

```text
fiqt-rank/
 ├── src/
 │   ├── app/                        # Configuración de Rutas (Next.js App Router)
 │   │   ├── (auth)/                 # Rutas relacionadas al Login
 │   │   │   └── login/
 │   │   │       └── page.tsx        # Vista de Iniciar Sesión
 │   │   ├── docentes/               # Rutas de visualización de profesores
 │   │   │   └── [id]/               # Ruta dinámica por profesor
 │   │   │       └── page.tsx        # Perfil detallado del profesor
 │   │   ├── admin/                  # Panel de moderación
 │   │   │   └── page.tsx            # Vista de administración
 │   │   ├── layout.tsx              # Layout principal (Navbar + Footer)
 │   │   └── page.tsx                # Home Central (Buscador general)
 │   ├── components/                 # Componentes genéricos de UI
 │   │   ├── ui/                     # Componentes base (Botones, Inputs - ej. shadcn/ui)
 │   │   │   ├── button.tsx
 │   │   │   └── input.tsx
 │   │   ├── docentes/               # Props y vistas para Profesores
 │   │   │   ├── TeacherCard.tsx     # Tarjeta resumen en el buscador
 │   │   │   └── MetricsChart.tsx    # Velocímetro o gráfico de notas
 │   │   ├── reviews/                # Componentes de las valoraciones
 │   │   │   ├── ReviewForm.tsx      # Formulario para calificar
 │   │   │   └── ReviewFeed.tsx      # Lista cronológica de reseñas
 │   │   └── layout/                 # Estructura repetitiva de la página
 │   │       ├── Navbar.tsx
 │   │       └── Footer.tsx
 │   ├── lib/                        # Librerías y lógica de utilidad
 │   │   ├── supabase.ts             # Cliente inicializado de Supabase
 │   │   └── utils.ts                # Funciones helper (formateos, estilos)
 │   ├── types/                      # Interfaces TypeScript
 │   │   ├── database.types.ts       # Tipado auto-generado de Supabase
 │   │   └── index.ts                # Tipos compartidos
 │   ├── actions/                    # Server Actions (Mutaciones)
 │   │   ├── add-review.ts           # Lógica para enviar comentario a DB
 │   │   └── vote-review.ts          # Lógica para Upvote/Downvote
 │   └── hooks/                      # Custom Hooks en cliente
 │       ├── useUser.ts              # Hook para estado de autenticación
 │       └── useDebounce.ts          # Hook para el buscador
 ├── next.config.mjs                 # Configuración de Next.js
 ├── middleware.ts                   # Middleware para proteger rutas (Admin/Auth)
 ├── tailwind.config.ts              # Estilos globales y Dark Mode
 └── package.json                    # Dependencias y scripts
```

> Hecho con dedicación para la comunidad de la FIQT - UNI.