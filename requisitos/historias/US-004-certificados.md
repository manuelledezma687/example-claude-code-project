# US-004 · Certificados de finalización

## Historia
Como estudiante que ha completado un curso,
quiero obtener un certificado de finalización con mi nombre,
para acreditar mis conocimientos adquiridos.

## Criterios de aceptación

### Solicitar certificado
- El botón "Solicitar certificado" solo aparece cuando el progreso del curso es 100%
- Al hacer clic se abre un modal para introducir el nombre completo
  tal como aparecerá en el certificado
- El nombre se pre-rellena con el nombre del perfil del usuario
- El campo nombre es obligatorio (no puede estar vacío)
- Al confirmar → POST /v1/certificates/request/{course_id} con el nombre
- Éxito → el modal se cierra y aparece el botón "Ver certificado"

### Ver y verificar certificado
- El botón "Ver certificado" abre /es/certificates/verify/[code] en nueva pestaña
- La página de verificación muestra: nombre del estudiante, nombre del curso,
  fecha de emisión y es públicamente accesible (sin login)
- La URL con el código es única e irrepetible por estudiante y curso

### Restricciones
- Solo un certificado por estudiante por curso
- Si ya existe el certificado, se muestra directamente "Ver certificado" (sin modal)
- No se puede solicitar el certificado si el progreso es < 100%

## Notas técnicas
- El backend genera el código único del certificado
- GET /v1/certificates/me devuelve la lista de certificados del usuario autenticado
- El progreso se obtiene de GET /v1/progress/me
- Status 'completed' o progress_percent === 100 habilitan el certificado
