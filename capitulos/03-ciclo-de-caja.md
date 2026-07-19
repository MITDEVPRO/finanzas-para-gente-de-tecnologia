# 03 · El ciclo de caja (DIO + DSO − DPO)

## La idea en 5 líneas

Entre que pagas a tus proveedores y te paga tu cliente, hay un hueco de días que financias **tú**.
**DIO**: días que tu inventario duerme en bodega. **DSO**: días que demoras en cobrar. **DPO**: días que demoras en pagar.
**CCC = DIO + DSO − DPO** — el ciclo de conversión de caja. Cada día del CCC es capital de trabajo inmovilizado.

## El error de comité

"La empresa es rentable, ¿cuál es el problema?" — que la utilidad está en el estado de resultados y la quiebra ocurre en la caja. Una empresa que vende con 25% de margen pero cobra a 97 días y paga a 45 está financiando ~5 meses de operación con plata propia: si crece rápido, **crecer la mata** (cada peso de venta nueva exige capital de trabajo que no tiene). Es el clásico "murió de éxito".

## Córrelo tú

Empresa con ventas 12.000, costo de ventas 9.000, inventario promedio 2.500, cuentas por cobrar 3.200, cuentas por pagar 1.100:

```
Tú → Claude: calcula DIO, DSO, DPO y ciclo de caja: ventas 12000, costo 9000, inventario 2500, CxC 3200, CxP 1100
```

Claude llama a `ratios_eficiencia(...)` y devuelve:

```json
{
  "dio_dias_inventario": 101.4,
  "dso_dias_cobro": 97.3,
  "dpo_dias_pago": 44.6,
  "ccc_ciclo_conversion_caja": 154.1,
  "rotacion_inventario_veces": 3.6
}
```

**154 días de ciclo**: cinco meses entre poner la plata y recuperarla. Las tres palancas, en orden de dificultad: cobrar antes (DSO — facturación al día, cobranza activa), rotar más el inventario (DIO — comprar mejor, matar el stock muerto), negociar plazo con proveedores (DPO — la palanca gratis, pero tiene techo).

## La regla

> La utilidad es una opinión; la caja es un hecho.
> Antes de celebrar el crecimiento pregunta: ¿con qué plata vamos a financiar los días de ciclo de la venta nueva?
