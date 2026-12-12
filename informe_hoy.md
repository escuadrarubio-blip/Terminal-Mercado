# INFORME MATUTINO DE INTELIGENCIA DE MERCADO
**Sesión Diaria — Fecha de Referencia:** 12 de diciembre de 2026  
**Estratega Jefe de Mercados:** Mesa de Estrategia Macro y Microestructura Financiera  

---

### 1. Titular Operativo y Diagnóstico de 1 Frase

> **"Agotamiento Estructural del Repo Inverso y VIX sobre 23: Ilusión de Soporte en Megacaps frente a una Microestructura en Convexidad Negativa."**

*Diagnóstico:* La evaporación absoluta del colchón de liquidez no bancaria en el ON RRP ($0.38M) y la absorción de reservas por parte del Tesoro (TGA en $867.5B) dejan al sistema bancario sin margen de absorción pasiva, forzando un régimen de volatilidad tensa (VIX: 23.25) donde la extrema divergencia de amplitud (SPY/RSP: 3.3283) y la demanda inelástica de coberturas (P/C Ratio: 1.1221) anticipan un comportamiento procíclico y asimétrico a la baja.

---

### 2. Estado de la Liquidez y Macro (FED, Balance, Tipos)

El marco analítico de microestructura mayorista enseña un axioma fundamental: **el precio no se mueve por opiniones, se mueve por capacidad de balance**. 

```
                                     LIQUIDEZ NETA FEDERAL: $5.876 Billones
┌───────────────────────────────────────┐       ┌───────────────────────────────────────┐
│     Balance FED: $6,743,107M         │ MINUS │  TGA (Tesoro): $867,519M              │
│     (Activo central en contracción)   │       │  ON RRP:       $0.376M (¡Agotado!)    │
└───────────────────────────────────────┘       └───────────────────────────────────────┘
                                   │
                                   ▼
          IMPACTO DIRECTO: Racionamiento de Reservas Bancarias Primarias
```

* **Drenaje terminal del ON RRP ($0.376M):** La Facilidad de Repo Inverso Nocturno se encuentra virtualmente vacía. Históricamente, el ON RRP actuaba como un amortiguador: cuando el Tesoro estadounidense emitía deuda para rellenar la Cuenta General del Tesoro (TGA), el dinero salía del RRP (fondos monetarios) sin drenar reservas de los bancos comerciales. Hoy, ese fusible está extinto.
* **Impacto de la TGA ($867,519M):** Cada dólar estacionado por el Tesoro estadounidense representa reservas esterilizadas que no circulan en el sistema interbancario. Con una TGA superior a los 867 mil millones y tipos de interés en 3.88% (*FEDFUNDS*), la liquidez neta efectiva ($5.876B) somete a los intermediarios primarios (*dealers*) a un coste de balance elevado.
* **Transmisión Microestructural:** Los creadores de mercado enfrentan un encarecimiento de la financiación de inventarios vía mercado repo. Al no existir exceso de liquidez ociosa, cualquier shock de oferta colateral o incremento de margen exige liquidación de activos líquidos o ampliación drástica de los diferenciales de cotización (*bid-ask spreads*).

---

### 3. Amplitud y Régimen de Mercado (SPY vs RSP, VIX, Cobre/Oro)

```
Ratio SPY / RSP: 3.3283   ──►  Concentración extrema (Soporte artificial vía Megacaps)
VIX: 23.25                ──►  Régimen de Estrés / Zona de Aceleración de Volatilidad
Ratio COPX / GLD: 0.1790  ──►  Macro Defensivo: Oro drena flujos ante desaceleración fabril
Ratio HYG / IEI: 0.6619   ──►  Compresión cautelosa en crédito corporativo de alto rendimiento
```

1. **Divergencia de Amplitud (SPY 705.29 vs. RSP 211.91):** El ratio ponderado frente a equiponderado (3.3283) revela una estructura de mercado gravemente bifurcada. Las grandes corporaciones de megacapitalización sostienen artificialmente la cotización del índice ponderado (SPY en máximos), mientras que el mercado amplio (RSP) se desangra silenciosamente. Este fenómeno no es señal de fortaleza, sino de **racionamiento de liquidez**: los inversores institucionales concentran su capital únicamente en los activos con mayor profundidad para minimizar el coste de impacto.
2. **Régimen de Volatilidad (VIX en 23.25):** Cruzar de manera sostenida el umbral de los 20 puntos en el VIX invalida la presunción de contango estable. Estamos en un régimen donde la cobertura dinámica de los intermediarios entra en terreno de fricción: el aumento en la volatilidad realizada fuerza a los modelos de Valor en Riesgo (VaR) de las mesas de dinero a recortar tamaño de posición nocional.
3. **Ratios Intermercado (Cobre/Oro y Crédito):** 
   * El ratio **COPX/GLD (0.1790)** refleja una demanda estructural de refugio (oro) por encima del consumo de materias primas cíclicas (cobre), descartando por completo un ciclo de expansión económica sincrónica.
   * El ratio **HYG/IEI (0.6619)** evidencia que el crédito de alto rendimiento no acompaña la complacencia de los índices directores; los diferenciales de crédito se mantienen tensos ante el coste de refinanciación a corto plazo.

---

### 4. Mapeo de Posicionamiento de Opciones (Zonas de Dolor y Convexidad)

* **Vencimiento Evaluado:** 2026-12-14
* **Precio Spot SPY:** 705.29
* **Put/Call Ratio de Volumen:** 1.1221 (Sesgo comprador neto de protección)
* **Soporte Clave (Max Put OI):** 680.00
* **Resistencia Clave (Max Call OI):** 723.00

```
                       MAPA DE CONVEXIDAD Y COBERTURA DEALER
                       
 [ 680.00 ]                      [ 705.29 ]                      [ 723.00 ]
  PUT WALL                         SPOT                          CALL WALL
 ┌─────────┐                     ┌─────────┐                    ┌─────────┐
 │ Max OI  │◄── Rango Expansivo ─┤ Deal.   ├─ Resistencia Tech ─┤ Max OI  │
 │ Soporte │    de Gamma Corta   │ Spot    │   Pinning / Techo  │ Techo   │
 └─────────┘                     └─────────┘                    └─────────┘
```

* **Mecánica de Cobertura (*Dealer Gamma*):** Con el VIX en 23.25 y el Put/Call Ratio de volumen en 1.1221, los creadores de mercado se encuentran vendiendo protección neta a precios caros o entrando en inventario de **gamma negativa (corta)** en las zonas inferiores al spot.
* **El mecanismo de transmisión:** Si el SPY pierde terreno hacia los 700-695 puntos, la delta de los Puts acumulados se expande rápidamente. Para mantener la neutralidad de su libro, los creadores de mercado **están obligados contractualmente a vender futuros del subyacente** en la misma dirección de la caída, retroalimentando mecánicamente la presión vendedora (*sweep-to-fill* en el libro de órdenes).
* **Zonas Operativas:**
  * **Techo / Resistencia (723.00):** La acumulación de Call OI actúa como un muro infranqueable en ausencia de inyecciones de liquidez; a medida que el precio se acerca, los dealers compran menos y venden para cerrar deltas.
  * **Suelo Estructural / Put Wall (680.00):** Constituye el nivel de máxima concentración de coberturas institucionales. Es la zona donde se concentra el dolor financiero y la potencial capitulación si los intermediarios se ven obligados a recomprar coberturas o ejecutar liquidaciones de colateral.

---

### 5. Conclusión y Escenario Más Probable

#### Escenario Principal (Sesión y Semana): **Rotación Bajista con Asimetría Negativa y Alza de Volatilidad (Probabilidad: 65%)**
Dada la ausencia de amortiguación en el ON RRP, el drenaje fiscal de la TGA y un VIX cotizando por encima de 23, el mercado carece de profundidad pasiva para sostener rebotes consistentes. 
* El escenario más probable es un intento fallido de superación del rango 710-715 en SPY, seguido de una aceleración correctiva por cobertura de delta hacia el pivote de 695. 
* Si 695 cede, la física de la gamma negativa arrastrará la subasta en busca de liquidez hacia el soporte de los 685-680 dólares (Put Wall).

#### Escenario Secundario: **Consolidación Lateral-Defensiva / *Pinning* Rango 700 - 712 (Probabilidad: 35%)**
Se materializaría únicamente si los creadores de mercado logran comprimir la volatilidad implícita antes del vencimiento del 14 de diciembre, conteniendo al subyacente alrededor de 705 para forzar la pérdida de valor temporal (*theta*) de las opciones sin activar disparadores de liquidación forzada en acciones del RSP.

**Estrategia Táctica Sugerida:**
* Evitar la persecución de roturas al alza en SPY mientras el RSP y el ratio Cobre/Oro no confirmen tracción macro.
* Tratar los repuntes hacia 712-716 como zonas de toma de beneficios y descarga de riesgo.
* Vigilar de cerca el comportamiento en torno a 695: la pérdida con volumen de ese nivel abrirá deslizamientos intradiarios acelerados hacia 680.

---

### 6. Salida Estructurada (JSON para Motor Algorítmico)

```json
{
  "sesion": "2026-12-12",
  "bias_direccional": "BEARISH_DEFENSIVE",
  "volatilidad_regimen": {
    "vix_nivel": 23.25,
    "estado": "HIGH_VOLATILITY_EXPANSION",
    "gamma_regimen_estimado": "SHORT_GAMMA_DOMINANT"
  },
  "niveles_clave": {
    "spot_spy": 705.29,
    "soporte_primario_put_wall": 680.0,
    "resistencia_primaria_call_wall": 723.0,
    "pivote_operativo_inmediato": 695.5
  },
  "metricas_macro_liquidez": {
    "liquidez_neta_billones": 5.876,
    "on_rrp_millones": 0.376,
    "tga_millones": 867519.0,
    "fedfunds_tasa": 3.88,
    "balance_fed_millones": 6743107.0
  },
  "ratios_salud_mercado": {
    "spy_rsp_divergencia": 3.3283,
    "cobre_oro_ratio": 0.179,
    "high_yield_ratio": 0.6619,
    "put_call_volume_ratio": 1.1221
  },
  "alerta_riesgo": {
    "nivel_alerta": "CRITICAL",
    "catalizador": "ON_RRP_DEPLETED_TGA_ABSORPTION_SHORT_GAMMA_RISK",
    "descripcion": "El agotamiento del ON RRP transfiere el drenaje de liquidez directamente a las reservas bancarias, reduciendo la capacidad de balance de los intermediarios en un entorno de VIX superior a 23."
  }
}
```