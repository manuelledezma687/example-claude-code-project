# proyecto-qa-testarudo

Proyecto QA adaptado a **Testarudo Academy** — la plataforma real de cursos
usada como ejemplo en la clase de Claude Code para QA.

---

## Estructura

```
proyecto-qa-testarudo/
├── CLAUDE.md                                   ← Contexto del proyecto para Claude Code
│
├── requisitos/
│   ├── historias/
│   │   ├── US-001-login-registro.md            ← Login, registro y recuperación
│   │   ├── US-002-inscripcion-cursos.md        ← Catálogo, inscripción y lecciones
│   │   ├── US-003-checkout-pago.md             ← Checkout, Stripe, descuentos e IVA
│   │   └── US-004-certificados.md              ← Solicitud y verificación de certificados
│   └── specs/
│       └── SPEC-001-calculo-precio-checkout.md ← Fórmula de precio con ejemplos numéricos
│
├── casos-de-prueba/
│   ├── funcionales/
│   │   ├── TC-AUTH-login-registro.md           ← Gherkin: 10 escenarios de auth
│   │   ├── TC-COURSE-inscripcion-lecciones.md  ← Tabla + Gherkin: catálogo, inscripción, reseñas
│   │   ├── TC-CHK-checkout-pago.md             ← Tabla + Gherkin + matriz de precios
│   │   └── TC-CERT-certificados.md             ← Gherkin: 8 escenarios de certificados
│   └── regresion/
│       └── REG-release-v1.5.0.md               ← Plan con matriz de riesgo y smoke test
│
├── bug-reports/
│   ├── BUG-019-inscripcion-safari-ios.md       ← Bug cerrado: botón iOS 16
│   └── BUG-031-precio-no-recalcula-pais.md     ← Bug cerrado: IVA no se actualiza
│
└── automatizacion/
    └── playwright/
        ├── playwright.config.ts                ← Config multi-browser
        ├── .env.staging.example                ← Variables de entorno (plantilla)
        ├── login.spec.ts                       ← TC-AUTH-005/006/007/010
        └── courses.spec.ts                     ← TC-COURSE-005/006 + TC-CHK-003/004/008
```

---

## Uso con Claude Code en clase

```bash
# Instalar Claude Code
npm install -g @anthropic-ai/claude-code

# Abrir sesión desde la raíz del proyecto
cd proyecto-qa-testarudo
claude
# → Claude Code leerá CLAUDE.md y tendrá contexto completo de Testarudo Academy
```

### Prompts de ejemplo por módulo

```bash
# Módulo 1 · Setup
claude "¿Qué entiendes del proyecto? Lista los módulos y las rutas principales"

# Módulo 2 · Prompt Engineering
claude "Analiza US-002-inscripcion-cursos.md y genera 5 casos de prueba
        adicionales que no estén ya en TC-COURSE-inscripcion-lecciones.md"

# Módulo 3 · Gherkin
claude "Lee US-004-certificados.md y conviértelo a escenarios Gherkin completos
        con casos positivos, negativos y de borde"

# Módulo 4 · Bug Reports
claude "Tengo este bug: al solicitar certificado con el modal abierto y hacer
        clic en cancelar, el modal se cierra pero la siguiente vez que lo abro
        el nombre aparece vacío en lugar del nombre del perfil.
        Convierte esto en un bug report profesional para Jira."

# Módulo 5 · Exportar a TestRail
claude "Exporta los casos de TC-CHK-checkout-pago.md a CSV formato TestRail
        con columnas: Title,Section,Priority,Type,Preconditions,Steps,Expected Result"
```

---
