# TC · AUTH — Login y Registro
> Basados en US-001 · Formato Gherkin · Módulo: AUTH

```gherkin
# language: es
Característica: Registro de nuevo usuario en Testarudo Academy
  Como visitante
  Quiero crear una cuenta
  Para acceder a los cursos de la plataforma

  Antecedentes:
    Dado que estoy en "https://staging.testarudo.com/es/register"

  Escenario: TC-AUTH-001 · Registro exitoso con datos válidos
    Cuando relleno el formulario con:
      | campo              | valor                    |
      | Nombre completo    | Ana Tester               |
      | Email              | ana.tester@prueba.com    |
      | Contraseña         | QaTest2024!              |
      | Confirmar contraseña | QaTest2024!            |
    Y hago clic en el botón de registro
    Entonces soy redirigida a "/es/dashboard" o veo aviso de verificación
    Y no veo ningún mensaje de error

  Escenario: TC-AUTH-002 · Registro con email ya registrado
    Dado que "estudiante@qa.com" ya tiene cuenta en la plataforma
    Cuando intento registrarme con email "estudiante@qa.com"
    Y hago clic en el botón de registro
    Entonces veo un mensaje de error indicando que el email ya existe

  Escenario: TC-AUTH-003 · Contraseñas que no coinciden
    Cuando escribo la contraseña "QaTest2024!"
    Y en confirmar contraseña escribo "QaTest9999!"
    Y hago clic en el botón de registro
    Entonces veo el error "Las contraseñas no coinciden."

  Escenario: TC-AUTH-004 · Contraseña con menos de 8 caracteres
    Cuando escribo la contraseña "Qa1!"
    Y confirmo la contraseña "Qa1!"
    Y hago clic en el botón de registro
    Entonces veo el error "La contraseña debe tener al menos 8 caracteres."


Característica: Inicio de sesión en Testarudo Academy

  Antecedentes:
    Dado que estoy en "https://staging.testarudo.com/es/login"

  Escenario: TC-AUTH-005 · Login exitoso como estudiante
    Cuando escribo el email "inscrito@qa.com"
    Y escribo la contraseña "QaTest2024!"
    Y hago clic en "Iniciar sesión"
    Entonces soy redirigido a "/es/dashboard"
    Y veo mi nombre en el menú o en el header

  Escenario: TC-AUTH-006 · Login exitoso como admin
    Cuando escribo el email "admin@qa.com"
    Y escribo la contraseña "QaAdmin2024!"
    Y hago clic en "Iniciar sesión"
    Entonces soy redirigido a "/es/admin"

  Escenario: TC-AUTH-007 · Credenciales incorrectas
    Cuando escribo el email "inscrito@qa.com"
    Y escribo la contraseña "ContraseñaInvalida999"
    Y hago clic en "Iniciar sesión"
    Entonces veo el error "Email o contraseña incorrectos."
    Y permanezco en "/es/login"

  Escenario: TC-AUTH-008 · Email con formato inválido
    Cuando escribo el email "noesuncorreo"
    Y hago clic en "Iniciar sesión"
    Entonces veo validación de formato de email antes de enviar

  Escenario: TC-AUTH-009 · Campos vacíos
    Cuando hago clic en "Iniciar sesión" sin rellenar nada
    Entonces los campos muestran validación requerida
    Y no se realiza ninguna petición al servidor

  Escenario: TC-AUTH-010 · Usuario no logueado intenta acceder a /dashboard
    Dado que no estoy logueado
    Cuando navego directamente a "/es/dashboard"
    Entonces soy redirigido a "/es/login"
```
