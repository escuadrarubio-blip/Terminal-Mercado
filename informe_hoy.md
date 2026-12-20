# INFORME ESTRATÉGICO SEMANAL // TERMINAL DE MERCADOS

---

### 1. TITULAR OPERATIVO Y DIAGNÓSTICO DE 1 FRASE

**«Régimen de sobreextensión por encima del Muro de Opciones: el agotamiento del amortiguador de liquidez (ON RRP) y la divergencia de amplitud advierten de vulnerabilidad táctica ante el vencimiento.»**

El índice S&P 500 cotiza en territorio desbalanceado por encima del muro de compra institucional (*Call Wall* en 720.00), impulsado por una concentración estrecha en megacaps, mientras la fontanería de liquidez mayorista opera ya sin el colchón del Repo Inverso, dejando al descubierto el drenaje de reservas que impone el Tesoro estadounidense.

---

### 2. ESTADO DE LA LIQUIDEZ Y MACRO (FED, BALANCE, TIPOS)

Para comprender la dirección subyacente de los activos de riesgo, debemos auditar el balance agregado del sistema y su fontanería monetaria (*liquidez neta*):

$$\text{Liquidez Neta} = \text{Balance Total FED} - \text{Cuenta General del Tesoro (TGA)} - \text{Facilidad de Repo Inverso (ON RRP)}$$

* **Balance de la Reserva Federal:** \$6,749,679 M (\$6.75 B).
* **Cuenta General del Tesoro (TGA):** \$849,676 M (\$849.7 B).
* **Repo Inverso Nocturno (ON RRP):** \$0.468 M (técnicamente **0.00**; saldo residual).
* **Liquidez Neta Total:** **\$5.90 Billones (Trillones USA)**.
* **Tasa Efectiva de Fondos Federales (FEDFUNDS):** 3.88%.

```
      BALANCE FED ($6.75 B)
      ┌────────────────────────────────────────────────────────┐
      │  Reservas Bancarias Netas Dispersas (~$5.90 B)         │
      │  [Expuestas directamente a subastas y drenajes]        │
      ├──────────────────────────────┬─────────────────────────┤
      │  TGA (Tesoro): $849.7 B     │  ON RRP: $0.00 B        │
      │  [Efectivo inmovilizado]     │  [COLCHÓN AGOTADO]      │
      └──────────────────────────────┴─────────────────────────┘
```

#### Implicación Estructural
El dato determinante reside en el **vaciado absoluto del ON RRP** (\$0.468 M). Como se detalla en el marco del *Filtro 1 de Microestructura*, mientras el Repo Inverso retuvo billones de dólares, los fondos del mercado monetario (MMF) absorbieron las emisiones de deuda pública sin tocar las reservas bancarias comerciales. Hoy, **el amortiguador ha desaparecido**.

Con una TGA acumulando casi \$850,000 M retenidos en la cuenta de la Reserva Federal y tipos en el 3.88%, cada liquidación impositiva o emisión neta de bonos drena de manera directa e íntegra las reservas de los bancos comerciales. El sistema ha entrado en la zona de racionamiento de balance donde la provisión pasiva de liquidez se encarece.

---

### 3. AMPLITUD Y RÉGIMEN DE MERCADO (SPY vs RSP, VIX, COBRE/ORO)

* **Ratio SPY / RSP (Ponderado vs Equitativo):** **3.3826** (SPY: 727.39 | RSP: 215.04).
* **VIX:** **17.39** (Régimen de volatilidad moderada-neutral; no hay complacencia extrema por debajo de 13 ni pánico desatado por encima de 20).
* **Ratio Cobre / Oro (COPX / GLD):** **0.1826**.
* **Ratio High Yield / Tesoro Intermedio (HYG / IEI):** **0.6651**.

```
    [AMPLITUD DE MERCADO: DILEMA DE CONCENTRACIÓN]
    SPY (Megacaps / Capitalización)  ▲▲▲  727.39 (Nuevo máximo relativo)
    RSP (Acción Media / 500 partes)  ▬    215.04 (Rezagado / Tracción asimétrica)
    Ratio SPY/RSP = 3.3826            ►   Amplitud Estrecha (Vulnerabilidad estructural)
```

#### Diagnóstico Pedagógico e Intermercado
1. **Divergencia de Amplitud:** La lectura de 3.3826 en el ratio SPY/RSP confirma que el avance del mercado no es de base amplia; descansa sobre un puñado reducido de compañías con gran capitalización bursátil. El mercado camina con muletas: si las líderes tropiezan, la acción media (RSP) carece de masa crítica de volumen para sostener el índice agregado.
2. **Ciclo Económico Silencioso (Cobre/Oro):** El ratio COPX/GLD comprimido en 0.1826 evidencia que el capital institucional busca cobertura en activos monetarios de refugio (oro) frente al cobre industrial. El mercado secundario de materias primas no convalida una aceleración manufacturera global sincronizada.
3. **Crédito Corporativo (HYG/IEI):** En 0.6651, los diferenciales de crédito de alto rendimiento permanecen acotados, indicando ausencia de pánico crediticio a corto plazo, pero sin la expansión agresiva que suele validar rupturas alcistas sostenibles.

---

### 4. MAPEO DE POSICIONAMIENTO DE OPCIONES

* **Vencimiento Evaluado:** 2026-12-21 (Vencimiento inminente / alta densidad de convexidad).
* **Put/Call Ratio (Volumen):** **0.7798** (Sesgo comprador de Calls; optimismo minorista/táctico).
* **Muro de Puts (Soporte Estructural - Max Put OI):** **670.00**.
* **Muro de Calls (Resistencia Primaria - Max Call OI):** **720.00**.
* **Precio Spot de SPY:** **727.39**.

```
              MAPEO DE GAMMA Y CONVEXIDAD (SPY)
 [670.00] ────────────────────────────────────────── [720.00] ─────── [727.39]
    ▲                                                   ▲                 ▲
    │                                                   │                 │
 SOPORTE MÁXIMO                                    CALL WALL         PRECIO SPOT
 (Muro de Puts)                                    (Resistencia)     (Zona de Fuga /
                                                                     Inestabilidad)
```

#### Análisis de Microestructura y Balances de Dealers
El SPY cotiza **+7.39 puntos por encima del Muro de Calls (720.00)** con un vencimiento a horas de resolverse (2026-12-21):

* **La trampa de la Delta:** Cuando el precio del subyacente supera con fuerza el *Call Wall*, los creadores de mercado que vendieron esas opciones de compra se encuentran en *Delta profunda* cercana a 1.00 en los strikes ITM (en dinero). Para cubrirse, tuvieron que comprar agresivamente acciones o futuros en la subida.
* **Agotamiento del combustible de compra:** Una vez que el precio sobrepasa el muro y los contratos entran en expiración, el flujo de compra mecánica forzada por cobertura (*vanna* y *delta decay*) se extingue. Si el subyacente no mantiene la iniciativa compradora agresiva a mercado abierto, el decaimiento temporal y el cierre de contratos forzarán a los creadores de mercado a **deshacer sus coberturas largas**, ejerciendo una fuerza de arrastre gravitacional (*pinning* o retroceso) hacia el nivel de 720.00.

---

### 5. CONCLUSIÓN Y ESCENARIO MÁS PROBABLE

#### Escenario Principal (Probabilidad: 65%)
**Falsa Ruptura / Agotamiento Táctico hacia el Muro de Calls (720.00)**.
El mercado se encuentra sobreextendido por encima de la zona de confort de los intermediarios en vísperas del vencimiento del 21 de diciembre. Ante la falta de liquidez exógena fresca (el drenaje de la TGA drena reservas directas del sistema bancario) y un ratio Cobre/Oro que rechaza la euforia macroeconómica, el escenario operativo más probable es una **reversión a la media / toma de beneficios**.

* **Rango Esperado para la Sesión / Semana:** 718.00 – 730.00 en SPY.
* **Gatillo de Confirmación:** Rechazo y pérdida confirmada de los 725.00 con incremento de volumen de liquidación, abriendo camino directo a la re-evaluación del muro de 720.00.
* **Punto de Invalidez de la Tesis:** Cierres sostenidos por encima de 732.00 con expansión de amplitud en RSP, lo que obligaría a los intermediarios a entrar en un nuevo ciclo de *short gamma squeeze* de segundo orden.

---

### 6. BLOQUE JSON DE SALIDA ESTRUCTURADA

```json
{
  "fecha_ejecucion": "2026-12-20",
  "diagnostico_macro": {
    "liquidez_neta_usd_trillones": 5.9,
    "estado_on_rrp": "AGOTADO_CRITICO",
    "impacto_tga": "DRENAJE_DIRECTO_RESERVAS",
    "sesgo_liquidez": "CONSTRUCTIVO_A_NEUTRAL_FRAGIL"
  },
  "amplitud_y_regimen": {
    "ratio_spy_rsp": 3.3826,
    "lectura_amplitud": "ESTRECHA_CONCENTRADA",
    "vix": 17.39,
    "regimen_volatilidad": "NEUTRAL",
    "ratio_cobre_oro": 0.1826,
    "sesgo_ciclico": "DEFENSIVO"
  },
  "posicionamiento_opciones": {
    "vencimiento": "2026-12-21",
    "put_call_volume_ratio": 0.7798,
    "call_wall": 720.0,
    "put_wall": 670.0,
    "precio_spot_spy": 727.39,
    "condicion_spot": "SOBRE_CALL_WALL_SOBREEXTENDIDO"
  },
  "tactica_trading": {
    "escenario_probable": "REVERSION_A_LA_MEDIA_PINNING",
    "sesgo_operativo": "NEUTRAL_CAUTELOSO",
    "soporte_inmediato": 720.0,
    "resistencia_inmediata": 730.0,
    "rango_proyectado_semanal": "718.00 - 730.00",
    "nivel_invalidacion_estrategica": 732.5
  }
}
```