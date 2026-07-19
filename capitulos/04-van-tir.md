# 04 · VAN y TIR — cómo se aprueba (o muere) tu proyecto

## La idea en 5 líneas

Un peso hoy vale más que un peso en un año. El **VAN** descuenta los flujos futuros de tu proyecto a la tasa que exige la empresa (el WACC, capítulo 02) y le resta la inversión: si da positivo, el proyecto **crea** valor.
La **TIR** es la tasa a la que el VAN se hace cero — el "rendimiento implícito" del proyecto.
Cuando pides presupuesto para un desarrollo, alguien está haciendo exactamente esta cuenta con tu proyecto. Mejor que la sepas hacer tú primero.

## El error de comité

Comparar proyectos por TIR a secas. La TIR favorece proyectos chicos y rápidos (una TIR de 40% sobre $10M genera menos valor que una de 20% sobre $500M) y asume que los flujos se reinvierten a la misma TIR — casi nunca cierto. El VAN es el que manda; la TIR acompaña. El otro clásico: vender el proyecto con el payback simple ("se paga en 2 años y medio") ignorando el valor del dinero en el tiempo.

## Córrelo tú

Proyecto de automatización: inversión 50.000, flujos de ahorro 15.000 / 18.000 / 22.000 / 25.000 en 4 años, tasa de descuento 12%:

```
Tú → Claude: evalúa el proyecto: inversión 50000, flujos 15000 18000 22000 25000, tasa 12%
```

Claude llama a `van_tir(inversion_inicial=50000, flujos=[15000,18000,22000,25000], tasa_descuento=0.12)`:

```json
{
  "van": 9289.46,
  "tir_pct": 19.8,
  "payback_simple_anios": 2.77,
  "payback_descontado_anios": 3.42,
  "indice_rentabilidad": 1.186,
  "decision": "ACEPTAR (VAN > 0)"
}
```

Fíjate en la diferencia payback simple (2,77 años) vs descontado (3,42): descontar los flujos alarga la recuperación 8 meses. El que presenta con el simple está embelleciendo — a veces sin saberlo.

## La regla

> VAN > 0 con la tasa correcta = el proyecto crea valor. Todo lo demás (TIR, payback, "es estratégico") es contexto.
> Si vas a pedir presupuesto, llega con el VAN calculado: cambias la conversación de "cuánto cuesta" a "cuánto crea".
