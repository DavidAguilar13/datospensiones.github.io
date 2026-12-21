# Notas para David (borrador 2026-12-21)

**Tema elegido:** `desigualdad` (no tratado antes: 16-nov = novedades del mes, 23-nov = pensiones vs salarios, 30-nov = deuda SS). `novedades_mes` ya se trató y su dato de noviembre no es especialmente llamativo (+0,7 % real).

## Cifras usadas
| Cifra | id en hallazgos.json | Valor | Fuente |
|---|---|---|---|
| Pensionistas bajo el SMI | bajo_smi | 47,8 % | INSS, pensionistas por tramos de cuantía |
| Pensionista mediano | mediana | 1.263 €/mes (aprox.) | idem |
| Mediana mujeres | mediana_mujeres | 1.046 €/mes (aprox.) | idem |
| Mediana hombres | mediana_hombres | 1.446 €/mes (aprox.) | idem |
| Gini | gini | 0,294 | idem |
| P90/P10 | p90_p10 | 4,08 | idem |
| Cuota del 50 % inferior | cuota_50_inferior | 29,0 % | idem |
| Cuota del 10 % superior | cuota_10_superior | 21,1 % | idem |
| Brecha de género | brecha_genero | 21,1 % | idem |
| Provincia con más bajo SMI | bajo_smi_max | Ourense 66,5 % | idem |
| Provincia con menos bajo SMI | bajo_smi_min | Álava 29,7 % | idem |
| Complemento a mínimos | minimos | 22,2 % | idem |
| Pensión media del sistema (nov. 2026) | media_ultimo_mes | 1.379,05 €/mes | INSS, pensiones en vigor |

## Advertencias incluidas
Personas, no pensiones; Gini/percentiles/cuotas aproximados; bajo el SMI ≠ pobreza; brecha de género incluye viudedad.

## Datos que faltan
- Valor del SMI en euros (no está en hallazgos.json, por eso no lo cito).
- Brecha de género solo en pensiones de jubilación.
- Comparativa de la desigualdad con años anteriores (evolución del Gini).
- Cotizaciones frente a gasto y afiliación (sin datos todavía).

## Observaciones
- Solo hay un gráfico para este tema, por lo que el post comenta uno en lugar de 2-3.
- Revisar en `hallazgos.json` la serie anual de deuda SS (tema no usado): el valor de 2025 coincide con el del 2.º trimestre de 2026 (136,2); puede ser un artefacto del script.
- Ideas próximas: evolución de la desigualdad, deuda SS (ya tratada el 30-nov), cotizaciones vs gasto.
