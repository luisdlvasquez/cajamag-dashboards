# Cuadre de ventas 2026-12 (corrida 2027-01-02 00:56 UTC)

Rango: 2026-12-01 a 2026-12-31. Se cuentan los negocios en la etapa ganada de cada pipeline de ventas con Fecha de facturacion dentro del rango.

## Alertas (lo primero que hay que revisar si Operaciones reporta diferencias)
- **Ganados en el mes con Fecha de facturacion vacia o de otro mes: 31 negocios, $18.156.800**
- Consultas a Bitrix fallidas: 1

Posibles ventas no contadas, por asesor (revisar con Operaciones):
- Maria Jose Garcia Guaman: $7.002.300
- Holman Marin Romero: $5.494.000
- Bienvenida Lopez Hurtado: $2.042.700
- Karen Liseth Cantillo De la Cruz: $1.966.500
- Martha Cabrera Montes: $1.635.100
- Oriana Yadith Felizzola Ortega: $16.200

## El mismo soporte de pago en mas de un negocio: 3 casos (0 con el mismo valor)
Mismo archivo y mismo valor = casi seguro venta duplicada. Mismo archivo con valores distintos suele ser un solo pago para varias compras.
- #31557 Bienvenida Lopez Hurtado $6.988.100 (2026-12-17); #41428 Bienvenida Lopez Hurtado $10.494.200 (2026-12-17); #41429 Bienvenida Lopez Hurtado $6.610.700 (2026-12-17)
- #31557 Bienvenida Lopez Hurtado $6.988.100 (2026-12-17); #41428 Bienvenida Lopez Hurtado $10.494.200 (2026-12-17); #41429 Bienvenida Lopez Hurtado $6.610.700 (2026-12-17); #41430 Bienvenida Lopez Hurtado $2.697.200 (2026-12-29)
- #41079 Bienvenida Lopez Hurtado $1.765.000 (2026-12-11); #41083 Bienvenida Lopez Hurtado $1.041.000 (2026-12-11); #41086 Bienvenida Lopez Hurtado $388.000 (2026-12-14); #41156 Bienvenida Lopez Hurtado $8.015.800 (2026-12-17)

## Totales contados por pipeline
- Individual (pipeline 2, etapa CERRADO GANADO): 106 negocios, $89.417.657
- Empresarial (pipeline 1, etapa CERRADO GANADO): 29 negocios, $93.479.064
- IFT (pipeline 4, etapa CERRADO MATRICULARO): 6 negocios, $2.014.800

## Por asesor (valor contado vs Ingreso en Bitrix de esos mismos negocios)
| Asesor | Tipo | Negocios | Contado | Ingreso Bitrix |
|---|---|---:|---:|---:|
| Bienvenida Lopez Hurtado | Empresarial | 10 | $39.351.500 | $39.351.500 |
| Bienvenida Lopez Hurtado | Individual | 11 | $800.200 | $800.200 |
| Eliana Del Socorro Atuesta Oñate | Individual | 1 | $45.658.200 | $45.658.200 |
| Elicenith Carvajalino Del Toro | Empresarial | 1 | $687.500 | $687.500 |
| Elicenith Carvajalino Del Toro | Individual | 10 | $7.560.557 | $7.560.557 |
| Holman Marin Romero | Empresarial | 8 | $30.873.000 | $30.873.000 |
| Holman Marin Romero | Individual | 2 | $138.000 | $138.000 |
| Karen Liseth Cantillo De la Cruz | Empresarial | 2 | $5.638.000 | $5.638.000 |
| Karen Liseth Cantillo De la Cruz | Individual | 10 | $4.104.200 | $4.104.200 |
| Maria Jose Garcia Guaman | Individual | 32 | $20.131.800 | $20.131.800 |
| Martha Cabrera Montes | Individual | 5 | $316.800 | $316.800 |
| Martha Lorena Celedon de la Rosa | Empresarial | 4 | $5.645.800 | $5.645.800 |
| Martha Lorena Celedon de la Rosa | Individual | 5 | $3.565.600 | $3.565.600 |
| Oriana Yadith Felizzola Ortega | Empresarial | 3 | $4.583.264 | $4.583.264 |
| Oriana Yadith Felizzola Ortega | Individual | 23 | $4.692.400 | $4.692.400 |
| Victoria Manjarres Jimenez | Empresarial | 1 | $6.700.000 | $6.700.000 |
| Victoria Manjarres Jimenez | IFT | 6 | $2.014.800 | $2.014.800 |
| Victoria Manjarres Jimenez | Individual | 7 | $2.449.900 | $2.449.900 |

## Ganados este mes que NO se cuentan por la Fecha de facturacion (31)
| ID | Asesor | Pipeline | Etapa | F. creacion | F. facturacion | F. cierre | Ingreso | Detalle |
|---|---|---|---|---|---|---|---:|---|
| 40299 | Bienvenida Lopez Hurtado | VENTA INDIVIDUAL | CERRADO GANADO | 2026-12-03 | 2026-11-30 | 2026-12-03 | $2.042.700 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-03) |
| 39975 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-01 | 2026-11-30 | 2026-12-01 | $2.585.000 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-01) |
| 39985 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-01 | 2026-11-30 | 2026-12-01 | $560.000 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-01) |
| 40116 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-02 | 2026-11-30 | 2026-12-02 | $2.349.000 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-02) |
| 39641 | Karen Liseth Cantillo De la Cruz | VENTA EMPRESARIAL | CERRADO GANADO | 2026-11-30 | 2026-11-30 | 2026-12-22 | $1.966.500 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-22) |
| 39382 | Maria Jose Garcia Guaman | VENTA INDIVIDUAL | CERRADO GANADO | 2026-11-27 | 2026-11-26 | 2026-12-01 | $452.700 | Fecha de facturacion 2026-11-26 fuera del mes (cerrado 2026-12-01) |
| 40178 | Maria Jose Garcia Guaman | VENTA INDIVIDUAL | CERRADO GANADO | 2026-12-02 | 2026-11-30 | 2026-12-02 | $1.255.800 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-02) |
| 40180 | Maria Jose Garcia Guaman | VENTA INDIVIDUAL | CERRADO GANADO | 2026-12-02 | 2026-11-30 | 2026-12-02 | $2.782.200 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-02) |
| 40181 | Maria Jose Garcia Guaman | VENTA INDIVIDUAL | CERRADO GANADO | 2026-12-02 | 2026-11-30 | 2026-12-02 | $2.511.600 | Fecha de facturacion 2026-11-30 fuera del mes (cerrado 2026-12-02) |
| 12835 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2025-10-08 | 2026-10-03 | 2026-12-04 | $50.000 | Fecha de facturacion 2026-10-03 fuera del mes (cerrado 2026-12-04) |
| 18978 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-03-15 | 2026-03-03 | 2026-12-04 | $216.000 | Fecha de facturacion 2026-03-03 fuera del mes (cerrado 2026-12-04) |
| 18980 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-03-15 | 2026-03-02 | 2026-12-04 | $174.000 | Fecha de facturacion 2026-03-02 fuera del mes (cerrado 2026-12-04) |
| 18981 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-03-15 | 2026-03-02 | 2026-12-04 | $348.000 | Fecha de facturacion 2026-03-02 fuera del mes (cerrado 2026-12-04) |
| 24067 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-29 | 2026-06-29 | 2026-12-04 | $36.400 | Fecha de facturacion 2026-06-29 fuera del mes (cerrado 2026-12-04) |
| 24086 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-29 | 2026-06-29 | 2026-12-04 | $18.200 | Fecha de facturacion 2026-06-29 fuera del mes (cerrado 2026-12-04) |
| 24708 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $62.800 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24710 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $49.500 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24711 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $47.100 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24713 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $47.100 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24715 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $31.400 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24717 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $47.100 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24718 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $47.100 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24723 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $54.600 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24727 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $18.200 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24728 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-30 | 2026-12-04 | $18.200 | Fecha de facturacion 2026-06-30 fuera del mes (cerrado 2026-12-04) |
| 24730 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-06-30 | 2026-06-03 | 2026-12-04 | $54.600 | Fecha de facturacion 2026-06-03 fuera del mes (cerrado 2026-12-04) |
| 25395 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-07-09 | 2026-07-09 | 2026-12-04 | $62.800 | Fecha de facturacion 2026-07-09 fuera del mes (cerrado 2026-12-04) |
| 25463 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-07-09 | 2026-07-02 | 2026-12-04 | $36.400 | Fecha de facturacion 2026-07-02 fuera del mes (cerrado 2026-12-04) |
| 25769 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-07-09 | 2026-07-04 | 2026-12-04 | $145.600 | Fecha de facturacion 2026-07-04 fuera del mes (cerrado 2026-12-04) |
| 38052 | Martha Cabrera Montes | VENTA INDIVIDUAL | CERRADO GANADO | 2026-11-17 | 2026-11-17 | 2026-12-04 | $70.000 | Fecha de facturacion 2026-11-17 fuera del mes (cerrado 2026-12-04) |
| 40561 | Oriana Yadith Felizzola Ortega | VENTA INDIVIDUAL | CERRADO GANADO | 2026-12-09 | 2026-11-24 | 2026-12-09 | $16.200 | Fecha de facturacion 2026-11-24 fuera del mes (cerrado 2026-12-09) |

## Con Fecha de facturacion en el mes pero en otra etapa exitosa (0)
Ninguno.

## Ganados con Fecha de facturacion en el mes en otros pipelines (0)
Ninguno.

## Negocios contados por su Ingreso (productos en $0 o ilegibles) (0)
Ninguno.

## Negocios donde Precio x Cantidad de productos no coincide con el Ingreso (0)
Ninguno.

## Lineas con precio/cantidad sospechosos (17)
| ID | Asesor | Pipeline | Etapa | F. creacion | F. facturacion | F. cierre | Ingreso | Detalle |
|---|---|---|---|---|---|---|---:|---|
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Sillas vestidas: precio 3500.0, cant. 106.0) |
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Refrigerio am (Dedito de queso - Jugo de fruta natural ): precio 7000.0, cant. 106.0) |
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Almuerzo: Parrillada Mixta: Carne de res 150 gr - Pechuga 150 gr – Butifarra – Chorizo - Plátano maduro - Mazorca grillada - Papa: precio 36000.0, cant. 106.0) |
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Gaseosas Pet 400 Ml.: precio 5000.0, cant. 106.0) |
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Refrigerio pm (Arepa rellena con pollo - Jugo de fruta natural): precio 8500.0, cant. 106.0) |
| 41156 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-17 | 2026-12-21 | $8.015.800 | Precio/cantidad sospechosos (Agua Botella Pet 600 Ml.: precio 3300.0, cant. 106.0) |
| 40883 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-16 | 2026-12-14 | 2026-12-16 | $3.888.000 | Precio/cantidad sospechosos (Almuerzo: 150 gr de pollo - 150 gr Cerdo- papa cocida- marzorca y salsa criolla: precio 26000.0, cant. 125.0) |
| 40883 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-16 | 2026-12-14 | 2026-12-16 | $3.888.000 | Precio/cantidad sospechosos (Gaseosa Pet 400 mlt: precio 5000.0, cant. 125.0) |
| 41149 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $3.330.000 | Precio/cantidad sospechosos (Gaseosa Pet 400 mlt : precio 5000.0, cant. 107.0) |
| 41149 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $3.330.000 | Precio/cantidad sospechosos (Almuerzo: 150 gr de pollo - 150 gr Cerdo- papa cocida- marzorca y salsa criolla: precio 26000.0, cant. 107.0) |
| 41150 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $4.625.000 | Precio/cantidad sospechosos (Almuerzo: 150 gr de pollo - 150 gr Cerdo- papa cocida- marzorca y salsa criolla: precio 26000.0, cant. 122.0) |
| 41150 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $4.625.000 | Precio/cantidad sospechosos ( Gaseosa Pet 400 mlt : precio 5000.0, cant. 122.0) |
| 41151 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $4.663.000 | Precio/cantidad sospechosos (Gaseosa Pet 400 mlt : precio 5000.0, cant. 150.0) |
| 41151 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $4.663.000 | Precio/cantidad sospechosos (Almuerzo: 150 gr de pollo - 150 gr Cerdo- papa cocida- marzorca y salsa criolla: precio 26000.0, cant. 150.0) |
| 41153 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $5.903.000 | Precio/cantidad sospechosos (Almuerzo: 150 gr de pollo - 150 gr Cerdo- papa cocida- marzorca y salsa criolla: precio 26000.0, cant. 190.0) |
| 41153 | Holman Marin Romero | VENTA EMPRESARIAL | CERRADO GANADO | 2026-12-21 | 2026-12-18 | 2026-12-21 | $5.903.000 | Precio/cantidad sospechosos (Gaseosa Pet 400 mlt : precio 5000.0, cant. 190.0) |
| 37298 | Victoria Manjarres Jimenez | VENTA EMPRESARIAL | CERRADO GANADO | 2026-11-06 | 2026-12-04 | 2026-12-04 | $6.700.000 | Precio/cantidad sospechosos (Perros calientes mas bebidad: precio 12000.0, cant. 500.0) |

## Negocios creados o cerrados en el mes que NO estan ganados (abiertos o perdidos, con valor) (11)
| ID | Asesor | Pipeline | Etapa | F. creacion | F. facturacion | F. cierre | Ingreso | Detalle |
|---|---|---|---|---|---|---|---:|---|
| 24745 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-06-30 | - | 2026-12-01 | $3.161.800 | No esta en la etapa ganada |
| 26824 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-07-25 | - | 2026-12-01 | $832.400 | No esta en la etapa ganada |
| 40072 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-12-01 | - | 2026-12-01 | $4.863.000 | No esta en la etapa ganada |
| 41073 | Bienvenida Lopez Hurtado | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-12-20 | - | 2026-12-20 | $2.169.085 | No esta en la etapa ganada |
| 37936 | Karen Liseth Cantillo De la Cruz | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-11-17 | - | 2026-12-17 | $1.984.000 | No esta en la etapa ganada |
| 38148 | Maria Jose Garcia Guaman | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-11-18 | - | 2026-12-18 | $4.208.864 | No esta en la etapa ganada |
| 36442 | Oriana Yadith Felizzola Ortega | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-10-26 | - | 2026-12-03 | $141.500 | No esta en la etapa ganada |
| 36984 | Oriana Yadith Felizzola Ortega | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-11-03 | - | 2026-12-03 | $4.368.000 | No esta en la etapa ganada |
| 39114 | Oriana Yadith Felizzola Ortega | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-11-25 | - | 2026-12-07 | $410.600 | No esta en la etapa ganada |
| 39926 | Oriana Yadith Felizzola Ortega | VENTA EMPRESARIAL | EN ESPERA DE OC | 2026-12-01 | - | 2026-12-01 | $3.160.480 | No esta en la etapa ganada |
| 40228 | Oriana Yadith Felizzola Ortega | VENTA EMPRESARIAL | CERRADO PERDIDO | 2026-12-03 | - | 2026-12-10 | $2.272.200 | No esta en la etapa ganada |

## Revision puntual de negocios (1)
| ID | Asesor | Pipeline | Etapa | F. creacion | F. facturacion | F. cierre | Ingreso | Detalle |
|---|---|---|---|---|---|---|---:|---|
| 30843 | Maria Jose Garcia Guaman | VENTA INDIVIDUAL | CERRADO GANADO | 2026-09-01 | 2026-09-01 | 2026-09-01 | $7.092.700 | Revision puntual [cat 2, stage C2:WON, fact. cruda '2026-08-31T19:00:00-05:00'] |

## Campos de servicio en Bitrix (cuantas ventas contadas los traen llenos)
- Fecha de prestación del servicio (UF_CRM_1679953828661, tipo date, multiple=False, 0 opciones): Individual: 43/106, Empresarial: 7/29, IFT: 0/6
    - crudo '2026-06-28T19:00:00-05:00' -> '2026-06-28T19:00:00-05:00'
    - crudo '2026-11-30T19:00:00-05:00' -> '2026-11-30T19:00:00-05:00'
    - crudo '2026-11-30T19:00:00-05:00' -> '2026-11-30T19:00:00-05:00'
- Servicios a utilizar (UF_CRM_1681146110054, tipo enumeration, multiple=True, 18 opciones): Individual: 63/106, Empresarial: 13/29, IFT: 0/6
    - crudo [97] -> 'Recreación'
    - crudo [102] -> 'Turismo Social'
    - crudo [97] -> 'Recreación'
- Servicios a cotizar (UF_CRM_1681146530307, tipo enumeration, multiple=True, 28 opciones): Individual: 28/106, Empresarial: 0/29, IFT: 0/6
    - crudo [8506] -> 'RECREACION. STA MTA'
    - crudo [8511] -> 'DEPORTES STA MTA'
    - crudo [8506] -> 'RECREACION. STA MTA'
- Lugar de prestación del servicio (UF_CRM_1681147127230, tipo string, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 7/29, IFT: 0/6
    - crudo 'CABAÑAS DE AERONAUTICA' -> 'CABAÑAS DE AERONAUTICA'
    - crudo 'TEYUNA' -> 'TEYUNA'
    - crudo 'ZONA RESTRIGIDA BOMBERO AEROCIVIL' -> 'ZONA RESTRIGIDA BOMBERO AEROCIVIL'
- Orden de servicio (UF_CRM_1681148244917, tipo file, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 6/29, IFT: 0/6
    - crudo {'id': 59387, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=31557&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=59387', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=31557&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=59387'} -> "{'id': 59387, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=31557&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=59387', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=31557&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=59387'}"
    - crudo {'id': 58783, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41079&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58783', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41079&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58783'} -> "{'id': 58783, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41079&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58783', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41079&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58783'}"
    - crudo {'id': 58785, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41083&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58785', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41083&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58785'} -> "{'id': 58785, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41083&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58785', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41083&fieldName=UF_CRM_1681148244917&dynamic=Y&fileId=58785'}"
- Cotización servicio (UF_CRM_1698765695579, tipo file, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 6/29, IFT: 0/6
    - crudo {'id': 58564, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=40904&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58564', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=40904&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58564'} -> "{'id': 58564, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=40904&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58564', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=40904&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58564'}"
    - crudo {'id': 58776, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41079&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58776', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41079&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58776'} -> "{'id': 58776, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41079&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58776', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41079&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58776'}"
    - crudo {'id': 58784, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41083&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58784', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41083&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58784'} -> "{'id': 58784, 'showUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?ownerId=41083&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58784', 'downloadUrl': '/bitrix/components/bitrix/crm.deal.show/show_file.php?auth=&ownerId=41083&fieldName=UF_CRM_1698765695579&dynamic=Y&fileId=58784'}"
- Servicios (UF_CRM_1743799505479, tipo enumeration, multiple=True, 7 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Presentación portafolio de servicios (UF_CRM_1746571632920, tipo double, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Feria de servicios (UF_CRM_1746571663870, tipo double, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Charla de servicios (UF_CRM_1746571681662, tipo double, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Servicio o área solicitante (UF_CRM_68B71BBA2BFC7, tipo enumeration, multiple=False, 13 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- En cumplimiento de la Ley 1581 de 2012, autorizo que la información suministrada sea utilizada por Cajamag para realizar inscripción a su Agencia de Empleo y promoción de los servicios y actividades de la Caja.                                  (UF_CRM_1757437583566, tipo enumeration, multiple=False, 2 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Fecha orden de servicio (UF_CRM_1759868249553, tipo date, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Orden de Servicio (UF_CRM_1759868270967, tipo file, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Aprobación Servicios Sociales (P) (UF_CRM_1774136849, tipo boolean, multiple=False, 0 opciones): Individual: 106/106, Empresarial: 29/29, IFT: 6/6
    - crudo '0' -> '0'
    - crudo '0' -> '0'
    - crudo '0' -> '0'
- Fecha sugerida por el servicio para iniciar la promoción (p) (UF_CRM_1775067706043, tipo date, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Fecha de visto bueno del servicio (p) (UF_CRM_1776784114702, tipo date, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6
- Fecha sugerida por el servicio para iniciar promoción  (UF_CRM_1783756151828, tipo date, multiple=False, 0 opciones): Individual: 0/106, Empresarial: 0/29, IFT: 0/6

## Ventas contadas por seccion del catalogo de productos de Bitrix
Sin datos (las lineas no traen producto del catalogo).

Consultas a Bitrix que fallaron tras reintentos: 1 ['crm.company.get?ID=9340']
