# Proyecto: Testarudo Academy — Contexto QA

## Sobre el producto
Plataforma de cursos online especializada en QA y testing.
Permite registrarse, comprar cursos, ver lecciones en video/PDF,
hacer quizzes, obtener certificados y gestionar el perfil de estudiante.
Disponible en español e inglés (rutas /es y /en).

## Stack técnico
- Frontend: Next.js 14 + TypeScript + CSS Modules
- Backend API: FastAPI (Python) en http://localhost:8000
- Pagos: Stripe (tarjeta) con soporte de descuentos por código
- IVA europeo según país del usuario
- Auth: JWT (access token 1h + refresh token)
- Email: SendGrid

## Rutas principales del sitio
- /[lang]/                              → Home
- /[lang]/login                         → Iniciar sesión
- /[lang]/register                      → Registro
- /[lang]/courses                       → Catálogo de cursos
- /[lang]/courses/[slug]                → Detalle de curso
- /[lang]/courses/[slug]/checkout       → Pago (Stripe)
- /[lang]/courses/[slug]/enroll         → Inscripción gratuita
- /[lang]/courses/[slug]/lessons/[slug] → Lección
- /[lang]/dashboard                     → Panel del estudiante
- /[lang]/dashboard/courses             → Mis cursos
- /[lang]/profile/[username]            → Perfil público
- /[lang]/certificates/verify/[code]    → Verificar certificado
- /[lang]/admin                         → Panel de administración

## Convenciones de QA
- IDs de casos:  TC-[MODULO]-[NNN]   → TC-AUTH-001, TC-COURSE-003
- IDs de bugs:   BUG-[NNN]           → BUG-012
- Módulos:       AUTH / COURSE / CHECKOUT / LESSON / CERT / ADMIN / BLOG
- Severidad:     Crítica / Alta / Media / Baja
- Prioridad:     P1 / P2 / P3
- Formato casos: Precondición / Pasos / Resultado esperado
- Idioma de pruebas: español (/es/...)

## Entornos
- LOCAL:   http://localhost:3000
- STAGING: https://staging.testertestarudo.com
- PROD:    https://testertestarudo.com

## Usuarios de prueba
- Estudiante:  estudiante@qa.com  / QaTest2024!   (sin cursos)
- Inscrito:    inscrito@qa.com    / QaTest2024!   (con cursos activos)
- Admin:       admin@qa.com       / QaAdmin2024!

## Tarjetas de prueba (Stripe test mode)
- Visa OK:          4242 4242 4242 4242 · 12/26 · 123
- Fondos insuf.:    4000 0000 0000 9995 · 12/26 · 123
- 3D Secure:        4000 0027 6000 3184 · 12/26 · 123
- Tarjeta expirada: 4242 4242 4242 4242 · 01/20 · 123

## Códigos de descuento (staging)
- DESCUENTO30  → 30% de descuento
- DESCUENTO20  → 20% de descuento

## data-testid disponibles en el código
- email-input, password-input, login-btn
- course-enroll-btn, course-continue-btn, course-start-btn
- cart-count, payment-error

## Notas importantes
- El IVA se aplica según el país seleccionado en el checkout (21% España)
- Los cursos pueden ser gratuitos (enroll) o de pago (checkout con Stripe)
- Solo los estudiantes con 100% de progreso pueden dejar reseña y pedir certificado
- El certificado se genera con el nombre que el usuario introduce en el modal
- El panel /admin solo es accesible para el rol 'admin'
