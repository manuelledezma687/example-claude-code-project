# Plan de Regresión · Release v1.5.0 — Testarudo Academy

## Changelog del sprint

```
NUEVAS FUNCIONALIDADES:
- [FEAT-31] Sistema de certificados de finalización
- [FEAT-38] Códigos de descuento en el checkout (DESCUENTO20, DESCUENTO30)

FIXES:
- [FIX-19] El botón "Inscribirse gratis" fallaba en Safari iOS 16
- [FIX-24] El precio del checkout no se recalculaba al cambiar de país
- [FIX-27] La página de lección devolvía 500 si el video_url era null

CAMBIOS TÉCNICOS:
- Refactor del componente CourseDetail (página de detalle del curso)
- Actualización de Stripe SDK a v4
```

---

## Matriz de riesgo

| Área | Motivo de riesgo | Nivel | QA |
|------|-----------------|-------|----|
| Checkout (precio + descuento) | Fix FIX-24 + nueva feat descuentos | 🔴 Crítico | QA-1 |
| Checkout (pago Stripe) | Actualización Stripe SDK v4 | 🔴 Crítico | QA-1 |
| Certificados | Funcionalidad nueva completa | 🔴 Alto | QA-2 |
| Detalle del curso | Refactor CourseDetail | 🔴 Alto | QA-2 |
| Inscripción (Safari iOS) | Fix FIX-19 | 🟡 Medio | QA-3 |
| Página de lección | Fix FIX-27 (video null) | 🟡 Medio | QA-3 |
| Login / Registro | Sin cambios directos | 🟢 Bajo | — |

---

## Checklist de regresión priorizada

### 🔴 CHECKOUT — Ejecutar primero

**Pago con Stripe SDK v4 (regresión)**
- [ ] TC-CHK-003 · Pago exitoso tarjeta Visa
- [ ] TC-CHK-004 · Pago rechazado fondos insuficientes
- [ ] TC-CHK-005 · Flujo 3D Secure completo
- [ ] TC-CHK-006 · Flujo 3D Secure cancelado

**Cálculo de precio + descuento (fix + nueva feat)**
- [ ] TC-CHK-007 · España sin código → €59.29
- [ ] TC-CHK-008 · España + DESCUENTO30 → €41.50
- [ ] TC-CHK-009 · España + DESCUENTO20 → €47.43
- [ ] TC-CHK-010 · México sin código → €49.00 (sin IVA)
- [ ] TC-CHK-016 · Cambiar país después de aplicar descuento
- [ ] TC-CHK-013 · Código en minúsculas (case-insensitive)
- [ ] TC-CHK-015 · Código inválido muestra error

### 🔴 CERTIFICADOS — Nueva funcionalidad

- [ ] TC-CERT-001 · No visible con < 100% progreso
- [ ] TC-CERT-002 · Visible al completar 100%
- [ ] TC-CERT-003 · Modal con nombre pre-rellenado
- [ ] TC-CERT-004 · Generar con nombre personalizado
- [ ] TC-CERT-005 · Botón deshabilitado con nombre vacío
- [ ] TC-CERT-006 · "Ver certificado" abre nueva pestaña correcta
- [ ] TC-CERT-007 · Verificable sin login (modo incógnito)
- [ ] TC-CERT-008 · Solo un certificado por curso

### 🔴 DETALLE DEL CURSO — Refactor CourseDetail

- [ ] TC-COURSE-002 · Ver detalle de curso gratuito sin login
- [ ] TC-COURSE-003 · Ver detalle de curso de pago sin login
- [ ] TC-COURSE-005 · Inscripción exitosa a curso gratuito
- [ ] TC-COURSE-007 · Curso ya inscrito muestra "Continuar curso"
- [ ] TC-COURSE-015 · Dejar reseña al completar curso
- [ ] TC-COURSE-016 · Solo una reseña por usuario

### 🟡 INSCRIPCIÓN EN SAFARI iOS — Fix FIX-19

- [ ] REG-IOS-001 · "Inscribirse gratis" funciona en Safari iOS 16
- [ ] REG-IOS-002 · "Inscribirse gratis" funciona en Safari iOS 17
- [ ] REG-IOS-003 · "Continuar curso" visible tras inscripción en iOS

### 🟡 LECCIÓN CON VIDEO NULL — Fix FIX-27

- [ ] REG-LESSON-001 · Lección sin video_url no da error 500
- [ ] REG-LESSON-002 · Lección con video YouTube se carga correctamente
- [ ] REG-LESSON-003 · Lección de tipo PDF muestra el documento

---

## Smoke test post-deploy (10 minutos)

```
[ ] Login con estudiante → redirige a /es/dashboard
[ ] Ir a catálogo → cursos visibles
[ ] Inscribirse en curso gratuito → mensaje de éxito
[ ] Acceder a primera lección → contenido visible
[ ] Ir a checkout de curso de pago → precio correcto
[ ] Aplicar DESCUENTO20 en checkout España → precio con descuento e IVA
[ ] Pagar con 4242 4242 4242 4242 → /payment/success
[ ] Curso comprado aparece en /es/dashboard/courses
```

---

## Criterios de entrada / salida

### Entrada
- [ ] Build desplegado en Staging sin errores de compilación
- [ ] Smoke test pasando al 100%
- [ ] Variables de entorno de descuentos configuradas en staging

### Salida (para aprobar el release)
- [ ] 0 bugs Críticos abiertos
- [ ] 0 bugs P1 en módulos de pago y certificados
- [ ] Todas las secciones 🔴 ejecutadas al 100%
- [ ] Sign-off de QA Lead y Product

**Estimación:** ~10 horas · 2 QAs en paralelo
