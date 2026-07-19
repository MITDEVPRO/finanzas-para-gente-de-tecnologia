# 05 · Punto de equilibrio — cuánto aire tienes

## La idea en 5 líneas

Tus costos se dividen en **fijos** (existen aunque no vendas nada: sueldos, arriendo, servidores) y **variables** (crecen con cada unidad vendida).
Cada unidad vendida aporta su **margen de contribución unitario** (precio − costo variable) para ir pagando los fijos.
El **punto de equilibrio** es la cantidad exacta de unidades donde los fijos quedan cubiertos: una unidad menos, pierdes plata; una más, empiezas a ganar.

## El error de comité

Fijar precios o metas de venta sin saber dónde está el equilibrio. El síntoma: "vendimos más que el mes pasado" celebrado en una empresa que sigue **bajo** su punto de equilibrio — creció la pérdida más lento, nada más. Y el error espejo en SaaS/startups: no recalcular el equilibrio cuando la estructura fija creció (cada contratación lo mueve hacia arriba).

## Córrelo tú

Costos fijos mensuales 8.000.000, precio unitario 25.000, costo variable unitario 9.000, ventas actuales 700 unidades:

```
Tú → Claude: punto de equilibrio: fijos 8 millones, precio 25000, costo variable 9000, vendo 700 unidades
```

Claude llama a `punto_equilibrio(costos_fijos=8_000_000, precio_unitario=25_000, costo_variable_unitario=9_000, ventas_actuales_unidades=700)`:

```json
{
  "punto_equilibrio_unidades": 500.0,
  "punto_equilibrio_monto": 12500000.0,
  "margen_contribucion_unitario": 16000,
  "razon_margen_contribucion_pct": 64.0,
  "margen_seguridad_pct": 28.57,
  "interpretacion": "Las ventas pueden caer 28.57% antes de entrar en pérdida."
}
```

El número que importa para dormir tranquilo es el **margen de seguridad**: 28,6% de aire. Si tus ventas son estacionales y el peor mes cae 35%… ya sabes qué mes te va a doler.

## La regla

> Conoce tu punto de equilibrio al día — no al cierre del mes.
> Cada costo fijo nuevo (una contratación, una suscripción, un arriendo) lo sube; pregunta siempre: ¿cuántas unidades más hay que vender para pagar esto?
