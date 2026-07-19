# 01 · Contribución vs Margen

## La idea en 5 líneas

**Contribución es plata ($): venta − costo.** Los pesos que quedan para pagar la estructura. Es un monto.
**Margen es eficiencia (%): contribución ÷ venta.** Cuánto deja cada peso vendido. Es un porcentaje.

Miden cosas distintas y pueden moverse en direcciones opuestas al mismo tiempo. Ahí está la trampa.

## El error de comité

Mismo negocio, dos meses. La venta crece de 100 a 150:

| | Venta | Costo | Contribución | Margen |
|---|---|---|---|---|
| Mes 1 | 100 | 80 | **20** | **20%** |
| Mes 2 | 150 | 126 | **24** | **16%** |

Contribución: 20 → 24 ▲. Más plata en la caja. **Comercial celebra.**
Margen: 20% → 16% ▼. Cada peso vendido rinde menos. **Finanzas alerta.**

Los dos tienen razón — están mirando números distintos. El comité que los usa como sinónimos discute media hora sin darse cuenta de que no está en desacuerdo: está midiendo cosas diferentes. Y la decisión equivocada típica: premiar el crecimiento de contribución sin ver que el margen se está erosionando (descuentos, mix de productos malo, costos que suben más rápido que el precio).

## Córrelo tú

```
Tú → Claude: calcula la variación de contribución y margen: mes 1 venta 100 costo 80, mes 2 venta 150 costo 126
```

O directo en cualquier Python:

```python
v1, c1, v2, c2 = 100, 80, 150, 126
contrib1, contrib2 = v1 - c1, v2 - c2           # 20 → 24  (+20%)
margen1, margen2 = contrib1/v1, contrib2/v2      # 20.0% → 16.0%  (−4 pp)
```

## La regla

> La contribución paga los sueldos. El margen te dice si el crecimiento es sano.
> Nunca reportes una sin la otra — y en un comité, la primera pregunta no es "¿cómo va el margen?" a secas: es "¿margen o contribución?".
