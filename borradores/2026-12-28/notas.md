# Notas de revisión — 2026-12-28

Tema principal: `novedades_mes` (dato de 2026-11; elegido por ser dato nuevo del mes). Sin tema secundario.
Los otros tres temas (pensiones vs salarios, desigualdad, deuda SS) ya tienen borrador en PR/ramas anteriores.

## Cifras usadas
| id en hallazgos.json | valor | fuente |
|---|---|---|
| var_interanual_media_real | 0,7 % | INSS; INE IPC |
| var_interanual_media_nominal | 4,7 % | INSS |
| media_ultimo_mes | 1.379,05 €/mes | INSS |
| num_pensiones | 10.568.107 | INSS |
| var_mensual_num | 2.325 | INSS |
| var_interanual_num | 1,4 % | INSS |
| var_interanual_real_jub / viu / ip | 0,5 % / 0,3 % / -0,4 % | INSS; INE IPC |
| real_desde_2010_nacional | 23,7 % | INSS; INE IPC |
| real_desde_2010_max / min | Soria 31,7 % / Huelva 17,9 % | INSS; INE IPC |
| prov_mas_sube / prov_menos_sube | Ceuta 6,3 % / Asturias 3,9 % | INSS |

## Advertencias incluidas
- Efecto sustitución: la pensión media no es la revalorización.
- Pensiones ≠ pensionistas.

## A revisar
- `prov_mas_sube` / `prov_menos_sube`: el JSON no dice si es variación nominal o real; en el post no lo especifico.
- Hay 4 huecos `[OPINIÓN DE DAVID]` por rellenar.
- No comparo con el dato de octubre (-0,2 % real en el borrador del 16-11) porque esa cifra no está en `hallazgos.json`; si quieres usarla, verifícala tú.
- Ceuta aparece como provincia que más sube: conviene tener en cuenta que es un territorio pequeño.

## Datos que faltan / ideas para próximos posts
- Dato que falta: IPC interanual de noviembre de 2026 para explicar el +0,7 % real.
- Dato que falta: serie mensual de variación real reciente (para ver el cambio de signo respecto a octubre).
- Sin cifras todavía: cotizaciones frente a gasto, afiliación.
