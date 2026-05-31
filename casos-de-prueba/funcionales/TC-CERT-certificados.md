# TC · CERT — Certificados de finalización
> Basados en US-004 · Formato Gherkin · Módulo: CERT

```gherkin
# language: es
Característica: Certificados de finalización de curso

  Escenario: TC-CERT-001 · Botón de certificado no visible con progreso < 100%
    Dado que estoy inscrito en un curso con 75% de progreso
    Cuando voy a la página de detalle del curso
    Entonces NO veo el botón "Solicitar certificado"
    Y NO veo el botón "Ver certificado"

  Escenario: TC-CERT-002 · Botón de certificado visible al completar el curso
    Dado que he completado el 100% de un curso
    Cuando voy a la página de detalle del curso
    Entonces veo el botón "🏆 Solicitar certificado"

  Escenario: TC-CERT-003 · Solicitar certificado muestra modal con nombre pre-rellenado
    Dado que tengo 100% de progreso en un curso
    Cuando hago clic en "🏆 Solicitar certificado"
    Entonces se abre un modal
    Y el campo de nombre está pre-rellenado con mi nombre del perfil
    Y puedo editar el nombre antes de confirmar

  Escenario: TC-CERT-004 · Generar certificado con nombre personalizado
    Dado que el modal de certificado está abierto
    Cuando borro el nombre y escribo "Ana García López"
    Y hago clic en "Generar certificado"
    Entonces el modal se cierra
    Y aparece el botón "🏆 Ver certificado"

  Escenario: TC-CERT-005 · No se puede generar certificado con nombre vacío
    Dado que el modal de certificado está abierto
    Cuando borro el campo de nombre y lo dejo vacío
    Entonces el botón "Generar certificado" está deshabilitado

  Escenario: TC-CERT-006 · Ver certificado abre nueva pestaña con la URL correcta
    Dado que ya tengo un certificado generado
    Cuando hago clic en "🏆 Ver certificado"
    Entonces se abre una nueva pestaña con la URL "/es/certificates/verify/[código]"
    Y la página muestra: mi nombre, el nombre del curso y la fecha de emisión

  Escenario: TC-CERT-007 · El certificado es verificable públicamente (sin login)
    Dado que tengo la URL de un certificado
    Cuando abro esa URL en modo incógnito (sin sesión)
    Entonces veo la página de verificación con todos los datos del certificado
    Y no se requiere login para verla

  Escenario: TC-CERT-008 · Solo un certificado por curso
    Dado que ya generé un certificado para un curso
    Cuando vuelvo a la página de detalle de ese curso
    Entonces veo directamente "🏆 Ver certificado"
    Y NO veo el botón "Solicitar certificado"
    Y el modal NO vuelve a aparecer
```
