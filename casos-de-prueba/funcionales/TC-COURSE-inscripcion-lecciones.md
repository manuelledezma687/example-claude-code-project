# TC · COURSE — Catálogo, detalle e inscripción
> Basados en US-002 · Formato tabla + Gherkin · Módulo: COURSE

---

## Catálogo de cursos

| ID | Título | Precondición | Pasos | Resultado esperado | Prio |
|----|--------|-------------|-------|--------------------|------|
| TC-COURSE-001 | Visualizar catálogo sin estar logueado | Ninguna | 1. Ir a /es/courses | Lista de cursos visible con título, nivel e imagen. Sin errores | Alta |
| TC-COURSE-002 | Ver detalle de curso gratuito sin login | Ninguna | 1. Ir a /es/courses · 2. Clic en un curso gratuito | Página de detalle con temario, botón "Inscribirse gratis" visible | Alta |
| TC-COURSE-003 | Ver detalle de curso de pago sin login | Ninguna | 1. Clic en un curso de pago | Página de detalle con botón "Comprar — €XX" visible | Alta |
| TC-COURSE-004 | Temario visible sin estar inscrito | Ninguna | 1. Ir a detalle de cualquier curso | Las secciones y nombres de lecciones son visibles para todos | Media |

---

## Inscripción a curso gratuito

```gherkin
Característica: Inscripción a curso gratuito

  Escenario: TC-COURSE-005 · Inscripción exitosa a curso gratuito
    Dado que estoy logueado como "estudiante@qa.com"
    Y estoy en la página de detalle de un curso gratuito
    Y NO estoy inscrito en el curso
    Cuando hago clic en el botón con data-testid "course-enroll-btn"
    Entonces veo el mensaje de inscripción exitosa
    Y aparece el enlace "Empezar ahora"
    Y el botón cambia a "Continuar curso"

  Escenario: TC-COURSE-006 · Usuario no logueado intenta inscribirse
    Dado que NO estoy logueado
    Y estoy en la página de detalle de un curso gratuito
    Cuando hago clic en "Inscribirse gratis"
    Entonces soy redirigido a "/es/login"

  Escenario: TC-COURSE-007 · Curso ya inscrito (reinscripción)
    Dado que ya estoy inscrito en el curso
    Cuando recargo la página de detalle
    Entonces veo directamente el botón "Continuar curso" (data-testid: course-continue-btn)
    Y NO veo el botón de inscripción
```

---

## Acceso a lecciones

| ID | Título | Precondición | Pasos | Resultado esperado | Prio |
|----|--------|-------------|-------|--------------------|------|
| TC-COURSE-008 | Acceder a primera lección tras inscribirse | Inscrito en curso con lecciones | 1. Clic en "Empezar ahora" o "Continuar curso" | Se carga la primera lección correctamente | Alta |
| TC-COURSE-009 | Lección con video de YouTube | Estar en página de lección con video YouTube | 1. Ver que el iframe de YouTube carga | El video se reproduce correctamente dentro del iframe | Alta |
| TC-COURSE-010 | Marcar lección como completada | Estar en una lección | 1. Clic en "Marcar como completada" | El icono de la lección cambia a ✓ en el sidebar. El % de progreso sube | Alta |
| TC-COURSE-011 | Sidebar del curso colapsable | Estar en una lección | 1. Clic para colapsar sidebar | Sidebar se oculta y el contenido de la lección ocupa más espacio | Baja |
| TC-COURSE-012 | No logueado intenta acceder a lección | Sin login | 1. Navegar directamente a URL de lección | Redirige a /es/login | Alta |
| TC-COURSE-013 | No inscrito intenta acceder a lección | Logueado pero sin inscripción | 1. Navegar a URL de lección del curso | Muestra error de acceso o redirige al detalle del curso | Alta |

---

## Reseñas

| ID | Título | Precondición | Resultado esperado | Prio |
|----|--------|-------------|-------------------|------|
| TC-COURSE-014 | Reseña bloqueada hasta 100% progreso | Inscrito con < 100% | Mensaje "🔒 Completa el 100% del curso para dejar una reseña" | Media |
| TC-COURSE-015 | Dejar reseña al completar curso | Progreso = 100% | Formulario de estrellas + comentario visible. Reseña publicada correctamente | Alta |
| TC-COURSE-016 | Solo una reseña por usuario por curso | Ya tiene reseña publicada | El formulario no aparece, la reseña propia es visible con opción de eliminar | Media |
