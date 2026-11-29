# INFORME ESTRATÉGICO SEMANAL — TERMINAL DE MERCADOS

**Fecha de Ejecución:** 29 de noviembre de 2026  
**Tipo de Informe:** Perspectiva Estratégica Semanal  
**Autor:** Dirección de Estrategia Macro y Microestructura de Mercado  

---

### 1. Titular Operativo y Diagnóstico de 1 Frase

> **"Drenaje del amortiguador de Repo Inverso y VIX en 23,81: la divergencia interna del mercado expone al índice a una fase de volatilidad convexa sin red de seguridad bancaria."**

El mercado accionario sostiene cotizaciones elevadas impulsado por la concentración en megacaps, pero la microestructura de fondeo ha perdido su fusible de escape: con el RRP virtualmente en cero, el elevado saldo del Tesoro estadounidense absorbe directamente reservas bancarias en un régimen de volatilidad donde los creadores de mercado operan en territorio de cobertura reactiva.

---

### 2. Estado de la Liquidez y Macro (FED, Balance, Tipos)

Para evaluar la solidez de cualquier tendencia de precios, el primer paso irrenunciable consiste en auditar el balance agregado del sistema y su capacidad de fondeo:

* **Tasa Efectiva de Fondos Federales (FEDFUNDS):** 3,88%
* **Balance Total de la Reserva Federal:** $6.732.044 M ($6,73 billones)
* **Cuenta General del Tesoro (TGA):** $902.038 M (~$902.000 millones)
* **Facilidad de Repo Inverso Nocturno (ON RRP):** $0,35 M (prácticamente **0**)
* **Liquidez Neta de la FED:** **$5,83 billones** ($6.732.044 M − $902.038 M − $0,35 M)

```
        FÓRMULA DE LIQUIDEZ NETA DEL BANCO CENTRAL:
  ┌─────────────────────────────────────────────────────────────┐
  │ Liquidez Neta = Balance FED - (TGA + Facilidad ON RRP)     │
  │     $5,83 T   =   $6,73 T   - ( $0,902 T + $0,00 T )        │
  └─────────────────────────────────────────────────────────────┘
```

#### Mecanismo de Transmisión Microestructural:
1. **Agotamiento del Fusible RRP ($0,35 M):** Durante ciclos de absorción de liquidez por parte del Tesoro, los Fondos del Mercado Monetario (MMF) solían drenar su efectivo aparcado en la facilidad ON RRP para comprar letras gubernamentales, protegiendo las reservas de los bancos comerciales. Hoy, **el saldo del ON RRP se ha extinguido**.
2. **Impacto Directo en Reservas Bancarias:** La TGA se mantiene en un nivel elevado ($902.038 M). Como ya no existe saldo en el repo inverso para financiar las emisiones del Tesoro, cada dólar retenido en la TGA representa una **extracción directa de las reservas bancarias de los bancos comerciales**.
3. **Restricción de Balance en Dealers:** Al racionarse las reservas del sistema bancario, el coste marginal de intermediación y financiamiento colateralizado (repo) se tensiona. La capacidad de los intermediarios primarios (*dealers*) para absorber desbalances transitorios en el libro de órdenes se encuentra formalmente constreñida.

---

### 3. Amplitud y Régimen de Mercado (SPY vs RSP, VIX, Cobre/Oro)

El análisis del diferencial de retornos y los ratios intermercado desvela una profunda asimetría estructural:

```
┌─────────────────────────────────┬──────────┬─────────────────────────────────────┐
│ Métrica Cuantitativa            │ Valor    │ Diagnóstico Microestructural        │
├─────────────────────────────────┼──────────┼─────────────────────────────────────┤
│ SPY (Cap-Weighted)              │ 728,32   │ Sostenido por ponderación top-heavy │
│ RSP (Equal-Weighted)            │ 218,38   │ Rezagado; debilidad en la media     │
│ Ratio SPY / RSP                 │ 3,3351   │ Concentración extrema y baja salud  │
│ VIX                             │ 23,81    │ Régimen de volatilidad expandida    │
│ Ratio High Yield (HYG / IEI)    │ 0,6651   │ Cautela crediticia y spread defensivo│
│ Ratio Cobre / Oro (COPX / GLD)  │ 0,1834   │ Aversión cíclica / Refugio monetario│
└─────────────────────────────────┴──────────┴─────────────────────────────────────┘
```

* **Divergencia de Amplitud (SPY/RSP = 3,3351):** El S&P 500 capitalizado (SPY) en 728,32 cotiza desacoplado del inversor medio (RSP en 218,38). Esta divergencia refleja un mercado donde la liquidez agregada no fluye hacia la economía productiva ni al grueso de los componentes, sino que busca refugio en los activos con mayor profundidad transaccional (las megacaps).
* **Régimen de Volatilidad (VIX = 23,81):** Al cotizar con holgura por encima de la frontera de 20 puntos, el mercado abandona el régimen de *baja volatilidad y absorción pasiva de inventario*. Un VIX de 23,81 sitúa a los creadores de mercado cerca o dentro de la zona de **Gamma Corta (Short Gamma)**, en la que se ven obligados a cubrir delta vendiendo en las caídas y comprando en los rebotes, eliminando el soporte habitual de liquidez pasiva en los libros de órdenes.
* **Confirmación Intermercado (COPX/GLD en 0,1834 y HYG/IEI en 0,6651):** El desplome del ratio Cobre/Oro ratifica que los flujos globales descuentan debilidad industrial frente a cobertura de reserva soberana. Paralelamente, el ratio de crédito corporativo de alto rendimiento frente a bonos del Tesoro de tramo intermedio denota ausencia de apetito especulativo.

---

### 4. Mapeo de Posicionamiento de Opciones (Zonas de dolor, muros de Puts y Calls)

Evaluación de la superficie de opciones en el SPY (Vencimiento evaluado: 2026-11-30, precio subyacente: 728,32):

```
       [675.00] ◄────────────── [728.32] ──────────────► [806.00]
     PUT WALL (Soporte)       PRECIO SPOT            CALL WALL (Resistencia)
     (Max Put OI)                                    (Max Call OI)
```

* **Put Wall (Muro de Puts / Soporte Estructural):** **675,00**  
  Concentración máxima de contratos de cobertura de venta. Funciona como suelo de capitulación institucional y zona de liquidación final en caso de desapalancamiento acelerado.
* **Call Wall (Muro de Calls / Techo Operativo):** **806,00**  
  Límite superior del corredor de distribución donde los intermediarios acumulan posiciones de venta de volatilidad y coberturas de compra pasivas.
* **Put/Call Ratio de Volumen:** **0,9761**  
  Prácticamente equilibrado (paridad táctica), lo que refleja que la sesión inmediata experimenta tanto cobertura de riesgo a la baja mediante puts como compra de calls de rebote táctico, sin un sesgo direccional unánime en el flujo intradía.
* **Ubicación del Subyacente:** A 728,32, el SPY flota en una franja neutral-vulnerable. Dista 53,32 puntos de su soporte mayor de puts y 77,68 puntos de su techo de calls. Al operar con un VIX en 23,81, cualquier ruptura a la baja encontrará escasez de órdenes pasivas hasta la aproximación gradual a las inmediaciones de los strikes 700–675.

---

### 5. Conclusión y Escenario Más Probable para la Sesión / Semana

#### Diagnóstico Sintético:
Nos encontramos en un entorno de **alta fragilidad microestructural**. La aparente fortaleza del índice principal está sustentada por una concentración anómala en un puñado de compañías (SPY/RSP en 3,3351), mientras los cimientos de la liquidez mayorista muestran tensiones claras: reservas bancarias drenadas por una TGA de $902.000 millones, el colchón del ON RRP completamente agotado ($0,35 M) y el régimen de volatilidad en fase de dispersión (VIX en 23,81).

#### Escenario Principal (Probabilidad: 65%) — Distribución Lateral-Bajista con Expansión de Rango:
* El índice intentará consolidar cotizaciones entre 720 y 735. Sin embargo, la ausencia de liquidez pasiva en los intermediarios y la presión vendedora en el RSP provocarán testeos de niveles inferiores.
* Si el SPY pierde los 720 con aceleración de volumen, la cobertura dinámica de delta forzará ventas algorítmicas hacia la zona 705–695, antes de encontrar soporte técnico previo al Muro de Puts de 675.

#### Escenario Secundario (Probabilidad: 35%) — Compresión de Volatilidad y Reversión Táctica a la Media:
* Un enfriamiento intradía del VIX por debajo de 20 desencadenaría un cierre de coberturas cortas (*short squeeze* de volatilidad), permitiendo una extensión de alivio hacia 745–755, donde el Muro de Calls en 806 actuará como techo infranqueable a corto plazo.

#### Pautas de Gestión de Riesgo Institucional:
1. Reducir el apalancamiento bruto en posiciones largas de activos de mediana y pequeña capitalización (RSP débil).
2. Evitar la venta descubierta de primas en opciones cortas (naked puts/calls); el régimen de VIX > 20 castiga severamente la convexidad negativa ante picos de volatilidad de segundo orden.
3. Priorizar coberturas asimétricas y respetar el Muro de Puts (675) como nivel crítico de rebalanceo estructural.

---

### 6. Bloque JSON de Salida Estructurada

```json
{
  "informe_metadata": {
    "fecha_ejecucion": "2026-11-29",
    "tipo_informe": "Semanal Estratégico",
    "horizonte_temporal": "1 a 5 sesiones"
  },
  "diagnostico_macro_liquidez": {
    "balance_fed_billones": 6.73,
    "tga_billones": 0.9,
    "repo_inverso_millones": 0.35,
    "liquidez_neta_billones": 5.83,
    "fed_funds_tasa": 3.88,
    "estado_fondeo": "Tension de Reservas por TGA elevada y RRP agotado"
  },
  "condiciones_mercado": {
    "spy_spot": 728.32,
    "rsp_spot": 218.38,
    "ratio_spy_rsp": 3.3351,
    "amplitud_mercado": "Divergencia Bajista / Concentracion Extrema",
    "vix": 23.81,
    "regimen_volatilidad": "Alta Volatilidad / Potencial Gamma Corta",
    "ratio_cobre_oro": 0.1834,
    "ratio_high_yield": 0.6651,
    "sesgo_intermercado": "Defensivo / Aversion al Riesgo"
  },
  "microestructura_opciones": {
    "vencimiento_referencia": "2026-11-30",
    "put_call_ratio_volumen": 0.9761,
    "soporte_put_wall": 675.0,
    "resistencia_call_wall": 806.0,
    "rango_esperado_semanal": {
      "minimo": 695.0,
      "maximo": 745.0
    }
  },
  "conclusion_estrategica": {
    "sesgo_operativo": "Bajista Prudente / Venta en Rebotes",
    "escenario_base": "Distribucion lateral-bajista con incremento de friccion y testeo de soportes inferiores",
    "probabilidad_escenario_base": 0.65,
    "catalizador_riesgo": "Perdida de soporte 720 activa coberturas mecanicas de delta hacia 695-675"
  }
}
```