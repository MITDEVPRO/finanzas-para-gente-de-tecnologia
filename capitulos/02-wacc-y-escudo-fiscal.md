# 02 · WACC y el escudo fiscal

## La idea en 5 líneas

La plata de tu empresa no es gratis: los accionistas esperan retorno (Ke) y el banco cobra interés (Kd).
El **WACC** es el promedio ponderado de esos dos costos — la vara mínima que cualquier proyecto debe superar.
El detalle que casi todos olvidan: **los intereses de la deuda descuentan impuestos** (escudo fiscal), así que la deuda cuesta menos de lo que dice el pagaré.

## El error de comité

"Nuestro costo de capital es la tasa del banco" — no: eso ignora que el equity es la plata **más cara** de todas (el accionista corre más riesgo que el banco). El error contrario también abunda: calcular el WACC con la tasa de la deuda **antes** de impuesto, inflando la vara y matando proyectos que eran rentables.

## Córrelo tú

Empresa con 60% equity y 40% deuda. El accionista exige 14%, el banco cobra 7%, impuesto corporativo 27%:

```
Tú → Claude: calcula el WACC: equity $600M, deuda $400M, Ke 14%, Kd 7%, impuesto 27%
```

Claude llama a `wacc(valor_equity=600_000_000, valor_deuda=400_000_000, costo_equity=0.14, costo_deuda=0.07, tasa_impuesto=0.27)` y devuelve:

```json
{
  "wacc_pct": 10.44,
  "peso_equity_pct": 60.0,
  "peso_deuda_pct": 40.0,
  "kd_despues_impuesto_pct": 5.11,
  "formula": "WACC = E/(D+E)×Ke + D/(D+E)×Kd×(1-t)"
}
```

Lo que hay que ver ahí: la deuda "del 7%" en realidad cuesta **5,11%** después del escudo fiscal. Por eso el WACC (10,44%) queda bien por debajo del Ke (14%) — la deuda barata abarata el promedio.

## La regla

> El WACC es la tasa de descuento de tus proyectos: si un proyecto no rinde más que el WACC, destruye valor aunque "dé utilidad".
> Y la fórmula viene con el resultado — un número financiero que no puedes auditar es una opinión.
