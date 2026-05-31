# TC · COURSE — Inscripción a Cursos v2
> Basado en US-002 · Formato Precondición/Pasos/Resultado · Módulo: COURSE

## Resumen de cobertura

| Área | Casos |
|------|-------|
| Catálogo | TC-COURSE-001 – 004 |
| Detalle del curso — botones | TC-COURSE-005 – 008 |
| Inscripción gratuita | TC-COURSE-009 – 012 |
| Acceso a lecciones | TC-COURSE-013 – 018 |
| Progreso y completado | TC-COURSE-019 – 022 |
| Reseñas | TC-COURSE-023 – 025 |

---

## CATÁLOGO `/es/courses`

---

**TC-COURSE-001 · Visualizar catálogo sin estar logueado**
- **Precondición:** Usuario no autenticado.
- **Pasos:**
  1. Ir a `http://localhost:3000/es/courses`
- **Resultado esperado:** Lista de cursos visible con título, nivel e imagen para cada curso. Sin errores de página.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-002 · Ver detalle de curso gratuito sin login**
- **Precondición:** Existe al menos un curso con `access_type: free`. Usuario no autenticado.
- **Pasos:**
  1. Ir a `/es/courses`
  2. Clic en un curso gratuito
- **Resultado esperado:** Página de detalle muestra título, instructor, número de lecciones, alumnos inscritos, valoración media, temario completo y botón "Inscribirse gratis" (`data-testid="course-enroll-btn"`).
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-003 · Ver detalle de curso de pago sin login**
- **Precondición:** Existe al menos un curso con `access_type: paid`. Usuario no autenticado.
- **Pasos:**
  1. Ir a `/es/courses`
  2. Clic en un curso de pago
- **Resultado esperado:** Página de detalle muestra el botón "Comprar — €XX" con el precio. NO aparece botón de inscripción gratuita.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-004 · Temario visible sin estar inscrito**
- **Precondición:** Ninguna. Usuario puede estar o no logueado.
- **Pasos:**
  1. Ir a la página de detalle de cualquier curso (gratuito o de pago)
- **Resultado esperado:** Las secciones y nombres de las lecciones son visibles para todos. No se requiere inscripción para ver el índice de contenidos.
- **Severidad:** Media | **Prioridad:** P2

---

## DETALLE DEL CURSO · Estado de botones según inscripción

---

**TC-COURSE-005 · Botón "Continuar curso" visible para usuario inscrito**
- **Precondición:** Usuario logueado como `inscrito@qa.com` con cursos activos.
- **Pasos:**
  1. Ir a la página de detalle de un curso en el que está inscrito
- **Resultado esperado:** Aparece el botón "Continuar curso" (`data-testid="course-continue-btn"`). NO aparece "Inscribirse gratis" ni "Comprar".
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-006 · Botón "Inscribirse gratis" para no inscrito en curso gratuito (logueado)**
- **Precondición:** Usuario logueado como `estudiante@qa.com` (sin cursos activos). Existe un curso gratuito.
- **Pasos:**
  1. Ir a la página de detalle del curso gratuito
- **Resultado esperado:** Aparece el botón "Inscribirse gratis" (`data-testid="course-enroll-btn"`). NO aparece "Continuar curso".
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-007 · Botón "Comprar" para no inscrito en curso de pago (logueado)**
- **Precondición:** Usuario logueado como `estudiante@qa.com`. Existe un curso de pago.
- **Pasos:**
  1. Ir a la página de detalle del curso de pago
- **Resultado esperado:** Aparece el botón "Comprar — €XX" con el precio. NO aparece "Inscribirse gratis" ni "Continuar curso".
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-008 · API devuelve is_enrolled correcto según token**
- **Precondición:** Usuario logueado. Backend disponible.
- **Pasos:**
  1. Abrir DevTools → pestaña Network
  2. Navegar a la página de detalle de un curso en el que el usuario está inscrito
  3. Revisar la respuesta de `GET /v1/courses/[slug]`
- **Resultado esperado:** El campo `is_enrolled` de la respuesta JSON es `true`. La UI muestra "Continuar curso" en consecuencia.
- **Severidad:** Alta | **Prioridad:** P1

---

## INSCRIPCIÓN GRATUITA

---

**TC-COURSE-009 · Inscripción exitosa a curso gratuito**
- **Precondición:** Usuario logueado como `estudiante@qa.com`. Existe un curso gratuito en el que NO está inscrito.
- **Pasos:**
  1. Ir a la página de detalle del curso gratuito
  2. Hacer clic en el botón "Inscribirse gratis" (`data-testid="course-enroll-btn"`)
- **Resultado esperado:** Se ejecuta `POST /v1/courses/{id}/enroll` con respuesta exitosa. Aparece mensaje de confirmación + enlace "Empezar ahora". El botón cambia a "Continuar curso".
- **Severidad:** Crítica | **Prioridad:** P1

---

**TC-COURSE-010 · Usuario no logueado intenta inscribirse → redirige a login**
- **Precondición:** Usuario no autenticado.
- **Pasos:**
  1. Ir a la página de detalle de un curso gratuito
  2. Hacer clic en "Inscribirse gratis"
- **Resultado esperado:** El usuario es redirigido a `/es/login`.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-011 · Reinscripción — API 400 "already enrolled" tratado como éxito silencioso**
- **Precondición:** Usuario logueado y YA inscrito en el curso. El endpoint devuelve `400 already`.
- **Pasos:**
  1. Forzar una segunda solicitud `POST /v1/courses/{id}/enroll` para el mismo curso (p.ej. desde DevTools o manipulando el estado de sesión)
- **Resultado esperado:** La UI trata el `400 "already"` como éxito silencioso. No aparece mensaje de error. El botón muestra "Continuar curso".
- **Severidad:** Media | **Prioridad:** P2

---

**TC-COURSE-012 · Inscripción persiste en sessionStorage**
- **Precondición:** Usuario logueado. Acaba de inscribirse correctamente en un curso gratuito con slug `[slug]`.
- **Pasos:**
  1. Completar el proceso de inscripción
  2. Abrir DevTools → Application → Session Storage
  3. Verificar la clave `enrolled_[slug]`
- **Resultado esperado:** Existe la clave `enrolled_[slug]` en sessionStorage con valor que confirma la inscripción activa.
- **Severidad:** Media | **Prioridad:** P2

---

## ACCESO A LECCIONES `/es/courses/[slug]/lessons/[lessonSlug]`

---

**TC-COURSE-013 · Acceder a primera lección tras inscribirse**
- **Precondición:** Usuario recién inscrito en el curso.
- **Pasos:**
  1. Hacer clic en "Empezar ahora" desde el mensaje de confirmación de inscripción
- **Resultado esperado:** Se carga la primera lección del curso. El contenido (video o PDF) es visible. Sin errores de página.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-014 · Lección con video (YouTube / Vimeo / MP4)**
- **Precondición:** Usuario inscrito. La lección tiene contenido de tipo video.
- **Pasos:**
  1. Ir a la página de una lección con video
- **Resultado esperado:** El iframe o reproductor carga correctamente y el video puede reproducirse. Sin errores de carga.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-015 · Lección con PDF**
- **Precondición:** Usuario inscrito. Existe una lección de tipo PDF.
- **Pasos:**
  1. Ir a la página de la lección con PDF
- **Resultado esperado:** El PDF se muestra en la página (visor embebido o enlace de descarga funcional). Sin errores.
- **Severidad:** Media | **Prioridad:** P2

---

**TC-COURSE-016 · Usuario no logueado intenta acceder directamente a una lección**
- **Precondición:** URL de lección conocida. Usuario no autenticado.
- **Pasos:**
  1. Navegar directamente a `/es/courses/[slug]/lessons/[lessonSlug]`
- **Resultado esperado:** Redirige a `/es/login`. No se muestra el contenido de la lección.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-017 · Usuario logueado no inscrito intenta acceder directamente a una lección**
- **Precondición:** Usuario logueado como `estudiante@qa.com` pero NO inscrito en el curso.
- **Pasos:**
  1. Navegar directamente a la URL de una lección del curso (`/es/courses/[slug]/lessons/[lessonSlug]`)
- **Resultado esperado:** Muestra mensaje de acceso denegado o redirige a la página de detalle del curso. No muestra el contenido de la lección.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-018 · Chatbot de asistencia disponible en página de lección**
- **Precondición:** Usuario inscrito. Está en la página de una lección.
- **Pasos:**
  1. Ir a la página de una lección
  2. Verificar la presencia del widget de chatbot
- **Resultado esperado:** El chatbot de asistencia está visible y puede abrirse/interactuarse con él.
- **Severidad:** Media | **Prioridad:** P2

---

## PROGRESO Y COMPLETADO

---

**TC-COURSE-019 · Marcar lección como completada**
- **Precondición:** Usuario inscrito. Está en una lección que NO ha sido completada aún.
- **Pasos:**
  1. Hacer clic en el botón "Marcar como completada"
- **Resultado esperado:** El icono de la lección en el sidebar cambia a ✓. El porcentaje de progreso del curso aumenta correctamente.
- **Severidad:** Alta | **Prioridad:** P1

---

**TC-COURSE-020 · Porcentaje de progreso visible y correcto**
- **Precondición:** Usuario inscrito con al menos una lección completada.
- **Pasos:**
  1. Ir a la página de una lección
  2. Observar el indicador de progreso
- **Resultado esperado:** Se muestra el porcentaje de progreso (p.ej. "25% completado"). El valor es coherente con el número de lecciones completadas sobre el total.
- **Severidad:** Media | **Prioridad:** P2

---

**TC-COURSE-021 · Progreso guardado en sessionStorage**
- **Precondición:** Usuario inscrito. Acaba de completar al menos una lección.
- **Pasos:**
  1. Marcar una lección como completada
  2. Abrir DevTools → Application → Session Storage
  3. Buscar la clave `progress_[slug]`
- **Resultado esperado:** La clave `progress_[slug]` existe y su valor refleja la(s) lección(es) completada(s) correctamente.
- **Severidad:** Media | **Prioridad:** P2

---

**TC-COURSE-022 · Sidebar del curso colapsable en página de lección**
- **Precondición:** Usuario inscrito. Está en la página de una lección con el sidebar visible.
- **Pasos:**
  1. Hacer clic en el botón/icono para colapsar el sidebar
- **Resultado esperado:** El sidebar se oculta. El contenido de la lección ocupa el espacio adicional. Al volver a hacer clic, el sidebar reaparece.
- **Severidad:** Baja | **Prioridad:** P3

---

## RESEÑAS

---

**TC-COURSE-023 · Reseña bloqueada hasta completar el 100% del curso**
- **Precondición:** Usuario inscrito con progreso < 100%.
- **Pasos:**
  1. Ir a la página de detalle del curso o sección de reseñas
- **Resultado esperado:** Se muestra un mensaje indicando que debe completar el 100% del curso para dejar una reseña (p.ej. "Completa el 100% del curso para dejar una reseña"). El formulario de reseña no está disponible.
- **Severidad:** Media | **Prioridad:** P2

---

**TC-COURSE-024 · Dejar reseña al completar el 100% del curso**
- **Precondición:** Usuario inscrito con progreso = 100%.
- **Pasos:**
  1. Ir a la sección de reseñas en la página del curso
  2. Seleccionar una valoración (estrellas)
  3. Escribir un comentario
  4. Enviar la reseña
- **Resultado esperado:** Reseña publicada correctamente y visible en la página del curso.
- **Severidad:** Alta | **Prioridad:** P2

---

**TC-COURSE-025 · Solo una reseña por usuario por curso**
- **Precondición:** Usuario que ya publicó una reseña para el mismo curso.
- **Pasos:**
  1. Ir a la sección de reseñas del mismo curso
- **Resultado esperado:** No aparece el formulario para nueva reseña. Se muestra la reseña propia ya publicada con opción de eliminarla.
- **Severidad:** Media | **Prioridad:** P2
