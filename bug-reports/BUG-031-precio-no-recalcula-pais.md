# BUG-031 · El precio del checkout no se recalcula al cambiar de país

**Estado:** Cerrado (Fixed en v1.5.0)
**Severidad:** Alta · **Prioridad:** P1
**Módulo:** CHECKOUT · Cálculo de precio → Selector de país
**Reportado por:** QA-1 · **Fecha:** 2024-11-03
**Fix verificado:** Sí (TC-CHK-016 ✅)

---

## Descripción

En la página de checkout, cuando el usuario selecciona un país diferente
después de que ya se ha calculado el precio (con o sin código de descuento),
el precio final no se actualiza para reflejar el nuevo IVA del país seleccionado.

El precio sigue mostrando el IVA del país anterior o sin IVA, dependiendo del
orden en que se realizaron las acciones.

---

## Pasos para reproducir

**Escenario A — Cambio de país sin código:**
1. Logueado, ir al checkout de un curso de €49
2. Seleccionar país: España → precio muestra €59.29 (IVA 21%)
3. Cambiar país a México
4. Observar que el precio sigue mostrando €59.29 en lugar de €49.00

**Escenario B — Cambio de país con código aplicado:**
1. Logueado, ir al checkout de un curso de €49
2. Aplicar código DESCUENTO20 → base €39.20
3. Seleccionar país España → debería mostrar €47.43
4. Cambiar país a México → debería mostrar €39.20
5. Observar que el precio no cambia al cambiar de país

---

## Resultado actual

- El precio no se actualiza al cambiar el selector de país
- El campo de IVA sigue mostrando el porcentaje anterior

## Resultado esperado

- Cada vez que el usuario cambia de país, el precio final se recalcula
- Si hay código aplicado: descuento permanece, IVA se actualiza con el nuevo país
- Si no hay código: solo cambia el IVA según el nuevo país

---

## Entorno

| Campo | Valor |
|-------|-------|
| Navegadores | Chrome 130, Firefox 132, Safari 18 |
| Plataforma | Web (desktop y móvil) |
| Entornos | Staging y Producción |
| Versión | v1.4.2 |

---

## Evidencia

- `bug-031-precio-no-cambia.png` — capturas mostrando el precio estático al cambiar país
- Reproducible al 100% siguiendo los pasos

## Causa raíz (según desarrollo)

El componente de checkout tenía el cálculo de precio en un `useEffect`
que solo se disparaba al cambiar el campo de código de descuento.
El selector de país no estaba incluido en el array de dependencias del `useEffect`,
por lo que los cambios de país no disparaban el recálculo.
Solución: añadir `selectedCountry` al array de dependencias del efecto.

---

## Casos de regresión

- TC-CHK-007 a TC-CHK-012 · Matriz de precios por país ✅
- TC-CHK-016 · Cambiar país después de aplicar descuento ✅
