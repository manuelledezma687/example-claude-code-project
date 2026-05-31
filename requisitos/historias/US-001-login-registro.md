# US-001 · Login y Registro

## Historia
Como visitante de Testarudo Academy,
quiero poder registrarme o iniciar sesión,
para acceder a mis cursos y progreso.

## Criterios de aceptación

### Registro (/es/register)
- Campos obligatorios: nombre completo, email, contraseña, confirmar contraseña
- La contraseña debe tener mínimo 8 caracteres
- Las contraseñas deben coincidir
- No se puede registrar un email ya existente
- Tras el registro exitoso: redirige a /es/dashboard (si email verificado)
  o muestra aviso de verificación pendiente

### Login (/es/login)
- Inicio de sesión con email + contraseña
- Credenciales incorrectas → mensaje "Email o contraseña incorrectos."
- Error de conexión → mensaje "No se puede conectar al servidor."
- Login exitoso → redirige a /es/admin (si rol admin) o /es/dashboard (resto)
- El spinner permanece activo durante la redirección (no hay flash de formulario)

### Recuperación de contraseña
- Desde /es/recovery el usuario puede solicitar reset por email
- El enlace de reset tiene validez limitada
- Ruta de reset: /es/reset-password

## Notas técnicas
- JWT: access token (1h) + refresh token guardado en localStorage
- Rol: 'admin' | 'teacher' | 'writer' | 'student'
- Verificación de email gestionada por el backend (SendGrid)
