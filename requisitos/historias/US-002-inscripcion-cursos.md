# US-002 · Inscripción y acceso a cursos

## Historia
Como estudiante registrado,
quiero inscribirme en cursos y acceder a sus lecciones,
para aprender a mi propio ritmo.

## Criterios de aceptación

### Catálogo (/es/courses)
- Muestra todos los cursos disponibles con título, nivel e imagen
- Los cursos pueden ser gratuitos (access_type: free) o de pago (access_type: paid)

### Detalle del curso (/es/courses/[slug])
- Muestra: título, instructor, número de lecciones, alumnos inscritos, valoración media
- Muestra el temario (secciones y lecciones) aunque no estés inscrito
- Si no está inscrito y el curso es gratuito → botón "Inscribirse gratis" (data-testid: course-enroll-btn)
- Si no está inscrito y el curso es de pago → botón "Comprar — €XX"
- Si está inscrito → botón "Continuar curso" (data-testid: course-continue-btn)
- Usuario no logueado que hace clic en inscribirse → redirige a /es/login

### Inscripción gratuita
- Clic en "Inscribirse gratis" → petición POST /v1/courses/{id}/enroll
- Éxito → mensaje de confirmación + enlace "Empezar ahora"
- Si ya estaba inscrito (400 "already") → se trata como éxito silencioso

### Acceso a lecciones (/es/courses/[slug]/lessons/[lessonSlug])
- Solo accesible si el usuario está inscrito
- Muestra el video (YouTube/Vimeo/MP4) o el PDF de la lección
- Sidebar con el temario completo del curso (colapsable)
- Botón "Marcar como completada"
- Progreso del curso visible (% completado)
- Chatbot de asistencia disponible en la lección

## Notas técnicas
- El progreso se guarda en sessionStorage durante la sesión (clave: progress_[slug])
- La inscripción se persiste también en sessionStorage (clave: enrolled_[slug])
- GET /v1/courses/[slug] devuelve is_enrolled: true/false según el token
