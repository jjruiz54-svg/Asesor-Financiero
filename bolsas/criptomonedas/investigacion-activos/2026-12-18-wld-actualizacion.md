# WLD — Worldcoin (Actualización 2026-12-18)

- **Bolsa / mercado:** Mercado global de criptomonedas (activo digital, red propia World Chain / Ethereum L2). No cotiza en ninguna bolsa tradicional de las cubiertas por este repositorio.
- **Fecha de análisis:** 2026-12-19 (sábado)
- **Fecha de corte de datos:** viernes 2026-12-18. Las cifras provienen de fragmentos de CoinMarketCap, CoinDesk, The Block y Decrypt **recuperados por búsqueda web el 2026-12-19**. Igual que en las fichas anteriores, el acceso directo a coinmarketcap.com falló desde el entorno (error de resolución DNS `ENOTFOUND`), así que no se pudo abrir ninguna página para confirmar la hora exacta de cada dato (ver "Limitación metodológica"). Convenciones de cada plataforma:
  - **CoinMarketCap (CMC):** los "cierres" son cierres diarios en horario UTC.
  - **CoinDesk:** cotizaciones con hora del Este de EE. UU. (ET; en diciembre, EST = UTC−5).
- **Analista / agente:** Sub-agente `criptomonedas` (Claude Code)
- **Documentos relacionados:** `2026-07-17-wld-analisis.md` (ficha base completa) y las actualizaciones posteriores. La **base de comparación** de este documento es `2026-12-12-wld-actualizacion.md` (precios del 10 y 11-dic). Esta actualización es puntual y no reemplaza la ficha base.

## Nota de cobertura obligatoria (regla del repositorio)

**WLD no forma parte del top 10 por capitalización de mercado a la fecha de corte; se incluye de forma obligatoria por directriz del repositorio**, como posición 11. En la cotización de CoinDesk más próxima al corte (19-dic, 12:38 a. m. EST, es decir, 38 minutos después de terminar el viernes 18 en hora del Este) ocupaba el puesto **#60** (Fuente: CoinDesk, 2026-12-19). La ficha de CoinMarketCap recuperada el 19-dic lo ubicaba en el **#54** (Fuente: CoinMarketCap, recuperado 2026-12-19; hora exacta no verificada). En ambos casos, WLD subió puestos frente a la ficha anterior (#64 en CoinDesk y #58 en CMC), pero sigue muy lejos del top 10.

*Glosario rápido (términos nuevos o poco frecuentes en esta serie de fichas):*
- **Capitalización de mercado:** precio × unidades en circulación.
- **Stablecoin:** token diseñado para mantener un valor estable, normalmente 1 dólar (por ejemplo, USDT o USDC).
- **Liquidación:** cierre forzoso de una posición apalancada cuando el operador ya no cubre las pérdidas con su garantía.
- **Índice de miedo y codicia (Fear & Greed):** indicador de sentimiento de 0 a 100; valores de un dígito indican "miedo extremo".
- **Venta por pérdidas fiscales (tax-loss harvesting):** vender activos en pérdida antes de fin de año para compensar impuestos sobre ganancias.

### Ranking top 10 a la fecha de corte y variación desde la ficha anterior

**Composición y cambios:** no se pudo recuperar una instantánea histórica de CMC con fecha exacta del 18-dic. Lo que sí se verificó con fecha:

- **¿USDT superó a ETH en el #2? Sí, pero de forma temporal.** Según CoinDesk, el 16-dic la capitalización de USDT (~US$172.000 millones) superaba a la de ETH (~US$167.000 millones), con BTC muy por delante (~US$890.000 millones) (Fuente: CoinDesk, 2026-12-16). CoinMarketCap registró que USDT cerró por encima de ETH los días **5, 14 y 15 de diciembre**, y que ETH volvió a cerrar por delante del 6 al 13-dic (Fuente: CoinMarketCap Academy, 2026-12-16). A las 20:22 UTC del 16-dic, USDT valía US$171.500 millones, ~US$6.000 millones más que ETH (US$165.500 millones) (Fuente: CoinMarketCap Academy, 2026-12-16).
- **ETH recuperó el #2 el 17-dic:** subió ~11–12% en 24 horas y su capitalización llegó a ~US$179.400 millones, por encima de los US$171.500 millones de USDT (Fuente: CoinMarketCap Academy, 2026-12-17). CMC calcula que, con el suministro actual de USDT, ETH debe mantenerse por encima de **~US$1.400–1.402** para conservar el segundo puesto (Fuente: CoinMarketCap Academy, 2026-12-17).
- **Puesto #2 al 18-dic:** el cierre de ETH del 18-dic (US$1.514,79, CMC) supera en ~8% ese umbral, por lo que **ETH seguiría #2 y USDT #3 al cierre del 18-dic** (deducción del analista a partir de datos citados; no se recuperó un ranking fechado del 18-dic).
- **Puestos 4 a 8:** sin cambios verificados respecto a la ficha anterior (USDC, BNB, XRP, SOL, TRX). Con fecha exacta del 18-dic: **dato no verificado**.
- **Puestos 9 y 10:** fichas de CMC sin fecha exacta muestran a Hyperliquid (HYPE) en el #9 (capitalización ~US$16.530 millones) y a Zcash (ZEC) en el #10 (~US$11.300 millones) (Fuente: CoinMarketCap, recuperado 2026-12-19). El listado de CoinDesk (sin fecha exacta, ~10-11-dic) ponía a ZEC en el #11 (Fuente: CoinDesk, recuperado 2026-12-19). **El puesto #10 al 18-dic es un dato no verificado.** Este repositorio usa CoinMarketCap como referencia de ranking.

**Base de comparación:** los precios de la ficha del 12-dic (BTC 46.978, CoinDesk, 11-dic 1:04 p. m. EST; ETH 1.448,06, SOL 57,88 y HYPE 60,22, cierres UTC de CMC del 10-dic; BNB 464,85, CMC 9-dic; XRP 0,7342, CMC 4-dic; WLD 0,20, CoinDesk, 11-dic 9:10 a. m. EST). Variación = (precio final / precio base) − 1, calculada por el analista. Se usa **la misma plataforma en ambas fechas** en todas las filas.

| Puesto (CMC) | Activo | Precio al corte (USD) | Cap. (USD) | Precio base (USD) | Var. | Fuente / fecha / hora |
|---|---|---|---|---|---|---|
| 1 | Bitcoin (BTC) | **44.230** (18-dic, 9:29 a. m. EST) | ~890.000 millones (CoinDesk, 16-dic) | 46.978 (CoinDesk, 11-dic) | **-5,8%** (CoinDesk vs. CoinDesk) | CoinDesk, 2026-12-18 |
| 2 | Ethereum (ETH) | **1.514,79** (cierre UTC 18-dic) | ~179.400 millones (CMC, 17-dic) | 1.448,06 (cierre UTC 10-dic) | **+4,6%** (CMC vs. CMC) | CoinMarketCap, 2026-12-18 |
| 3 | Tether (USDT) | ~1,00 | ~171.500 millones (CMC, 16-dic, 20:22 UTC) | ~1,00 | Stablecoin; sin variación relevante | CoinMarketCap Academy, 2026-12-16 |
| 4 | USD Coin (USDC) | ~1,00 (dato no verificado al 18-dic) | dato no verificado | ~1,00 | Stablecoin | — |
| 5 | BNB | **442,88** (cierre UTC 18-dic) | dato no verificado | 464,85 (CMC, 9-dic) | **-4,7%** (CMC vs. CMC; base del 9-dic) | CoinMarketCap, 2026-12-18 |
| 6 | XRP | **0,77** (cierre UTC 18-dic, redondeado) | dato no verificado | 0,7342 (CMC, 4-dic) | **+4,9%** (CMC vs. CMC; base del 4-dic; solo indicativo) | CoinMarketCap, 2026-12-18 |
| 7 | Solana (SOL) | **57,69** (cierre UTC 18-dic) | dato no verificado | 57,88 (cierre UTC 10-dic) | **-0,3%** (CMC vs. CMC) | CoinMarketCap, 2026-12-18 |
| 8 | TRON (TRX) | dato no verificado | dato no verificado | dato no verificado | No calculable | — |
| 9 | Hyperliquid (HYPE) | **66,37** (cierre UTC 18-dic) | ~16.530 millones (CMC, sin fecha exacta) | 60,22 (cierre UTC 10-dic) | **+10,2%** (CMC vs. CMC) | CoinMarketCap, 2026-12-18 |
| 10 (no verificado) | Zcash (ZEC) | dato no verificado | ~11.300 millones (CMC, sin fecha exacta) | dato no verificado | No calculable | CoinMarketCap, recuperado 2026-12-19 |
| **11 (obligatorio)** | **Worldcoin (WLD)**, #60 en CoinDesk / #54 en CMC | **0,26** (19-dic, 12:38 a. m. EST) | **1.010 millones** (CoinDesk) | **0,20** (CoinDesk, 11-dic, 9:10 a. m. EST) | **+30,0%** (CoinDesk vs. CoinDesk) | **CoinDesk, 2026-12-19** |

**Notas sobre la tabla:**

- **WLD:** no se recuperó una cotización de CoinDesk con hora del 18-dic; se usa la más próxima al corte (00:38 EST del 19-dic). Ambos precios de CoinDesk vienen redondeados a dos decimales: con el redondeo, la subida real está entre **+24,4% y +35,9%** (cálculo del analista). Referencia en otra plataforma: CMC mostraba US$0,2562 el 19-dic, **+23,2%** frente a los US$0,208 de CMC del 10-dic (Fuente: CoinMarketCap, recuperado 2026-12-19; CoinMarketCap, CMC AI, 2026-12-10).
- **BTC:** comparación homogénea (CoinDesk vs. CoinDesk), pero con horas distintas (mañana del 18-dic frente a mediodía del 11-dic). Otras cotizaciones del 18-dic: US$45.247 (-1,8% en 24h) (Fuente: CoinMarketCap Academy, 2026-12-18) y ~US$45.132 con rango 24h de US$43.849–46.436 (Fuente: Decrypt, 2026-12-18). BTC osciló entre ~US$44.000 y ~US$46.000 durante el día.
- **ETH:** hay cifras de CMC que no cuadran entre sí. Además del cierre de US$1.514,79, CMC publicó una cotización de US$1.450,30 a la 1:03 UTC del 18-dic (con cierre del 17-dic de US$1.435,24) y CMC Academy situó a ETH "cerca de US$1.488" el 18-dic (Fuente: CoinMarketCap, 2026-12-18). Se usa el cierre por ser el único etiquetado como cierre diario; la variación de +4,6% debe leerse con cautela (rango plausible con las cifras de CMC del 18-dic: +0,2% a +4,6%).
- **BNB y XRP:** las bases son las únicas cotizaciones de CMC disponibles en la ficha anterior (9-dic y 4-dic), no del 10/11-dic. XRP viene redondeado: con el redondeo, la variación está entre +4,2% y +5,6%.
- **Datos que faltan:** TRX y ZEC sin precio verificado; capitalizaciones al 18-dic de USDC, BNB, XRP y SOL; capitalización total del mercado y dominancia de BTC: dato no verificado.

## Resumen ejecutivo

En la semana del 11 al 18 de diciembre de 2026, WLD **rebotó con fuerza** desde cerca de su mínimo histórico: pasó de US$0,20 a US$0,26 en CoinDesk (**+30,0%**, misma fuente) y su capitalización superó de nuevo los US$1.000 millones (Fuente: CoinDesk, 2026-12-11; CoinDesk, 2026-12-19). El rebote se produjo **a contracorriente de bitcoin**, que cayó -5,8% (de US$46.978 a US$44.230) en una semana de dólar fuerte, ventas de fin de año y el miedo extremo más prolongado registrado por el índice de CMC (16 días seguidos en un dígito) (Fuente: CoinMarketCap Academy, 2026-12-18). El dato de la semana en el top 10 es que **USDT superó a ETH en el #2** (14 a 16-dic), aunque ETH lo recuperó el 17-dic. En el frente macro, el Banco de Japón subió su tasa a 1,5%, la más alta desde 1995 (Fuente: CoinDesk, 2026-12-18). No se identificó en las fuentes de confianza una noticia específica de World que explique el rebote de WLD: la causa queda como dato no verificado.

## Datos clave

- **Puesto en el ranking:** **#60** según CoinDesk (19-dic, 12:38 a. m. EST) (Fuente: CoinDesk, 2026-12-19); **#54** según CoinMarketCap (Fuente: CoinMarketCap, recuperado 2026-12-19). Fuera del top 10; se incluye como **posición 11 obligatoria**. Fecha de corte del ranking: 2026-12-18 (ranking del top 10 sin instantánea fechada de ese día; ver tabla).
- **Precio (spot):** US$0,26 (Fuente: CoinDesk, 2026-12-19, 12:38 a. m. EST). US$0,2562 en CMC, con rango 24h de US$0,219–0,2557 (Fuente: CoinMarketCap, recuperado 2026-12-19). No se recuperó un cierre diario UTC del 18-dic: dato no verificado.
- **Capitalización de mercado:** US$1.010 millones (Fuente: CoinDesk, 2026-12-19), **+30,2%** frente a los US$775,49 millones del 11-dic (Fuente: CoinDesk, 2026-12-11; cálculo del analista). CMC: US$983,17 millones (Fuente: CoinMarketCap, recuperado 2026-12-19).
- **Volumen 24h:** US$105,52 millones en CoinDesk, **~3 veces** (+200,9%) los US$35,07 millones del 11-dic (Fuente: CoinDesk, 2026-12-19; CoinDesk, 2026-12-11; cálculo del analista). CMC registra US$229,60 millones (Fuente: CoinMarketCap, recuperado 2026-12-19); la diferencia se debe a los exchanges que cada plataforma incluye.
- **Suministro circulante:** ~3.830 millones de WLD, frente a un suministro total inicial de 10.000 millones (Fuente: CoinMarketCap, recuperado 2026-12-19).
- **Mínimo y máximo históricos:** ATL de US$0,1761 el 5-dic-2026 (Fuente: CoinMarketCap, recuperado 2026-12-12); ATH de US$11,82 el 10-mar-2024 (Fuente: CoinMarketCap, recuperado 2026-12-19). A US$0,2562 (CMC), WLD está **+45,5% por encima del ATL** y ~97,8% por debajo del ATH (cálculo del analista).
- **Frente al 9-oct:** US$0,26 sigue siendo un **-46,9%** frente a los US$0,49 del 9-oct (CoinDesk vs. CoinDesk; cálculo del analista). El rebote recupera solo una parte de la caída.
- **Dividendos / múltiplos:** no aplican. WLD es un token y no reparte dividendos ni tiene utilidades por acción.

## Recorrido de WLD del 9 de octubre al 18 de diciembre de 2026

| Hito | Fecha | Precio WLD (USD) | Fuente | Variación (cálculo del analista) |
|---|---|---|---|---|
| Base de dos meses | 2026-10-09, 5:14 a. m. ET | 0,49 | CoinDesk, 2026-10-09 | — |
| Fin de octubre | 00:00 UTC del 1-nov | 0,3923 (USDT) | CoinMarketCap, 2026-11-01 | — |
| Inicio de noviembre | 2026-11-03 | 0,37 | CoinDesk, 2026-11-03 | -24,5% vs. 9-oct |
| Mitad de noviembre | 2026-11-16 | 0,269 | CoinMarketCap, CMC AI, 2026-11-16 | — |
| Mínimo histórico | 2026-12-05 | 0,1761 | CoinMarketCap, recuperado 2026-12-12 | — |
| Referencia CMC | 2026-12-10 | 0,208 | CoinMarketCap, CMC AI, 2026-12-10 | — |
| Base semanal (ficha anterior) | 2026-12-11, 9:10 a. m. EST | 0,20 | CoinDesk, 2026-12-11 | -59,2% vs. 9-oct |
| **Corte** | 2026-12-19, 12:38 a. m. EST (≈ fin del 18-dic en ET) | **0,26** | CoinDesk, 2026-12-19 | **+30,0% vs. 11-dic; -46,9% vs. 9-oct** |
| Referencia CMC | 2026-12-19 (hora no verificada) | 0,2562 | CoinMarketCap, recuperado 2026-12-19 | +23,2% vs. 10-dic (CMC vs. CMC) |

**Lectura:** WLD rompe la secuencia de caídas de las fichas anteriores. Es el mejor desempeño semanal del grupo analizado (WLD +30,0%; HYPE +10,2%; XRP +4,9%; ETH +4,6%; SOL -0,3%; BNB -4,7%; BTC -5,8%, con las advertencias de la tabla). El volumen se triplicó, así que el rebote vino con más participación y no fue un movimiento en un mercado vacío. Un rebote de +30% desde cerca del mínimo histórico no cambia por sí solo la tendencia de fondo: WLD sigue un 47% por debajo de su nivel de hace dos meses.

## Comportamiento histórico (resumen)

WLD se lanzó el 24 de julio de 2023, así que su **historial disponible empieza en esa fecha y es inferior a la ventana mínima de 5 años**. El detalle está en la ficha base `2026-07-17-wld-analisis.md`.

Recorrido en las fichas del repositorio:
- **CoinMarketCap:** US$0,378 (30-ago) → US$0,432 (25-sep) → US$0,568 (02-oct) → US$0,392 (01-nov) → US$0,269 (16-nov) → US$0,1761 (05-dic, ATL) → US$0,208 (10-dic) → US$0,2562 (19-dic).
- **CoinDesk:** US$0,41 (24-sep) → US$0,5463 (02-oct) → US$0,49 (09-oct) → US$0,37 (03-nov) → US$0,20 (11-dic) → US$0,26 (19-dic, 12:38 a. m. EST).

## Eventos relevantes del 12 al 18 de diciembre de 2026

### Hechos específicos de WLD / World

1. **Rebote de precio y volumen:** +30,0% en CoinDesk y volumen 24h triplicado (Fuente: CoinDesk, 2026-12-19). En las fuentes de confianza consultadas **no se encontró un anuncio de World fechado en la semana** que explique el movimiento: causa no verificada.
2. **Después del corte (19-dic, solo como referencia):** CoinDesk informó que tokens pequeños como WLD subieron entre 7% y 10% durante un rally general del mercado el 19-dic, en el que BTC superó los US$47.000 y se liquidaron US$313 millones en posiciones cortas de BTC y ETH (Fuente: CoinDesk, 2026-12-19). No se sabe si la cotización de US$0,26 de las 12:38 a. m. EST ya incluye parte de ese movimiento.
3. **ETF de Grayscale sobre WLD (GWLD):** sin evidencia de aprobación ni lanzamiento en el periodo. El último documento verificado sigue siendo el S-1 del 20-jul-2026 (Fuente: SEC EDGAR, 2026-07-20). Estado actual: dato no verificado.
4. **Tesorería corporativa:** una nota de CMC menciona que la empresa Eightco declaró ~302 millones de WLD en tesorería, pero la fecha de esa nota no se pudo verificar (Fuente: CoinMarketCap, Top Stories, fecha no verificada). No se atribuye al rebote de esta semana.
5. **Frente regulatorio biométrico:** no se encontraron nuevas sanciones ni prohibiciones contra World en el periodo: dato no verificado.

### Hechos de mercado, macro y regulación que afectaron a todo el sector

6. **14-dic: BTC rompe una racha de nueve semanas a la baja**, pero vuelve a caer por debajo de US$47.000 cuando la bolsa de EE. UU. giró a la baja (Fuente: CoinDesk, 2026-12-14).
7. **15-dic: dólar fuerte, China y ventas de fin de año.** BTC perdió los US$45.000 con el índice dólar (DXY) cerca de 106 y datos económicos decepcionantes de China (Fuente: CoinDesk, 2026-12-15). The Block lo situó en ~US$44.000, con salidas de los ETF y ventas por pérdidas fiscales de fin de año (Fuente: The Block, 2026-12-15).
8. **16-dic: USDT supera a ETH en el #2** (ver ranking). Mike McGlone (Bloomberg Intelligence) dijo que el liderazgo de la stablecoin "puede ser más duradero y una señal de aversión al riesgo" (Fuente: CoinDesk, 2026-12-16). *Opinión de un tercero.*
9. **17-dic: rebote.** BTC subió 6,9% en 24 horas hasta US$45.574 y ETH 12,2% hasta US$1.468, recuperando el #2 (Fuente: CoinMarketCap Academy, 2026-12-17).
10. **17-dic: hackeos récord.** Chainalysis contabilizó un récord de **US$10.000 millones** robados en cripto de enero a inicios de diciembre, más del doble de los US$4.340 millones de 2025 (Fuente: CoinMarketCap Academy, 2026-12-18, citando el informe de Chainalysis del 17-dic). El hackeo a Binance de octubre explica una parte importante.
11. **18-dic: el Banco de Japón (BOJ) sube su tasa 25 puntos básicos, a 1,5%**, la más alta desde 1995 y su tercera subida del año (+75 pb en 2026). BTC apenas reaccionó y cotizaba cerca de US$44.800 tras superar los US$46.000 el jueves (Fuente: CoinDesk, 2026-12-18). Un estratega de Fidelity citado por CoinDesk señaló que el ciclo global de endurecimiento redujo el crecimiento de la oferta monetaria global del 12% al 6% anual (Fuente: CoinDesk, 2026-12-18).
12. **18-dic: sentimiento y flujos.** El índice de miedo y codicia de CMC acumuló un récord de **16 días seguidos en un dígito**; los ETF de bitcoin al contado de EE. UU. tuvieron salidas de US$89,4 millones el jueves, la sexta sesión seguida, con ~US$1.150 millones en total (Fuente: CoinMarketCap Academy, 2026-12-18, citando datos de SoSoValue). Las liquidaciones del mercado superaron los US$500 millones en 24 horas (Fuente: The Block, 2026-12-18).
13. **18-dic: riesgo cuántico.** JPMorgan dijo que el miedo cuántico volvió "extremadamente bajistas" a los operadores de bitcoin (Fuente: The Block, 2026-12-18). Los desarrolladores de Bitcoin retiraron el mecanismo de apagado forzoso de su propuesta de actualización poscuántica tras críticas de la comunidad y publicaron un borrador revisado llamado **Waystone** (Fuente: CoinMarketCap Academy, 2026-12-18).
14. **Dato macro pendiente de la ficha anterior (10-dic):** el IPC de noviembre en EE. UU. salió en línea con lo esperado: **3,7% anual general y 2,9% subyacente**, todavía por encima de la meta de 2% de la Fed (Fuente: CoinDesk, 2026-12-10).

### Regulación (semana y días previos)

15. **EE. UU.:** el Senado avanzó la confirmación de nuevos comisionados de la SEC y la CFTC, incluido un demócrata en cada agencia (Fuente: CoinDesk, 2026-12-07); la votación final: dato no verificado. La SEC propuso reglas de custodia y capital para broker-dealers con criptoactivos, con 60 días de comentarios tras su publicación (Fuente: The Block, 2026-12-08; CoinDesk, 2026-12-08). El presidente de la CFTC, Michael Selig, anunció que la agencia busca finalizar sus reglas sobre apalancamiento y operaciones minoristas con cripto (Fuente: The Block, 2026-12-08). La senadora Warren criticó al Contralor de la Moneda (OCC) por la licencia bancaria concedida a World Liberty, la empresa cripto vinculada a Trump (Fuente: CoinDesk, 2026-12-15).
16. **Unión Europea (MiCA), Asia (salvo Japón), CBDCs y adopción estatal:** no se encontraron novedades verificadas en el periodo: dato no verificado. Sigue vigente lo documentado: el periodo transitorio de MiCA terminó el 1-jul-2026 (Fuente: ESMA, declaración pública de junio de 2026).

## Contexto geopolítico y macroeconómico

**Hechos:**

- **Endurecimiento monetario sincronizado:** la Fed subió a 4,00–4,25% el 9-dic con guía de más subidas en 2027 (Fuente: The Block, 2026-12-09), y el BOJ subió a 1,5% el 18-dic (Fuente: CoinDesk, 2026-12-18). Las tasas más altas elevan los rendimientos de los bonos y hacen menos atractivos los activos sin rendimiento como bitcoin u oro (Fuente: CoinDesk, 2026-12-18).
- **Dólar fuerte:** el DXY rondó 106 el 15-dic (Fuente: CoinDesk, 2026-12-15), por encima del 105,36 del 10-dic (Fuente: CoinDesk, 2026-12-10).
- **China:** datos económicos decepcionantes el 15-dic se sumaron a la aversión al riesgo (Fuente: CoinDesk, 2026-12-15).
- **Seguridad y sanciones:** el récord de US$10.000 millones robados en 2026 (Fuente: CoinMarketCap Academy, 2026-12-18, citando a Chainalysis) mantiene la ciberseguridad (y los hackeos atribuidos a Corea del Norte, como el de Binance) como un tema de seguridad nacional.
- **Política interna de EE. UU.:** la licencia bancaria de World Liberty abre un frente político con los demócratas para 2027 (Fuente: CoinDesk, 2026-12-15).

**Opinión del analista (no es un dato verificado):** la semana muestra un mercado dividido. Bitcoin sigue pesado por factores macro (Fed, BOJ, dólar) y por el debate cuántico, mientras que algunos activos de beta alta, como WLD y HYPE, rebotaron. En WLD, el rebote se explica mejor como un **rebote técnico desde mínimos históricos** con más volumen que como un cambio de fundamentales, porque no se encontró un catalizador propio. Que USDT llegara a superar a ETH es una señal de aversión al riesgo: el capital se refugia en dólares digitales dentro del propio ecosistema. Para el lector colombiano: la subida simultánea de tasas en EE. UU. y Japón reduce la liquidez global y suele presionar a las monedas emergentes, incluido el peso colombiano; el efecto en pesos de esta semana no se cuantifica aquí (dato no verificado).

## Escenarios

*Estas proyecciones son opinión del analista y un ejercicio de escenarios, no datos verificados ni asesoría financiera. Actualizan los escenarios de la ficha del 12-dic; WLD se movió desde la zona del escenario base (US$0,17–0,25) hacia el límite inferior del escenario alcista.*

- **Alcista:** el rebote del 17 y 19-dic se consolida, cesan las salidas de los ETF de BTC y la propuesta Waystone calma el debate cuántico. WLD podría consolidarse por encima de US$0,27 y probar la zona de US$0,30–0,37 (niveles de mediados y comienzos de noviembre). Un catalizador propio (GWLD, un cliente bancario nombrado para World ID) reforzaría el escenario.
- **Base:** rango de ~US$0,20–0,28, con alta volatilidad y dependencia de BTC, del dólar y del calendario de la Fed y del BOJ; parte del rebote podría devolverse en la semana festiva, de menor liquidez.
- **Bajista:** el rebote resulta un "rebote de gato muerto" (subida breve dentro de una tendencia bajista); nuevas ventas por temas cuánticos, más dólar fuerte o ventas fiscales de fin de año llevan a WLD de vuelta hacia US$0,18–0,20 y a probar de nuevo el ATL de US$0,1761.

## Riesgos

*Riesgos identificados para fines educativos; no constituyen recomendación. Siguen vigentes los riesgos de la ficha base y de las actualizaciones anteriores: datos biométricos, dilución, concentración de la gobernanza, baja liquidez relativa y riesgo narrativo.*

1. **Volatilidad en ambos sentidos:** -59% en dos meses y +30% en una semana (CoinDesk; cálculos del analista). La beta alta también funciona al alza, pero sin un catalizador propio identificado.
2. **Rebote sin causa verificada:** sin un anuncio de World que lo respalde, el movimiento puede revertirse rápido.
3. **Macro restrictiva global:** Fed (4,00–4,25%) y BOJ (1,5%) endureciendo a la vez (Fuente: The Block, 2026-12-09; CoinDesk, 2026-12-18).
4. **Sentimiento extremo y flujos negativos:** miedo extremo récord y seis sesiones seguidas de salidas de los ETF de BTC (Fuente: CoinMarketCap Academy, 2026-12-18).
5. **Seguridad:** récord de US$10.000 millones robados en 2026 (Fuente: CoinMarketCap Academy, 2026-12-18, citando a Chainalysis) y debate poscuántico abierto (Fuente: The Block, 2026-12-18).
6. **Liquidez de fin de año:** las semanas festivas suelen tener menos volumen, lo que amplifica los movimientos (observación general del analista).
7. **Calidad de los datos:** cotizaciones sin hora exacta, cifras de ETH de CMC que no cuadran entre sí y precio de WLD tomado 38 minutos después del cierre del 18-dic en hora del Este.

## Fuentes consultadas

- **CoinDesk:**
  - Página de precio de WLD (2026-12-19, 12:38 a. m. EST), https://www.coindesk.com/price/worldcoin ; página de precio de BTC (2026-12-18, 9:29 a. m. EST), https://www.coindesk.com/price/bitcoin ; listado de top criptomonedas, https://www.coindesk.com/price
  - "Ether's (ETH) slump leaves USDT stablecoin with crypto's second-largest market cap: Crypto Daily" (2026-12-16), https://www.coindesk.com/daybook-us/2026/12/16/ether-s-slump-leaves-tether-s-usdt-as-crypto-s-second-largest-token
  - "Global tightening cycle, led by BOJ and Fed, poses risk to bitcoin (BTC) and gold" (2026-12-18), https://www.coindesk.com/markets/2026/12/18/bank-of-japan-lift-rates-to-31-year-high-as-global-tightening-continues-bitcoin-barely-budges
  - "Live updates: Bitcoin pulls off worst levels as stocks move higher" (2026-12-18), https://www.coindesk.com/tech/2026/12/18/live-updates-bitcoin-slips-to-usd44-000-as-tech-stocks-hold-most-of-thursday-s-gains
  - "BTC, XRP slide as Dollar Index nears 106, China's economy disappoints" (2026-12-15), https://www.coindesk.com/markets/2026/12/15/bitcoin-slips-below-usd45-000-as-the-dollar-wrecking-ball-rally-continues-china-adds-to-bad-news
  - "Live updates: Bitcoin slips to $46,000 as promising session for stocks turns ugly" (2026-12-14), https://www.coindesk.com/tech/2026/12/14/bitcoin-slips-below-usd47-000-after-snapping-a-nine-week-losing-streak
  - "Bitcoin tops $47,000 in 6% jump as crypto rally wipes out $313M in BTC, ETH shorts" (2026-12-19, posterior al corte), https://www.coindesk.com/markets/2026/12/19/bitcoin-tops-usd47-000-in-6-jump-as-crypto-rally-wipes-out-usd313m-in-btc-eth-shorts
  - "U.S. CPI fell in November, but core inflation pressures remained well above Fed's 2% target" (2026-12-10), https://www.coindesk.com/markets/2026/12/10/u-s-cpi-fell-in-november-but-core-inflation-pressures-remained-well-above-fed-s-2-target
  - "U.S. Senator Warren previews next year, grilling Trump banking chief over World Liberty" (2026-12-15), https://www.coindesk.com/policy/2026/12/15/u-s-senator-warren-previews-next-year-grilling-trump-banking-chief-over-world-liberty
  - "U.S. Senate set to confirm new SEC, CFTC commissioners, including one Democrat each" (2026-12-07), https://www.coindesk.com/policy/2026/12/07/u-s-senate-confirms-new-sec-cftc-commissioners-including-one-democrat-each ; "U.S. SEC proposes framework for broker-dealers handling non-security tokenized assets" (2026-12-08), https://www.coindesk.com/policy/2026/12/08/u-s-sec-proposes-framework-for-broker-dealers-handling-non-security-tokenized-assets
- **CoinMarketCap:**
  - Ficha de WLD (precio, capitalización, puesto #54, volumen, suministro, ATH), https://coinmarketcap.com/currencies/worldcoin-org/ ; CMC AI WLD, https://coinmarketcap.com/cmc-ai/worldcoin-org/latest-updates/
  - "Crypto News Today: Bitcoin Devs Soften Quantum Plan, Crypto Hacks Hit $10B" (2026-12-18), https://coinmarketcap.com/academy/article/crypto-news-today-dec-18-2026
  - "Crypto News Today: Bitcoin Jumps 7%, Ethereum Retakes No. 2" (2026-12-17), https://coinmarketcap.com/academy/article/crypto-news-today-dec-17-2026 ; "Ethereum Price Jumps 11%, Retakes No. 2 Spot From USDT", https://coinmarketcap.com/academy/article/ethereum-price-jumps-retakes-no-2-from-usdt ; "Tether's USDT Overtakes Ethereum Again as 2nd-Largest Crypto", https://coinmarketcap.com/academy/article/tether-overtakes-ethereum-second-largest-crypto
  - Top Stories con cierres UTC del 18-dic: ETH, https://coinmarketcap.com/top-stories/6b25e5d4d49bf96ff39e40b7/ y https://coinmarketcap.com/top-stories/6b24864422c00f0bb08205e8/ ; SOL, https://coinmarketcap.com/top-stories/6b25deccd49bf96ff39e3053/ ; HYPE, https://coinmarketcap.com/top-stories/6b25ecdcd49bf96ff39e40bf/ ; BNB, https://coinmarketcap.com/top-stories/6b25faecd49bf96ff39e510e/ ; XRP, https://coinmarketcap.com/top-stories/6b26170cd49bf96ff39e91eb/
  - Fichas de HYPE y ZEC (ranking sin fecha exacta), https://coinmarketcap.com/currencies/hyperliquid/ ; https://coinmarketcap.com/currencies/zcash/
  - (Todo recuperado por búsqueda web el 2026-12-19.)
- **The Block:** "Bitcoin slides to $44,000 amid equities selloff and year-end tax-loss harvesting" (2026-12-15), https://www.theblock.co/news/markets/2026-12-15-bitcoin-slides-44000-etf-outflows-455411 ; "JPMorgan says quantum fears turn bitcoin traders 'extremely bearish'..." (2026-12-18), https://theblock.co/newsletters/the-daily/2026-12-18-jpmorgan-quantum-bitcoin-traders-extremely-bearish-justin-drake-warns-more-serious-cryptographic-attack-crypto-news-456033 ; "SEC proposes broker-dealer custody and capital rules for crypto..." (2026-12-08), https://www.theblock.co/news/markets/2026-12-08-sec-proposes-broker-dealer-financial-responsibility-rules-crypto-assets-451551 ; "CFTC Chair Selig signals more crypto regulation ahead..." (2026-12-08), https://www.theblock.co/news/regulation/2026-12-08-cftc-selig-signals-more-crypto-regulation-452540
- **Decrypt:** cotización de BTC del 18-dic (rango 24h), https://decrypt.co/
- **SEC / EDGAR:** Grayscale Worldcoin ETF, Formulario S-1 (2026-07-20), https://www.sec.gov/Archives/edgar/data/2145351/000119312526308957/ck0002145351-20260720.htm
- **ESMA:** declaración pública sobre el fin del periodo transitorio de MiCA (2026-06), https://www.esma.europa.eu
- **Ficha previa del repositorio:** `2026-12-12-wld-actualizacion.md` (precios base del 10 y 11-dic).

**Limitación metodológica declarada:**

- No se pudo abrir directamente ninguna página de CoinMarketCap (fallo de resolución DNS). Todas las cifras provienen de fragmentos indexados por el buscador web y recuperados el 2026-12-19; algunas fueron resumidas por el buscador y no se pudieron contrastar con la página completa.
- Las búsquedas web se usaron con economía. Quedan como "dato no verificado": el ranking de CMC con fecha exacta del 18-dic, los precios de TRX y ZEC, las capitalizaciones al 18-dic de USDC, BNB, XRP y SOL, la capitalización total del mercado y la causa del rebote de WLD.
- El precio de WLD es de las 12:38 a. m. EST del 19-dic (05:38 UTC), no del 18-dic; se usa por ser la cotización de CoinDesk más próxima al corte.
- No se usaron fuentes fuera de la lista de confianza: Fortune, Kalshi, CoinStats, MEXC, Bybit, OKX, Kraken, Binance y Bitget aparecieron en las búsquedas, pero no se utilizaron. Una nota de Bloomberg Government sobre la caída de BTC en 2026 no se pudo abrir y no se usó.

*Este documento es un análisis educativo y no constituye asesoría financiera profesional.*
