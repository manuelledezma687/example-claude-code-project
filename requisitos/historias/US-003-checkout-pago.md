# US-003 · Checkout y pago de cursos

## Historia
Como estudiante que quiere acceder a un curso de pago,
quiero poder comprarlo de forma segura con tarjeta,
para inscribirme inmediatamente y empezar a aprender.

## Criterios de aceptación

### Acceso al checkout (/es/courses/[slug]/checkout)
- Solo accesible si el usuario está logueado
- Usuario no logueado → redirige a /es/login
- Muestra resumen del curso: título, precio base y precio final

### Código de descuento
- Campo para introducir código promocional
- Códigos válidos: DESCUENTO30 (30%) y DESCUENTO20 (20%)
- Al aplicar un código válido: se muestra el descuento y el nuevo precio
- Al aplicar un código inválido: mensaje de error claro
- El descuento se aplica sobre el precio base, antes del IVA

### IVA europeo
- El usuario selecciona su país
- Para países de la UE se aplica el IVA correspondiente (España: 21%)
- Para países fuera de la UE: sin IVA
- El precio final = (precio base − descuento) × (1 + IVA%)

### Pago con Stripe
- Formulario de tarjeta embebido (iframe de Stripe)
- Pago exitoso → redirige a /es/courses/[slug]/payment/success
- Pago fallido → mensaje de error, el usuario puede reintentar
- 3D Secure se lanza si el banco lo requiere

### Post-pago
- El estudiante queda inscrito automáticamente
- Recibe email de confirmación de compra (gestionado por el backend)

## Reglas de negocio
- Un solo código de descuento por transacción
- El precio nunca puede resultar negativo
- El IVA no se aplica a usuarios con país fuera de la UE

## Notas técnicas
- Los códigos de descuento se leen de variables de entorno:
  NEXT_PUBLIC_DISCOUNT_CODE_30 y NEXT_PUBLIC_DISCOUNT_CODE_20
- La sesión de Stripe se crea en el backend al confirmar el pago
- Ruta de éxito: /es/courses/[slug]/payment/success
- Ruta de cancelación: /es/courses/[slug]/payment/cancel
