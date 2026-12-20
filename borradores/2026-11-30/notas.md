# Notas de revisión — 2026-11-30

**Tema elegido:** `deuda_seguridad_social` («¿Se pagan las pensiones con deuda?»). `novedades_mes` ya se trató el 16/11 y `pensiones_vs_salarios` el 23/11; `desigualdad` queda para otra semana. Datos de `hallazgos.json` generados el 2026-11-29.

## Cifras usadas

| Cifra | id en hallazgos.json | Valor | Fuente |
|---|---|---|---|
| Deuda SS 2.º trim. 2026 | deuda_ss_ultima | 136,2 mm€ | BdE, tabla 11.6 |
| Deuda en % PIB | deuda_ss_pib_ultima | 7,8 % | BdE, tabla 11.7 |
| Deuda final 2016 | deuda_ss_base | 17,2 mm€ | BdE, tabla 11.6 |
| Multiplicador | deuda_ss_veces_base | 7,9 veces | BdE; cálculo propio |
| Deuda neta | deuda_ss_neta_ultima | 118,7 mm€ | BdE, tabla 11.6 |
| Activos frente a otras AAPP | activos_ss_ultimo | 17,5 mm€ | BdE, tabla 11.6 |
| Saldo 2025 | saldo_ss_ultimo_anyo | -5,6 mm€ | BdE, tabla 11.3 |
| Saldo 2025 % PIB | saldo_ss_pib_ultimo_anyo | -0,3 % | BdE; cálculo propio |
| Años con déficit | anyos_deficit_ss | 16 de 16 | BdE, tabla 11.3 |
| Saldo acumulado 2010-2025 | saldo_ss_acumulado | -182,4 mm€ | BdE; cálculo propio |
| Deuda neta 2016 (1,2), 2017 (18,2), 2019 (52,0), 2020 (84,8), 2025 (122,0); saldo % PIB 2020 (-2,4) y 2016 (-1,6) | serie_anual | ver post | BdE, tablas 11.3, 11.6, 11.7 |

## Advertencias incluidas
- Deuda = sobre todo préstamos del Estado; se consolida, no se suma.
- Deuda neta negativa durante años por los activos (Fondo de Reserva).
- Saldo SEC 2010: transferencias del Estado cuentan como ingresos; no mide lo que no cubren las cotizaciones.
- Estacionalidad trimestral (solo años completos); el BdE revisa datos hacia atrás.

## A revisar por David
- El post dice que la deuda «ha crecido a partir de 2017» y que hasta 2016 estuvo plana; sale de la serie anual (17,2 mm€ constante hasta 2016). Comprobar que te cuadra con la serie.
- La frase «el déficit anual es hoy mucho más pequeño que hace diez años» compara -1,6 % (2016) con -0,3 % (2025), ambos de la serie anual.
- Nota: el JSON da la deuda de 2025 en 136,2 mm€ (8,1 % del PIB en la serie anual) y la del 2.º trim. 2026 también en 136,2 mm€ (7,8 %); en el post uso 7,8 % solo para el 2.º trim. de 2026.
- Hay tres huecos `[OPINIÓN DE DAVID]` en el post.

## Datos que faltan
- Cotizaciones frente a gasto en pensiones (necesario para responder de verdad a «¿se pagan con deuda?»).
- Transferencias del Estado a la Seguridad Social por año (para separar préstamos de transferencias).
- Estado del Fondo de Reserva.
- Afiliación y relación afiliados/pensionista.

## Ideas para próximos posts
- Desigualdad entre pensionistas (tema `desigualdad`, sin tratar todavía).
- Cotizaciones frente a gasto, cuando haya datos.
