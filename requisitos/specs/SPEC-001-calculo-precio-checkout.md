# SPEC-001 · Cálculo de precio en el checkout

## Fórmula de precio final

```
precio_final = (precio_base − descuento) × (1 + iva_rate)
```

Donde:
- `precio_base`  = precio del curso en euros (ej. 49.00)
- `descuento`    = precio_base × porcentaje_codigo / 100  (si hay código)
- `iva_rate`     = 0.21 para España, según tabla EU_VAT para el resto de la UE,
                   0 para países fuera de la UE
- `precio_final` = redondeado a 2 decimales

## IVA por país (muestra)

| País    | Código | IVA %  |
|---------|--------|--------|
| España  | ES     | 21%    |
| Alemania| DE     | 19%    |
| Francia | FR     | 20%    |
| Italia  | IT     | 22%    |
| Portugal| PT     | 23%    |
| México  | MX     | 0%     |
| EE.UU.  | US     | 0%     |

## Ejemplos de cálculo

### Curso de €49 · Usuario España · Sin código
```
descuento     = 0
base neta     = 49.00
IVA (21%)     = 10.29
precio_final  = 59.29
```

### Curso de €49 · Usuario España · Código DESCUENTO30
```
descuento     = 49 × 0.30 = 14.70
base neta     = 49 − 14.70 = 34.30
IVA (21%)     = 7.20
precio_final  = 41.50
```

### Curso de €49 · Usuario México · Código DESCUENTO20
```
descuento     = 49 × 0.20 = 9.80
base neta     = 49 − 9.80 = 39.20
IVA (0%)      = 0
precio_final  = 39.20
```

## Casos límite importantes para QA

- Código con todas mayúsculas y minúsculas → deben ser equivalentes (case-insensitive)
- Precio base = 0 (curso gratuito) → no debe llegar al checkout
- Aplicar dos códigos → solo se acepta el último introducido
- Cambiar el país después de aplicar el código → el IVA se recalcula, el descuento permanece
- País no en la lista → precio sin IVA (comportamiento por defecto)
