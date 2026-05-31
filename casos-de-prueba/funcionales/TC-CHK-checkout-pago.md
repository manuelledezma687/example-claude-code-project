# TC · CHECKOUT — Pago y cálculo de precios
> Basados en US-003 + SPEC-001 · Módulo: CHECKOUT

---

## Acceso y flujo base

| ID | Título | Precondición | Pasos | Resultado esperado | Prio |
|----|--------|-------------|-------|--------------------|------|
| TC-CHK-001 | No logueado intenta acceder al checkout | Sin sesión | 1. Ir a /es/courses/[slug]/checkout | Redirige a /es/login | Alta |
| TC-CHK-002 | Logueado accede al checkout de curso de pago | Logueado, curso de pago | 1. Clic en "Comprar — €XX" | Página de checkout con resumen del curso y formulario de pago | Alta |
| TC-CHK-003 | Pago exitoso con tarjeta Visa | Checkout abierto | 1. Seleccionar España · 2. Ingresar 4242 4242 4242 4242 / 12/26 / 123 · 3. Pagar | Redirige a /payment/success · Email de confirmación recibido | Alta |
| TC-CHK-004 | Pago rechazado fondos insuficientes | Checkout abierto | 1. Ingresar 4000 0000 0000 9995 / 12/26 / 123 · 2. Pagar | Mensaje de error en data-testid="payment-error". No redirige. Botón vuelve a habilitarse | Alta |
| TC-CHK-005 | Flujo 3D Secure completado | Checkout abierto | 1. Ingresar 4000 0027 6000 3184 / 12/26 / 123 · 2. Completar verificación | Pago procesado tras verificación · Redirige a /payment/success | Alta |
| TC-CHK-006 | Flujo 3D Secure cancelado | Checkout abierto | 1. Ingresar tarjeta 3DS · 2. Cerrar popup sin verificar | No se procesa el cobro · Mensaje informativo · Puede reintentar | Alta |

---

## Matriz de precios: código de descuento + IVA por país
> Curso de referencia: precio base **€49.00**

| ID | País | Código | Descuento | Base neta | IVA % | IVA € | Precio final | Prio |
|----|------|--------|-----------|-----------|-------|-------|--------------|------|
| TC-CHK-007 | España (ES) | — | €0 | €49.00 | 21% | €10.29 | **€59.29** | Alta |
| TC-CHK-008 | España (ES) | DESCUENTO30 | €14.70 | €34.30 | 21% | €7.20 | **€41.50** | Alta |
| TC-CHK-009 | España (ES) | DESCUENTO20 | €9.80 | €39.20 | 21% | €8.23 | **€47.43** | Alta |
| TC-CHK-010 | México (MX) | — | €0 | €49.00 | 0% | €0 | **€49.00** | Media |
| TC-CHK-011 | México (MX) | DESCUENTO30 | €14.70 | €34.30 | 0% | €0 | **€34.30** | Media |
| TC-CHK-012 | Alemania (DE) | — | €0 | €49.00 | 19% | €9.31 | **€58.31** | Media |

**Cómo verificar:** Observar el desglose de precio en la página de checkout antes de pagar.

---

## Código de descuento — casos de error y borde

```gherkin
Característica: Código de descuento en el checkout

  Antecedentes:
    Dado que estoy logueado y en el checkout de un curso de €49

  Escenario: TC-CHK-013 · Código válido en mayúsculas
    Cuando escribo el código "DESCUENTO30"
    Y hago clic en aplicar
    Entonces veo el descuento de €14.70 aplicado
    Y el precio total se actualiza

  Escenario: TC-CHK-014 · Código válido en minúsculas (case-insensitive)
    Cuando escribo el código "descuento30"
    Y hago clic en aplicar
    Entonces el código se acepta igual que en mayúsculas

  Escenario: TC-CHK-015 · Código inválido
    Cuando escribo el código "NOEXISTE99"
    Y hago clic en aplicar
    Entonces veo un mensaje de error indicando que el código no es válido
    Y el precio no cambia

  Escenario: TC-CHK-016 · Cambiar país después de aplicar descuento
    Dado que apliqué el código DESCUENTO20 con España seleccionada
    Cuando cambio el país a México
    Entonces el descuento permanece aplicado
    Y el IVA se recalcula a 0%
    Y el precio final se actualiza correctamente
```

---

## Post-pago

| ID | Título | Resultado esperado | Prio |
|----|--------|-------------------|------|
| TC-CHK-017 | Inscripción automática tras pago exitoso | El curso aparece en "Mis cursos" tras pago exitoso | Alta |
| TC-CHK-018 | Página /payment/success muestra información correcta | Muestra confirmación con nombre del curso y acceso al mismo | Alta |
| TC-CHK-019 | Página /payment/cancel permite volver al curso | Botón para volver al detalle del curso | Media |
