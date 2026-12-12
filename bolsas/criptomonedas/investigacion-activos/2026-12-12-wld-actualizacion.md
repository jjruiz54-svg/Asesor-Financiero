# WLD — Worldcoin (Actualización 2026-12-12)

- **Bolsa / mercado:** Mercado global de criptomonedas (activo digital, red propia World Chain / Ethereum L2). No cotiza en ninguna bolsa tradicional de las cubiertas por este repositorio.
- **Fecha de análisis:** 2026-12-12 (sábado)
- **Fecha de corte de datos:** jueves 2026-12-11. Las cifras provienen de fragmentos de CoinMarketCap, CoinGecko, CoinDesk, The Block y Decrypt **recuperados por búsqueda web el 2026-12-12**. Igual que en la ficha anterior, el acceso directo a coindesk.com, coinmarketcap.com y coingecko.com falló desde el entorno (error de resolución DNS `ENOTFOUND`), así que ninguna página se pudo abrir para confirmar la hora exacta de cada dato. Además, el presupuesto de búsquedas web de la sesión se agotó antes de completar algunos precios (ver "Limitación metodológica"). Convenciones de cada plataforma:
  - **CoinMarketCap (CMC), tablas históricas:** cierre diario en horario UTC. Las **tablas de conversión a USDT** usan la tasa de las 00:00 UTC, que en la práctica equivale al cierre del día anterior.
  - **CoinGecko, tabla histórica:** cierre diario en horario UTC.
  - **CoinDesk:** cotizaciones con hora del Este de EE. UU. (ET; en diciembre, EST = UTC−5).
- **Analista / agente:** Sub-agente `criptomonedas` (Claude Code)
- **Documentos relacionados:** `2026-07-17-wld-analisis.md` (ficha base completa), `2026-08-30-wld-actualizacion.md`, `2026-09-25-wld-actualizacion.md`, `2026-10-02-wld-actualizacion.md` y `2026-10-09-wld-actualizacion.md`. Esta última es la **base de comparación** de este documento (precios del 9-oct). Esta actualización es puntual y no reemplaza la ficha base.

## Nota de cobertura obligatoria (regla del repositorio)

**WLD no forma parte del top 10 por capitalización de mercado a la fecha de corte; se incluye de forma obligatoria por directriz del repositorio**, como posición 11. Su puesto en el ranking de CoinDesk el 11-dic (9:10 a. m. EST) era el **#64** (Fuente: CoinDesk, 2026-12-11). Una ficha de CoinMarketCap sin fecha exacta, recuperada el 2026-12-12, lo ubicaba en el **#58** (Fuente: CoinMarketCap, recuperado 2026-12-12). Ambas cifras están lejos del #43 de la ficha anterior y muy lejos del top 10, cuyo #10 ronda los US$12.700–14.000 millones de capitalización.

*Glosario rápido (términos nuevos en esta serie de fichas):*
- **Capitalización de mercado:** precio × unidades en circulación.
- **Valor totalmente diluido (FDV):** precio × suministro máximo (incluye tokens aún no emitidos o bloqueados).
- **Mínimo histórico (ATL):** precio más bajo registrado desde el lanzamiento.
- **Precio realizado (realized price):** precio medio al que se movieron por última vez todas las monedas de BTC en circulación; se usa como aproximación del costo medio de los tenedores.
- **Criptografía poscuántica:** algoritmos diseñados para resistir ataques de futuros computadores cuánticos. Las firmas de BTC y ETH usan criptografía de curva elíptica, que en teoría sería vulnerable a un computador cuántico suficientemente potente.
- **Media móvil simple de 200 días (SMA 200):** promedio de los últimos 200 cierres diarios; indicador técnico de tendencia de largo plazo.

### Ranking top 10 a la fecha de corte y variación desde el 9-oct

**Composición:** los **mismos 10 activos** del 9-oct siguen en el top 10 de CoinMarketCap, pero **cambió el orden**: USD Coin (USDC) subió del #6 al **#4**, por delante de BNB (#5) y XRP (#6). La razón es mecánica: las stablecoins (monedas estables ligadas al dólar) mantienen su valor mientras el resto del mercado se desplomó.

- **Ranking fechado (el único con fecha exacta verificada):** instantánea histórica de CMC del **4-dic-2026**. Orden: BTC, ETH, USDT, USDC, BNB, XRP, SOL, TRX; Zcash #9 (~US$15.500 millones) e Hyperliquid #10 (~US$15.400 millones) (Fuente: CoinMarketCap, Historical Snapshot, 2026-12-04).
- **Ranking más reciente, sin fecha exacta:** la portada de CMC (compatible con el 10-dic) mantiene los ocho primeros, con Hyperliquid #9 (~US$15.100 millones) y Zcash #10 (~US$12.700 millones) (Fuente: CoinMarketCap, recuperado 2026-12-12). El listado de CoinDesk (compatible con el 11-dic) coincide en los ocho primeros: BTC ~US$938.000 millones, ETH ~US$174.000 millones, USDT ~US$172.000 millones, USDC ~US$70.000 millones, BNB ~US$57.000 millones, XRP ~US$49.000 millones, SOL ~US$34.000 millones, TRX ~US$26.000 millones; pero pone a Hyperliquid #9 (~US$18.000 millones) y a **WhiteBIT Coin (WBT)** #10 (~US$14.000 millones), en lugar de Zcash (Fuente: CoinDesk, recuperado 2026-12-12). La diferencia se debe a la metodología de cada plataforma. **Este repositorio usa CoinMarketCap como referencia de ranking**, por lo que WBT no se incorpora. **El orden de los puestos 9 y 10 al 11-dic es un dato no verificado** (alterna entre ZEC y HYPE según la fecha).
- **Dato llamativo:** según CoinDesk, ETH (~US$174.000 millones) supera por muy poco a USDT (~US$172.000 millones). Si ETH cae un ~1–2% más, Tether pasaría al #2 (cálculo y observación del analista; fecha exacta del listado no verificada).

**Base de comparación:** los precios del 9-oct de la ficha anterior (BTC 82.450 CoinDesk; ETH ~2.500 CoinDesk / 2.487,75 USDT CMC; BNB 741,74, SOL 109,07 y HYPE 84,14, cierres UTC de CoinGecko; WLD 0,49 CoinDesk). Las variaciones las calculó el analista como (precio final / precio base) − 1. Se prioriza **la misma plataforma en ambas fechas**; cuando no fue posible, se indica "mezcla plataformas" (precisión aproximada de ±1–2 puntos).

| Puesto (CMC) | Activo | Precio a la fecha de corte (USD) | Cap. (USD) | Precio base 9-oct (USD) | Var. desde 9-oct | Fuente / fecha / hora |
|---|---|---|---|---|---|---|
| 1 | Bitcoin (BTC) | **46.978** (11-dic, 1:04 p. m. EST) / 46.876,63 (cierre UTC 10-dic) | 943.656 millones (CMC, 10-dic) | 82.450 (CoinDesk) | **-43,0%** (CoinDesk vs. CoinDesk) | CoinDesk, 2026-12-11 / CoinMarketCap, 2026-12-10 |
| 2 | Ethereum (ETH) | **1.448,06** (cierre UTC 10-dic) / 1.444,87 (11-dic, intradía) | ~174.000 millones (CoinDesk, sin fecha exacta) | 2.487,75 USDT (CMC, 00:00 UTC 9-oct) | **-41,8%** (CMC vs. CMC); -42,1% frente a los ~2.500 de CoinDesk | CoinMarketCap, 2026-12-10 / 2026-12-11 |
| 3 | Tether (USDT) | ~1,00 (0,9988 cierre 30-nov; 0,9992 el 4-dic) | ~172.000 millones (CoinDesk, sin fecha exacta) | dato no verificado | Stablecoin; sin variación relevante | CoinMarketCap, 2026-11-30 / 2026-12-04 |
| 4 (antes 6) | USD Coin (USDC) | ~1,00 (1,0001 el 4-dic) | ~70.000 millones (CoinDesk, sin fecha exacta) | dato no verificado | Stablecoin | CoinMarketCap, 2026-12-04 |
| 5 (antes 4) | BNB | dato no verificado al 11-dic. Referencias: **519,42** (cierre UTC 3-dic, CoinGecko); 464,85 (cotización 9-dic, CMC) | ~57.000 millones (CoinDesk, sin fecha exacta) | 741,74 (CoinGecko) | **-30,0% hasta el 3-dic** (CoinGecko vs. CoinGecko); -37,3% hasta el 9-dic (mezcla plataformas) | CoinGecko, 2026-12-03 / CoinMarketCap, 2026-12-09 |
| 6 (antes 5) | XRP | dato no verificado al 11-dic. Referencia: 0,7342 (CMC, 4-dic) | ~49.000 millones (CoinDesk, sin fecha exacta) | dato no verificado (referencia 1,42 el 8-oct, CMC AI) | ~-48% del 8-oct al 4-dic (solo indicativo) | CoinMarketCap, 2026-12-04 |
| 7 | Solana (SOL) | **57,88** (cierre UTC 10-dic). Referencia homogénea: 68,79 (cierre UTC 3-dic, CoinGecko) | ~34.000 millones (CoinDesk, sin fecha exacta) | 109,07 (CoinGecko) | **-46,9% hasta el 10-dic** (mezcla plataformas); -36,9% hasta el 3-dic (CoinGecko vs. CoinGecko) | CoinMarketCap, 2026-12-10 / CoinGecko, 2026-12-03 |
| 8 | TRON (TRX) | dato no verificado | ~26.000 millones (CoinDesk, sin fecha exacta) | dato no verificado | No calculable | — |
| 9 / 10 | Hyperliquid (HYPE) | **60,22** (cierre UTC 10-dic). Referencia homogénea: 62,45 (cierre UTC 6-dic, CoinGecko) | ~15.100 millones (CMC, sin fecha exacta) | 84,14 (CoinGecko) | **-28,4% hasta el 10-dic** (mezcla plataformas); -25,8% hasta el 6-dic (CoinGecko vs. CoinGecko) | CoinMarketCap, 2026-12-10 / CoinGecko, 2026-12-06 |
| 9 / 10 | Zcash (ZEC) | dato no verificado | ~12.700 millones (CMC, sin fecha exacta); ~15.500 millones el 4-dic | dato no verificado | No calculable | CoinMarketCap, 2026-12-04 |
| **11 (obligatorio)** | **Worldcoin (WLD)**, #64 en CoinDesk (#58 en una ficha de CMC sin fecha) | **0,20** (11-dic, 9:10 a. m. EST) | **775,49 millones** | **0,49** (CoinDesk, 5:14 a. m. ET) | **-59,2%** (CoinDesk vs. CoinDesk) | **CoinDesk, 2026-12-11** |

**Notas sobre la tabla:**

- **WLD:** ambos precios de CoinDesk vienen redondeados a dos decimales. Con el redondeo, la caída real está entre -57,7% y -60,6% (cálculo del analista). La capitalización de CoinDesk (US$775,49 millones) es un 58,5% menor que la estimación de ~US$1.870 millones del 9-oct, aunque aquella era una estimación del analista y no un dato publicado.
- **BTC:** la comparación es la más homogénea de la tabla (CoinDesk vs. CoinDesk), aunque mezcla horas: tarde del 9-oct y mediodía del 11-dic.
- **ETH:** la base de CMC (00:00 UTC del 9-oct) equivale al cierre del 8-oct; la comparación con el cierre del 10-dic de la misma plataforma da -41,8%.
- **BNB, SOL y HYPE:** no se recuperó un cierre de CoinGecko del 10 u 11-dic. Se muestran dos cifras: la homogénea (CoinGecko con CoinGecko, pero a una fecha anterior) y la más reciente (mezcla plataformas).
- **Datos que faltan:** TRX y ZEC no tienen precio verificado; XRP y BNB no tienen precio verificado al 11-dic. No se completan con estimaciones.
- **Capitalización total del mercado y dominancia de BTC al 11-dic:** dato no verificado.

## Resumen ejecutivo

Al 11 de diciembre de 2026, WLD cotiza en ~US$0,20 según CoinDesk, con una capitalización de US$775,49 millones y el puesto #64 de su ranking (Fuente: CoinDesk, 2026-12-11). Eso supone **-59,2% frente a los US$0,49 del 9-oct**, con la misma fuente. El 5-dic marcó un **nuevo mínimo histórico de US$0,1761** (Fuente: CoinMarketCap, recuperado 2026-12-12), por debajo del anterior de US$0,2279 (17-may-2026). Fueron dos meses de **mercado bajista generalizado**: BTC cayó -43,0% (de US$82.450 a US$46.978) y tuvo en noviembre su peor mes desde junio de 2022 (Fuente: CoinDesk, 2026-11-30; CoinDesk, 2026-12-11). Hubo cuatro detonantes principales: el hackeo récord a Binance (~US$6.300 millones, 29-oct), salidas récord de los ETF de bitcoin en noviembre (US$6.200 millones), una venta de pánico por una alerta del Gobierno de EE. UU. sobre criptografía poscuántica (3-dic) y la subida de tasas de la Fed del 9-dic, con señales de más subidas en 2027. WLD volvió a comportarse como activo de **beta alta**: cayó más que BTC, ETH, SOL, BNB y HYPE.

## Datos clave

- **Puesto en el ranking:** **#64** según CoinDesk al 11-dic, 9:10 a. m. EST (Fuente: CoinDesk, 2026-12-11); **#58** en una ficha de CoinMarketCap sin fecha exacta (Fuente: CoinMarketCap, recuperado 2026-12-12). Fuera del top 10; se incluye como **posición 11 obligatoria**. Fecha de corte del ranking: 2026-12-11 (ranking fechado de referencia: CMC, 2026-12-04).
- **Precio (spot):** US$0,20 a las 9:10 a. m. EST del 11-dic (Fuente: CoinDesk, 2026-12-11). Referencias cercanas: US$0,208 el 10-dic, con -13,57% en 7 días y volumen 24h +42,93% (Fuente: CoinMarketCap, CMC AI, 2026-12-10); US$0,2011 en una ficha de CMC sin fecha exacta (Fuente: CoinMarketCap, recuperado 2026-12-12). No se recuperó un cierre diario del 11-dic: dato no verificado.
- **Capitalización de mercado:** US$775,49 millones (Fuente: CoinDesk, 2026-12-11). CMC mostraba ~US$769,57 millones en una ficha sin fecha exacta (Fuente: CoinMarketCap, recuperado 2026-12-12).
- **Valor totalmente diluido (FDV):** US$2.030 millones (Fuente: CoinDesk, 2026-12-11).
- **Volumen 24h:** US$35,07 millones (Fuente: CoinDesk, 2026-12-11). Es un **82,1% menos** que los US$195,84 millones del 9-oct (Fuente: CoinDesk, 2026-10-09; cálculo del analista). El interés de mercado en WLD se contrajo fuertemente.
- **Suministro circulante:** la ficha de CMC AI menciona ~3.790 millones de WLD frente a un suministro máximo de 10.000 millones (Fuente: CoinMarketCap, CMC AI, recuperado 2026-12-12; fecha exacta no verificada). La división de capitalización entre precio de CoinDesk sugeriría ~3.880 millones, pero el precio está redondeado y el resultado es solo una **estimación del analista**.
- **Mínimo y máximo históricos:** **nuevo ATL de US$0,1761 el 5-dic-2026** (Fuente: CoinMarketCap, recuperado 2026-12-12), que reemplaza al de US$0,2279 del 17-may-2026. ATH de US$11,82 (10-mar-2024) (Fuente: CoinMarketCap, 2026-10-02). A US$0,20, WLD está ~13,6% por encima del nuevo ATL y ~98,3% por debajo del ATH (cálculo del analista).
- **Soporte técnico citado:** US$0,1923, nivel registrado el 7-dic (Fuente: CoinMarketCap, CMC AI, recuperado 2026-12-12). *Es un nivel de análisis técnico, no un dato fundamental.*
- **Dividendos / múltiplos:** no aplican. WLD es un token y no reparte dividendos ni tiene utilidades por acción.

## Recorrido de WLD del 9 de octubre al 11 de diciembre de 2026

| Hito | Fecha | Precio WLD (USD) | Fuente | Variación (cálculo del analista) |
|---|---|---|---|---|
| Base (ficha anterior) | 2026-10-09, 5:14 a. m. ET | 0,49 | CoinDesk, 2026-10-09 | — |
| **Fin de octubre** | 00:00 UTC del 1-nov (≈ cierre del 31-oct) | **0,3923** (USDT) | CoinMarketCap, 2026-11-01 | -19,9% vs. 9-oct (mezcla plataformas) |
| Inicio de noviembre | 2026-11-02 (00:00 UTC) | 0,3872 (USDT); 0,383 intradía (-4,07% en 24h) | CoinMarketCap, 2026-11-02 | — |
| Inicio de noviembre | 2026-11-03 | 0,37 (volumen 24h US$77,17 millones) | CoinDesk, 2026-11-03 | -24,5% vs. 9-oct (CoinDesk vs. CoinDesk) |
| Mitad de noviembre | 2026-11-16 | 0,269 (-16,33% en 7 días; -48,12% en 30 días) | CoinMarketCap, CMC AI, 2026-11-16 | -31,4% vs. 1-nov (CMC vs. CMC) |
| **Fin de noviembre** | 2026-11-30 | **dato no verificado** | — | — |
| Nuevo mínimo histórico | 2026-12-05 | 0,1761 | CoinMarketCap, recuperado 2026-12-12 | — |
| Previo al corte | 2026-12-10 | 0,208 | CoinMarketCap, CMC AI, 2026-12-10 | -47,0% vs. 1-nov (CMC vs. CMC) |
| **Corte** | 2026-12-11, 9:10 a. m. EST | **0,20** | CoinDesk, 2026-12-11 | **-59,2% vs. 9-oct** (CoinDesk vs. CoinDesk); -45,9% vs. 3-nov |

**Lectura:** la caída no fue un solo desplome, sino un **descenso escalonado**: ~-20% en las tres últimas semanas de octubre, ~-31% en la primera mitad de noviembre (hackeo a Binance y ventas de grandes tenedores) y otro tramo bajista en diciembre hasta el nuevo mínimo del 5-dic. No se pudo verificar el precio de fin de noviembre, por lo que no se puede separar con precisión el tramo de noviembre del de diciembre.

**Comparación con BTC y ETH (cierres UTC de CoinMarketCap, misma plataforma):**

| Activo | Cierre 31-oct | Cierre 30-nov | Cierre 10-dic | Var. noviembre | Var. 1–10 dic |
|---|---|---|---|---|---|
| BTC | 77.434,75 | ~59.536 | 46.876,63 | -23,1% | -21,3% |
| ETH | 2.252,75 | 1.663,07 | 1.448,06 | -26,2% | -12,9% |

(Fuente: CoinMarketCap, tablas históricas de BTC y ETH, recuperado 2026-12-12; variaciones calculadas por el analista.)

**Comparación de los dos meses (desde el 9-oct; ver advertencias de la tabla del ranking):** WLD -59,2%; SOL -46,9%; BTC -43,0%; ETH -41,8%; BNB -30,0% (hasta el 3-dic) / -37,3% (hasta el 9-dic); HYPE -28,4%. WLD fue el peor del grupo.

## Comportamiento histórico (resumen)

WLD se lanzó el 24 de julio de 2023, así que su **historial disponible empieza en esa fecha y es inferior a la ventana mínima de 5 años**. El detalle está en la ficha base `2026-07-17-wld-analisis.md`.

Recorrido en las fichas del repositorio:
- **CoinMarketCap:** US$0,378 (30-ago) → US$0,432 (25-sep) → US$0,568 (02-oct) → US$0,392 (01-nov, 00:00 UTC) → US$0,269 (16-nov) → US$0,1761 (05-dic, ATL) → US$0,208 (10-dic).
- **CoinDesk:** US$0,41 (24-sep) → US$0,5463 (02-oct) → US$0,49 (09-oct) → US$0,37 (03-nov) → US$0,20 (11-dic).

En CoinDesk, el precio del 11-dic está un **-51,2% por debajo** del nivel del 24-sep (cálculo del analista). El rally de finales de septiembre se borró por completo y el token marcó un nuevo mínimo histórico.

## Eventos relevantes del 10 de octubre al 11 de diciembre de 2026

### Hechos específicos de WLD / World

1. **World ID para bancos (18-oct).** En la conferencia Money20/20, World lanzó un paquete de World ID para bancos y empresas financieras que combina la app World ID, World ID para Zoom (ya disponible para todos tras una beta iniciada en abril) y World ID para agentes de IA. No se nombró a ningún banco cliente ni se publicaron precios. World afirma que más de **18 millones de personas** tienen una prueba de humanidad (Proof of Human) (Fuente: The Block, 2026-10-18; Decrypt, 2026-10). El anuncio no frenó la caída del precio.
2. **Presión vendedora por el hackeo a Binance y por grandes tenedores (inicio de noviembre).** WLD cayó 4,5% en 19 horas. CoinMarketCap lo atribuyó a ventas forzadas desde billeteras vinculadas al atacante de Binance y a que un gran tenedor depositó **56,15 millones de WLD** (~US$25,85 millones) en exchanges durante los diez días previos (Fuente: CoinMarketCap, Top Stories "Worldcoin (WLD) Down 4.5% Amid Binance Hack, Whale Deposits", 2026-11-05 aprox.; fecha exacta no verificada).
3. **Posicionamiento bajista (2-nov).** WLD cayó 4,07% hasta US$0,383 mientras los grandes traders giraban hacia posiciones cortas (apuestas a la baja) (Fuente: CoinMarketCap, CMC AI, 2026-11-02).
4. **Nuevo mínimo histórico (5-dic):** US$0,1761, en la misma semana de la venta por la alerta poscuántica (Fuente: CoinMarketCap, recuperado 2026-12-12).
5. **ETF de Grayscale sobre WLD (GWLD).** A la fecha de corte **no se encontró evidencia de lanzamiento ni de aprobación**. El último documento verificado sigue siendo el S-1 del 20-jul-2026 (Fuente: SEC EDGAR, 2026-07-20). Estado actual: dato no verificado.
6. **Desbloqueos de tokens entre octubre y diciembre:** no se verificaron eventos concretos en el periodo. Sigue vigente el ritmo de desbloqueo diario reducido a ~2,9 millones de WLD desde el 24-jul-2026 (Fuente: CoinMarketCap, Top Stories, 2026-07). Dato del periodo: no verificado.
7. **Frente regulatorio biométrico:** no se encontraron nuevas prohibiciones ni sanciones contra World en las fuentes de confianza entre el 10-oct y el 11-dic: dato no verificado. Siguen vigentes las restricciones documentadas en la ficha base (incluido el antecedente de Colombia, cuyo regulador notificó a Worldcoin por presuntas violaciones de datos en 2024; Fuente: CoinDesk, 2024-08-22).

### Hechos de mercado, macro y regulación que afectaron a todo el sector

8. **IPC de EE. UU. (14-oct).** Una inflación subyacente más alta de lo esperado reavivó los temores de otra subida de la Fed y BTC cayó por debajo de US$82.000 (Fuente: The Block, 2026-10-14).
9. **Hackeo a Binance (29-oct), el mayor robo cripto registrado.** Se estiman ~US$6.300 millones robados. El FBI lo atribuyó al grupo norcoreano TraderTraitor; Corea del Norte lo niega. Según el informe de Binance, el ataque empezó con una entrevista de trabajo falsa y una herramienta de desarrollo manipulada, y los atacantes usaron herramientas internas de IA comprometidas para llegar a los sistemas de firma de billeteras (Fuente: The Block, 2026-11-03). Binance cubrió las pérdidas con US$6.340 millones de fondos propios. Más de US$2.700 millones fueron congelados por autoridades y empresas privadas, y el Departamento de Justicia (DOJ) obtuvo autorización judicial para incautar más de US$1.200 millones (Fuente: CoinDesk, 2026-11-12; The Block, 2026-11-12). Al 23-nov, los atacantes aún controlaban ~US$2.350 millones sin lavar y habían movido US$247 millones por mezcladores de bitcoin (Fuente: CoinDesk, 2026-11-23).
10. **Noviembre: peor mes de BTC desde junio de 2022.** CoinDesk estimó una caída cercana al 25%; The Block, ~22% (de ~US$77.850 a ~US$60.400); Decrypt, 25% (de US$77.557 a un mínimo de US$55.326) (Fuentes: CoinDesk, 2026-11-30; The Block, 2026-12-01; Decrypt, 2026-11-30). El mínimo del mes fue ~US$55.000 el 21-nov (Fuente: CoinDesk, 2026-11-30). BTC cayó junto con las acciones ligadas a la IA, contradiciendo la tesis de que se beneficiaría de una rotación fuera de ese sector (Fuente: CoinDesk, 2026-11-16).
11. **ETF de bitcoin: peor mes registrado.** Salidas netas de ~US$6.200 millones en noviembre (Fuente: The Block, 2026-12-01; CoinDesk, 2026-12-01); Decrypt cifró las salidas en ~US$5.780 millones (Fuente: Decrypt, 2026-11-30). Al 1-dic, las salidas sumaban nueve días seguidos (Fuente: CoinDesk, 2026-12-01).
12. **Rebote de inicio de diciembre.** BTC superó los US$61.000 el 1-dic, aún ~52% por debajo de su máximo histórico de ~US$126.000 de octubre de 2025 (Fuente: CoinDesk, 2026-12-01). El CEO de Coinbase dijo que BTC "probablemente" ya tocó fondo (Fuente: Decrypt, 2026-11-30). *Opinión de un tercero; los hechos posteriores la contradijeron.*
13. **Venta por la alerta poscuántica (3-dic).** La NSA instó a los sistemas de seguridad nacional de EE. UU. a acelerar la transición a criptografía poscuántica, citando hallazgos divulgados por empresas de IA de frontera junto con los riesgos de la computación cuántica. Las agencias aclararon que no hay una "amenaza inmediata y generalizada" y no mencionaron a bitcoin (Fuente: CoinDesk, 2026-12-03; Decrypt, 2026-12-03). BTC cayó ~15% y las liquidaciones superaron los US$2.000 millones (Fuente: The Block, 2026-12-03); tocó su precio realizado por primera vez desde 2023 y arrastró a las acciones de Strategy y Coinbase (Fuente: The Block, 2026-12-03). Amplificaron la venta la salida declarada de grandes tenedores y el movimiento de una billetera atribuida inicialmente a Satoshi, que luego Arkham reasignó a un minero temprano (Fuente: CoinDesk, 2026-12-03). Los desarrolladores de Bitcoin Core prometieron una corrección "inminente" (Fuente: CoinDesk, 2026-12-03). BTC cayó cerca de 30% en tres días desde el 2-dic, a su nivel más bajo desde inicios de 2024 (Fuente: The Block, 2026-12-09). En cierres de CMC: US$58.867,99 (2-dic) → US$52.760,89 (3-dic) → US$45.358,29 (4-dic) → US$43.018,33 (5-dic) (Fuente: CoinMarketCap, recuperado 2026-12-12). Un titular de CoinDesk del 8-dic mencionó que Anthropic restringió a su modelo Claude trabajar en la ruptura de criptografía; solo se verificó el titular, no el contenido (Fuente: CoinDesk, 2026-12-08).
14. **La Fed sube tasas (9-dic).** El FOMC votó 12-0 por subir 25 puntos básicos, hasta un rango de **4,00–4,25%**, pese a las presiones de Trump para bajarlas (Fuente: The Block, 2026-12-09; CoinDesk, 2026-12-09; Decrypt, 2026-12-09). El mercado ya asignaba ~95% de probabilidad a la subida (Fuente: CoinDesk, 2026-12-09). Lo que más pesó fue la guía: según un estratega citado por The Block, todos los miembros menos uno proyectan **dos o tres subidas más en 2027** (Fuente: The Block, 2026-12-09). Tras el anuncio, BTC cayó ~3% hasta ~US$49.400 y ETH hasta ~US$1.470 (Fuente: CoinDesk, 2026-12-09). *Deducción del analista:* como el rango era 3,75–4,00% tras la subida de septiembre (ficha anterior), la Fed no movió tasas en su reunión de octubre/noviembre.
15. **10–11-dic: dólar fuerte y venta en tecnológicas.** El índice dólar (DXY) subió a 105,36, su nivel más alto desde marzo de 2025, y BTC bajó a ~US$47.700 (Fuente: CoinDesk, 2026-12-10). Las acciones de EE. UU. cayeron cerca de 3% el 10-dic (Fuente: CoinDesk, 2026-12-10). El 11-dic, BTC cotizaba ~33% por debajo de su media móvil de 200 días (Fuente: CoinDesk, 2026-12-11), con -8,57% en 7 días y -36,68% en 30 días (Fuente: CoinMarketCap, CMC AI, 2026-12-11).

## Contexto geopolítico y macroeconómico

**Hechos:**

- **Política monetaria de EE. UU.:** la Fed subió al rango de 4,00–4,25% el 9-dic y proyecta más subidas en 2027 (Fuente: The Block, 2026-12-09). Con un dólar en máximos desde marzo de 2025 (DXY 105,36; Fuente: CoinDesk, 2026-12-10), el costo de oportunidad de mantener activos sin rendimiento como los criptoactivos sigue subiendo. Además, la tensión pública entre Trump y la Fed añade incertidumbre institucional.
- **Geopolítica y ciberseguridad de Estado:** el hackeo a Binance, atribuido por el FBI a Corea del Norte, es el mayor robo cripto registrado (Fuente: The Block, 2026-11-03). La respuesta de EE. UU. (incautación de más de US$1.200 millones autorizada judicialmente) muestra que el cripto ya es un frente de sanciones y seguridad nacional (Fuente: CoinDesk, 2026-11-12). La alerta de la NSA sobre criptografía poscuántica (3-dic) es otra decisión de seguridad nacional que movió el mercado sin mencionarlo directamente (Fuente: CoinDesk, 2026-12-03).
- **IA y mercados:** BTC cayó junto con las acciones de IA en noviembre y diciembre (Fuente: CoinDesk, 2026-11-16; CoinDesk, 2026-12-11). Para WLD esto pesa doble: su narrativa depende de la IA ("prueba de humanidad" frente a bots y agentes).
- **Petróleo e Irán:** tras la pausa anunciada por Trump antes de las elecciones de medio mandato del 3-nov (ficha anterior), no se recuperó información verificada sobre el conflicto, el precio del Brent ni el resultado de esas elecciones en las fuentes de confianza consultadas: dato no verificado.
- **Regulación en EE. UU. (SEC / CFTC):** el periodo de comentarios de 60 días de las propuestas CTX/CAM de la CFTC (5-oct) habría vencido hacia el 4-dic (deducción del analista); su estado posterior es un dato no verificado. No se verificaron novedades de la SEC sobre GWLD ni sobre la Ley CLARITY en el periodo.
- **Asia:** los ETF locales de BTC/ETH de Tailandia entraron en vigor el 16-oct (Fuente: The Block, 2026-10-09). El hackeo a Binance (exchange con fuerte presencia en Asia) y su atribución a Corea del Norte elevan el riesgo regulatorio regional. No se verificaron cambios regulatorios nuevos en China, Hong Kong, Japón, Singapur ni Corea del Sur: dato no verificado.
- **Unión Europea (MiCA):** no se encontraron novedades en el periodo. Sigue vigente lo documentado: el periodo transitorio de MiCA terminó el 1-jul-2026 (Fuente: ESMA, declaración pública de junio de 2026).
- **Adopción estatal y CBDCs:** no se encontraron anuncios nuevos de reservas soberanas, curso legal o CBDC en las fuentes de confianza: dato no verificado.

**Opinión del analista (no es un dato verificado):** el periodo confirma que WLD se mueve sobre todo como **beta apalancada del mercado cripto**, no por sus propios fundamentales. El anuncio de World ID para bancos y la cifra de 18 millones de usuarios verificados no evitaron una caída del 59%. La combinación de tres choques —seguridad (Binance, alerta poscuántica), liquidez (salidas récord de ETF) y política monetaria (Fed restrictiva, dólar fuerte)— golpeó con más fuerza a los tokens de menor liquidez. El desplome del volumen de WLD (-82%) sugiere un mercado sin compradores más que una venta masiva sostenida. Para el lector colombiano: un dólar global fuerte suele presionar al peso colombiano, lo que puede amortiguar parcialmente en pesos las pérdidas en dólares; el efecto neto no se cuantifica aquí (dato no verificado).

## Escenarios

*Estas proyecciones son opinión del analista y un ejercicio de escenarios, no datos verificados ni asesoría financiera. Reemplazan los escenarios de la ficha del 9-oct, cuyo escenario bajista (pérdida de US$0,45 y caída hacia US$0,30) se cumplió y fue superado.*

- **Alcista:** el IPC de diciembre sale moderado, la Fed suaviza su guía para 2027, se estabilizan los flujos de los ETF y avanza una solución técnica creíble al riesgo cuántico en Bitcoin y Ethereum. WLD podría rebotar hacia US$0,27–0,30 (nivel de mediados de noviembre). Un listado de GWLD o un cliente bancario nombrado para World ID serían catalizadores adicionales.
- **Base:** consolidación en ~US$0,17–0,25, cerca del nuevo mínimo histórico, con baja liquidez y alta sensibilidad a BTC, al dólar y a las acciones de IA.
- **Bajista:** nuevas ventas por temores poscuánticos, más subidas de la Fed o ventas de los fondos robados a Binance. WLD perdería el ATL de US$0,1761 y entraría en "descubrimiento de precio a la baja" (sin soportes históricos), con un escenario extremo hacia ~US$0,12–0,15.

## Riesgos

*Riesgos identificados para fines educativos; no constituyen recomendación. Siguen vigentes los riesgos de la ficha base y de las actualizaciones anteriores: datos biométricos, dilución, concentración de la gobernanza (los 100 mayores monederos controlan ~90% del circulante según el S-1 de Grayscale), baja liquidez relativa y riesgo narrativo.*

1. **Beta alta:** en dos meses WLD cayó -59%, frente a -43% de BTC y -42% de ETH (cálculos del analista con fuentes citadas).
2. **Liquidez:** el volumen 24h cayó a US$35 millones, -82% frente al 9-oct (Fuente: CoinDesk, 2026-12-11). En un libro de órdenes delgado, una venta grande mueve mucho el precio.
3. **Grandes tenedores y fondos robados:** depósitos de 56,15 millones de WLD en exchanges y ventas desde billeteras ligadas al hackeo a Binance (Fuente: CoinMarketCap, Top Stories, 2026-11). Los atacantes aún controlaban ~US$2.350 millones sin lavar al 23-nov (Fuente: CoinDesk, 2026-11-23).
4. **Riesgo criptográfico/poscuántico:** la alerta de la NSA mostró que un tema técnico puede provocar ventas de doble dígito en un día (Fuente: The Block, 2026-12-03). WLD depende de Ethereum/World Chain y de criptografía de curva elíptica.
5. **Fed y dólar:** subida a 4,00–4,25% y guía de 2–3 subidas más en 2027 (Fuente: The Block, 2026-12-09); DXY en máximos desde marzo de 2025 (Fuente: CoinDesk, 2026-12-10).
6. **Correlación con la IA:** las caídas de las acciones de IA arrastraron al mercado cripto (Fuente: CoinDesk, 2026-11-16), y WLD es un token de narrativa IA.
7. **Calidad de los datos:** esta actualización no pudo verificar el precio de WLD a fin de noviembre ni varios precios del top 10 al 11-dic; algunas variaciones mezclan plataformas.

## Fuentes consultadas

- **CoinDesk:**
  - Páginas de precio de WLD (2026-11-03; 2026-12-11, 9:10 a. m. EST), https://www.coindesk.com/price/wld y https://www.coindesk.com/price/worldcoin ; página de precio de BTC (2026-12-11, 1:04 p. m. EST), https://www.coindesk.com/price/bitcoin ; listado de top criptomonedas, https://www.coindesk.com/price
  - "Bitcoin (BTC) price trades at 33% below trend, and other assets are faring worse: Crypto Daily" (2026-12-11), https://www.coindesk.com/daybook-us/2026/12/11/bitcoin-trades-at-33-below-its-long-term-trend-other-assets-are-faring-worse
  - "Live updates: Bitcoin remains under pressure as interest rate and cryptography fears grow" (2026-12-11), https://www.coindesk.com/markets/2026/12/11/live-news-oil-slides-4-as-bitcoin-trades-around-usd48-000
  - "Live updates: Bitcoin adds to losses as U.S. stocks plunge nearly 3%" (2026-12-10), https://www.coindesk.com/business/2026/12/10/live-updates-bitcoin-slips-under-usd48-000-as-traders-brace-for-cpi-after-fed-hike
  - "Live updates: Bitcoin slips to $50,000 after Fed hikes, points to further rate increases" (2026-12-09), https://www.coindesk.com/tech/2026/12/09/live-updates-bitcoin-challenges-usd50-000-ahead-of-fed-rate-hike
  - "Crypto markets brace for Fed's 2027 outlook with 25 bps rate hike priced in" (2026-12-09), https://www.coindesk.com/markets/2026/12/09/with-u-s-rate-increase-priced-in-crypto-markets-brace-for-fed-s-2027-outlook
  - "Live updates: Bitcoin rises from lows as Anthropic bans Claude from working on cryptography break" (2026-12-08), https://www.coindesk.com/tech/2026/12/08/live-updates-bitcoin-holding-near-usd47-000-as-quantum-upgrade-proposal-gets-debated
  - "Bitcoin (BTC) price crashes as U.S. urges faster adoption of quantum-resistant encryption" (2026-12-03), https://www.coindesk.com/markets/2026/12/03/u-s-government-urges-faster-move-to-quantum-resistant-encryption-bitcoin-crashes-to-usd52-000 ; "Bitcoin slid on a cryptography warning that never said which systems were at risk" (2026-12-03), https://www.coindesk.com/business/2026/12/03/bitcoin-slid-on-a-cryptography-warning-that-never-said-which-systems-were-at-risk ; "Live updates: Bitcoin pulls off worst levels as Bitcoin Core developers promise imminent quantum fix" (2026-12-03), https://www.coindesk.com/markets/2026/12/03/live-updates-bitcoin-nosedives-below-usd53-000-as-quantum-fears-grip-crypto
  - "Bitcoin (BTC) price tops $61,000 as leverage returns and put options unwind" (2026-12-01), https://www.coindesk.com/markets/2026/12/01/bitcoin-bounces-above-usd61-000-after-worst-month-since-2022-as-etf-outflows-hit-ninth-day
  - "Live updates: Bitcoin closes out November near the lows, losing nearly 25%" (2026-11-30), https://www.coindesk.com/tech/2026/11/30/live-news-tech-futures-rise-premarket-as-bitcoin-holds-near-usd59-000
  - "Binance hackers route $247 million through bitcoin mixers while $2.35 billion sits unlaundered" (2026-11-23), https://www.coindesk.com/business/2026/11/23/binance-hackers-push-usd247-million-through-transactions-designed-to-cloud-the-source
  - "Bitcoin was supposed to gain as AI faltered, but it crashed. Here's why." (2026-11-16), https://www.coindesk.com/daybook-us/2026/11/16/bitcoin-was-supposed-to-gain-as-ai-faltered-but-it-crashed-here-s-why
  - "DOJ gets court approval to seize $1.2 billion tied to North Korea's Binance hack" (2026-11-12), https://www.coindesk.com/policy/2026/11/12/north-korea-s-binance-hack-faces-u-s-crackdown-as-doj-targets-usd1-2-billion-in-stolen-crypto
  - "Sam Altman's Worldcoin Violated Data Policies, Colombia Regulator Says" (2024-08-22), https://www.coindesk.com/policy/2024/08/22/colombias-regulator-notifies-worldcoin-of-alleged-data-violation
- **CoinMarketCap:**
  - Historical Snapshot 2026-12-04, https://coinmarketcap.com/historical/20261204/ ; Historical Snapshot 2026-11-01, https://coinmarketcap.com/historical/20261101/
  - Tablas históricas de BTC, ETH, BNB, SOL, HYPE y USDT: https://coinmarketcap.com/currencies/bitcoin/historical-data/ ; https://coinmarketcap.com/currencies/ethereum/historical-data/ ; https://coinmarketcap.com/currencies/bnb/historical-data/ ; https://coinmarketcap.com/currencies/solana/historical-data/ ; https://coinmarketcap.com/currencies/hyperliquid/historical-data/ ; https://coinmarketcap.com/currencies/tether/historical-data/
  - Conversor WLD-USDT (1 y 2-nov), https://coinmarketcap.com/currencies/worldcoin-org/wld/usdt/ ; conversor BTC-USD (11-dic, 10:16 UTC), https://coinmarketcap.com/converter/bitcoin/usd/
  - Ficha de WLD (ATL del 5-dic, puesto #58, sin fecha exacta), https://coinmarketcap.com/currencies/worldcoin-org/ ; CMC AI WLD (análisis de precio, predicción, últimas novedades), https://coinmarketcap.com/cmc-ai/worldcoin-org/price-analysis/ , https://coinmarketcap.com/cmc-ai/worldcoin-org/price-prediction/ , https://coinmarketcap.com/cmc-ai/worldcoin-org/latest-updates/
  - Top Stories "Worldcoin (WLD) Down 4.5% Amid Binance Hack, Whale Deposits", https://coinmarketcap.com/top-stories/6aec9bb5186e1f6fb5c9ea79/ ; BNB (9-dic), https://coinmarketcap.com/top-stories/6b196da4f7a119555a2ba79f/ ; CMC AI BTC, https://coinmarketcap.com/cmc-ai/bitcoin/price-prediction/ ; CMC AI ETH, https://coinmarketcap.com/cmc-ai/ethereum/latest-updates/ ; portada https://coinmarketcap.com/
  - (Todo recuperado por búsqueda web el 2026-12-12.)
- **CoinGecko:** tablas históricas (cierre diario UTC) de BNB, SOL y HYPE, https://www.coingecko.com/en/coins/bnb/historical_data ; https://www.coingecko.com/en/coins/solana/historical_data ; https://www.coingecko.com/en/coins/hyperliquid/historical_data (recuperado 2026-12-12)
- **The Block:** "Binance says hackers used fake job interview, internal AI tool in $6.3 billion breach" (2026-11-03), https://www.theblock.co/news/business/2026-11-03-binance-hack-incident-report-north-korea-fake-job-interview-ai-tool-432406 ; "DOJ moves to seize $1.2 billion from Binance hack..." (2026-11-12), https://www.theblock.co/news/business/2026-11-12-doj-seize-1-2-billion-binance-hack-north-korea-facestealer-439065 ; "Spot bitcoin ETFs report worst month on record with $6.2 billion in November outflows" (2026-12-01), https://www.theblock.co/news/markets/2026-12-01-spot-bitcoin-etfs-report-worst-month-on-record-november-447656 ; "Bitcoin flirts with $60,000 after worst month since June 2022" (2026-12-01), https://www.theblock.co/news/markets/2026-12-01-bitcoin-flirts-with-60000-after-worst-month-since-june-2022-448213 ; "Bitcoin plunges 15% amid renewed cryptography warnings as liquidations top $2 billion" (2026-12-03), https://www.theblock.co/news/markets/2026-12-03-bitcoin-plunges-15-amid-renewed-cryptography-warnings-as-liquidations-top-2-billion-449627 ; "Strategy, Coinbase shares plunge as bitcoin hits realized price for first time since 2023" (2026-12-03), https://www.theblock.co/news/markets/2026-12-03-strategy-coinbase-shares-plunge-bitcoin-hits-realized-price-first-time-since-2023-449656 ; "Crypto's Quantum Selloff" (2026-12-09), https://www.theblock.co/newsletters/data-and-insights/2026-12-09-cryptos-quantum-selloff-452615 ; "Bitcoin, ether walk back gains as Fed raises rates despite Trump demands for cuts" (2026-12-09), https://www.theblock.co/news/markets/2026-12-09-bitcoin-ether-walk-back-gains-fed-raises-rates-despite-trump-demands-cuts-452807 ; "Bitcoin falls below $82,000 as hotter core CPI revives Fed hike concerns" (2026-10-14), https://www.theblock.co/news/markets/2026-10-14-bitcoin-falls-below-82000-core-inflation-fed-rate-hike-418582 ; "World launches World ID suite for banks..." (2026-10-18), https://www.theblock.co/news/ecosystems/2026-10-18-world-launches-world-id-suite-banks-418869
- **Decrypt:** "Bitcoin Heads for Worst Month Since June 2022 as Price Crashes 25% in November" (2026-11), https://decrypt.co/384267 ; "Coinbase CEO Says Bitcoin Has 'Probably' Bottomed..." (2026-11), https://decrypt.co/384242 ; "Bitcoin Plunges Double Digits as Big Tech Urges Switch to Post-Quantum Cryptography" (2026-12), https://decrypt.co/384455 ; "Morning Minute: The Fed Hikes, Provides Forward Guidance" (2026-12), https://decrypt.co/384934 ; "Sam Altman's World Takes Proof-of-Human IDs to Banks..." (2026-10), https://decrypt.co/381288
- **SEC / EDGAR:** Grayscale Worldcoin ETF, Formulario S-1 (2026-07-20), https://www.sec.gov/Archives/edgar/data/2145351/000119312526308957/ck0002145351-20260720.htm
- **ESMA:** declaración pública sobre el fin del periodo transitorio de MiCA (2026-06), https://www.esma.europa.eu
- **Fichas previas del repositorio:** `2026-10-09-wld-actualizacion.md` (precios base del 9-oct) y anteriores.

**Limitación metodológica declarada:**

- No se pudo abrir directamente ninguna página de CoinMarketCap, CoinDesk ni CoinGecko (fallo de resolución DNS). Todas las cifras provienen de fragmentos indexados por el buscador web y recuperados el 2026-12-12; algunas fueron resumidas por el propio buscador y no se pudieron contrastar con la página completa.
- El presupuesto de búsquedas web de la sesión se agotó antes de verificar: el precio de WLD al 30-nov, los precios al 11-dic de BNB, XRP, TRX y ZEC, y un ranking de CMC con fecha exacta del 10 u 11-dic. Esos campos quedan como "dato no verificado".
- El cierre de BTC del 30-nov (~US$59.536) proviene de un resumen del buscador que lo presentó como aproximado.
- Las fechas de las cifras "en vivo" (portada de CMC, listado de CoinDesk, ficha de WLD en CMC) no se pudieron confirmar; se usan solo como referencia de ranking y se identifican como "sin fecha exacta".
- No se usaron fuentes fuera de la lista de confianza: Fortune, Yahoo Finance, Coinglass, CryptoSlate, MetaMask, Bybit, Kraken y KuCoin aparecieron en las búsquedas, pero no se utilizaron.

*Este documento es un análisis educativo y no constituye asesoría financiera profesional.*
