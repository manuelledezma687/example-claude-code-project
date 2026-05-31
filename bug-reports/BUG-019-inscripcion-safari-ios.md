# BUG-019 · Botón "Inscribirse gratis" no responde en Safari iOS 16

**Estado:** Cerrado (Fixed en v1.5.0)
**Severidad:** Alta · **Prioridad:** P1
**Módulo:** COURSE · Detalle del curso → Inscripción
**Reportado por:** QA-3 · **Fecha:** 2024-10-21
**Fix verificado:** Sí (REG-IOS-001 ✅, REG-IOS-002 ✅)

---

## Descripción

En Safari para iOS 16, el botón "Inscribirse gratis" (data-testid: course-enroll-btn)
no responde al tap del usuario. No se dispara el evento onClick, no hay feedback visual
y no se realiza ninguna petición al backend.

El problema no ocurre en Chrome para iOS, ni en Safari para iOS 17+.
En escritorio funciona correctamente en todos los navegadores.

---

## Pasos para reproducir

1. Abrir Safari en iPhone con iOS 16
2. Iniciar sesión en staging.testarudo.com con `estudiante@qa.com`
3. Ir a la página de detalle de cualquier curso gratuito
4. Hacer tap en el botón "Inscribirse gratis"
5. Observar que no ocurre nada

---

## Resultado actual

- El botón está visible y no aparece deshabilitado
- Al hacer tap no hay ninguna respuesta (ni visual ni de red)
- En Network de Safari DevTools no se registra ninguna petición a /v1/courses/{id}/enroll
- En Console no aparecen errores de JavaScript

## Resultado esperado

- Al hacer tap el botón muestra estado de carga ("Inscribiendo…")
- Se realiza POST /v1/courses/{id}/enroll
- Aparece el mensaje de inscripción exitosa y el enlace "Empezar ahora"

---

## Entorno

| Campo | Valor |
|-------|-------|
| Dispositivo | iPhone 12, iPhone 14 |
| SO | iOS 16.7.2 |
| Navegador | Safari (nativo iOS 16) |
| Entornos | Staging y Producción |
| Chrome iOS 16 | No afectado |
| Safari iOS 17 | No afectado |
| Desktop (todos) | No afectado |

---

## Evidencia

- `bug-019-video.mp4` — grabación de pantalla en iPhone mostrando el tap sin efecto
- Confirmado en 2 iPhones distintos con iOS 16

## Causa raíz (según desarrollo)

El componente usaba un evento `onClick` en un `<button>` con `disabled={enrolling}`.
Un bug conocido de Safari iOS 16 hace que los botones con `disabled` gestionado
dinámicamente a veces no reciban eventos de tap en el estado inicial.
La solución fue reemplazar el atributo `disabled` por una clase CSS que simula el
estado deshabilitado, manteniendo el evento activo.

---

## Casos de regresión

- REG-IOS-001 · Inscripción en Safari iOS 16 ✅
- REG-IOS-002 · Inscripción en Safari iOS 17 ✅
