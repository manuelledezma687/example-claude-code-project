# TC · AUTH — Login y Registro (v2)
> Basados en US-001 · Formato Precondición/Pasos/Resultado · Módulo: AUTH

---

## REGISTRO `/es/register`

---

**TC-AUTH-001 · Registro exitoso con email verificado**
- **Precondición:** El usuario no tiene cuenta. El backend confirma email como verificado.
- **Pasos:**
  1. Ir a `http://localhost:3000/es/register`
  2. Ingresar nombre completo, email nuevo, contraseña ≥ 8 caracteres, confirmar contraseña (igual)
  3. Clic en botón de registro
- **Resultado esperado:** Redirige a `/es/dashboard`

---

**TC-AUTH-002 · Registro exitoso con email pendiente de verificación**
- **Precondición:** El usuario no tiene cuenta. El backend requiere verificación de email.
- **Pasos:**
  1. Ir a `/es/register`
  2. Completar todos los campos correctamente
  3. Clic en registrarse
- **Resultado esperado:** Se muestra aviso de verificación pendiente (no redirige al dashboard)

---

**TC-AUTH-003 · Registro con email ya registrado**
- **Precondición:** El email `estudiante@qa.com` ya existe en el sistema.
- **Pasos:**
  1. Ir a `/es/register`
  2. Ingresar `estudiante@qa.com` y datos válidos
  3. Clic en registrarse
- **Resultado esperado:** Mensaje de error indicando que el email ya está en uso

---

**TC-AUTH-004 · Registro con contraseña menor a 8 caracteres**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/register`
  2. Ingresar contraseña con 7 caracteres (ej. `Test123`)
  3. Clic en registrarse
- **Resultado esperado:** Error de validación: contraseña debe tener mínimo 8 caracteres

---

**TC-AUTH-005 · Registro con contraseñas que no coinciden**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/register`
  2. Ingresar contraseña `Test1234!` y confirmar con `Test9999!`
  3. Clic en registrarse
- **Resultado esperado:** Error de validación: las contraseñas no coinciden

---

**TC-AUTH-006 · Registro con campos obligatorios vacíos**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/register`
  2. Dejar todos los campos en blanco
  3. Clic en registrarse
- **Resultado esperado:** Errores de validación en todos los campos obligatorios; no se envía el formulario

---

## LOGIN `/es/login`

---

**TC-AUTH-007 · Login exitoso como estudiante**
- **Precondición:** Usuario `estudiante@qa.com / QaTest2024!` existe con rol `student`.
- **Pasos:**
  1. Ir a `/es/login`
  2. Ingresar `estudiante@qa.com` y `QaTest2024!`
  3. Clic en el botón login (`data-testid="login-btn"`)
- **Resultado esperado:** Redirige a `/es/dashboard`

---

**TC-AUTH-008 · Login exitoso como admin**
- **Precondición:** Usuario `admin@qa.com / QaAdmin2024!` existe con rol `admin`.
- **Pasos:**
  1. Ir a `/es/login`
  2. Ingresar `admin@qa.com` y `QaAdmin2024!`
  3. Clic en login
- **Resultado esperado:** Redirige a `/es/admin`

---

**TC-AUTH-009 · Login con credenciales incorrectas**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/login`
  2. Ingresar email válido con contraseña incorrecta
  3. Clic en login
- **Resultado esperado:** Mensaje `"Email o contraseña incorrectos."` visible en pantalla

---

**TC-AUTH-010 · Login con error de conexión al servidor**
- **Precondición:** Backend no disponible (apagar servidor o simular red caída).
- **Pasos:**
  1. Ir a `/es/login`
  2. Ingresar credenciales válidas
  3. Clic en login
- **Resultado esperado:** Mensaje `"No se puede conectar al servidor."` visible en pantalla

---

**TC-AUTH-011 · Spinner activo durante redirección post-login**
- **Precondición:** Usuario `estudiante@qa.com` con credenciales correctas.
- **Pasos:**
  1. Ir a `/es/login`
  2. Ingresar credenciales válidas
  3. Observar la UI inmediatamente tras hacer clic en login
- **Resultado esperado:** El spinner permanece visible durante la redirección; no hay flash del formulario de login

---

**TC-AUTH-012 · Login con campos vacíos**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/login`
  2. Dejar email y contraseña en blanco
  3. Clic en login
- **Resultado esperado:** Validación impide el envío; se muestran errores en los campos vacíos

---

## RECUPERACIÓN DE CONTRASEÑA

---

**TC-AUTH-013 · Solicitud de reset de contraseña exitosa**
- **Precondición:** Email `estudiante@qa.com` registrado en el sistema.
- **Pasos:**
  1. Ir a `/es/recovery`
  2. Ingresar `estudiante@qa.com`
  3. Confirmar solicitud
- **Resultado esperado:** Mensaje de confirmación de envío de email; el correo llega con enlace de reset

---

**TC-AUTH-014 · Solicitud de reset con email no registrado**
- **Precondición:** Ninguna.
- **Pasos:**
  1. Ir a `/es/recovery`
  2. Ingresar `noexiste@qa.com`
  3. Confirmar solicitud
- **Resultado esperado:** El sistema no revela si el email existe o no (respuesta genérica por seguridad) o muestra error

---

**TC-AUTH-015 · Acceso con enlace de reset expirado**
- **Precondición:** Se generó un enlace de reset que ya superó su tiempo de validez.
- **Pasos:**
  1. Ir a `/es/reset-password?token=<token-expirado>`
- **Resultado esperado:** Mensaje de error indicando que el enlace ha expirado o no es válido

---

**TC-AUTH-016 · Reset de contraseña exitoso**
- **Precondición:** Se tiene un enlace de reset válido (no expirado).
- **Pasos:**
  1. Acceder a `/es/reset-password?token=<token-válido>`
  2. Ingresar nueva contraseña ≥ 8 caracteres y confirmar
  3. Confirmar reset
- **Resultado esperado:** Contraseña actualizada; redirige a `/es/login` o muestra mensaje de éxito
