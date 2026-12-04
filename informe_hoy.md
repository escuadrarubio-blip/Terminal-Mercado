# Informe Matutino de Inteligencia de Mercado (Sesión Diaria)
**Fecha de Ejecución:** 04 de diciembre de 2026  
**Mesa de Estrategia Macro y Microestructura de Mercado**

---

### 1. Titular Operativo y Diagnóstico de 1 Frase

> **Titular:** *Agotamiento del colchón de liquidez no bancaria y VIX en zona de fricción: la microestructura del mercado entra en fase de vulnerabilidad mecánica.*  
> **Diagnóstico:** Con la facilidad de repo inverso (ON RRP) prácticamente en cero (0,50 M$) y la TGA absorbiendo casi un billón de dólares, la liquidez neta del sistema se comprime a 5,775 billones de dólares, forzando al SPY (728,08) a navegar con un VIX tensionado en 21,77 y un posicionamiento de opciones predominantemente defensivo (Put/Call Ratio de 1,12).

---

### 2. Estado de la Liquidez y Macro (FED, Balance, Tipos)

Para comprender hacia dónde se dirige el precio de los activos de riesgo, primero debemos auditar la fontanería financiera (*plumbing*): **el balance agregado del banco central y las cuentas de financiamiento colateralizado**.

$$\text{Liquidez Neta} = \text{Balance Total FED} - \text{TGA (Cuenta General del Tesoro)} - \text{ON RRP (Repo Inverso)}$$

Desglosando los datos provistos:
*   **Balance Total de la FED:** 6.737.773,00 M$ (~6,738 billones de USD).
*   **TGA (Tesoro en la FED):** 962.700,00 M$ (~962,70 mil millones de USD).
*   **Facilidad ON RRP:** 0,504 M$ (residual / prácticamente cero).
*   **Liquidez Neta Efectiva:** **5,775 billones de USD**.
*   **Tasa de Fondos Federales (FEDFUNDS):** 3,88%.

#### La Mecánica Subyacente
El dato de mayor relevancia microestructural es la **extinción operativa del ON RRP (0,504 M$)**. Cuando el saldo del repo inverso era elevado, absorbía las emisiones de letras del Tesoro y el drenaje cuantitativo (QT) sin perjudicar a los bancos comerciales. Sin embargo, tal como se establece en los protocolos de auditoría de liquidez base: **al extinguirse el colchón del ON RRP, cada dólar que el Tesoro acumula en su cuenta corriente (TGA a 962.700 M$) y cada bono que no renueva la Reserva Federal drena directamente las reservas de los bancos comerciales**. 

Con una tasa de fondeo al 3,88% y reservas bancarias bajo presión de absorción del Tesoro, la capacidad de balance de los intermediarios primarios (*dealers*) para arbitrar y ofrecer liquidez pasiva en el libro de órdenes se encuentra estrangulada. No hay expansión de balance; el mercado opera con fricción de inventario.

---

### 3. Amplitud y Régimen de Mercado (SPY vs RSP, VIX, Cobre/Oro)

La aparente estabilidad de los índices ponderados por capitalización enmascara una divergencia estructural severa en la subasta:

1.  **Concentración Extrema (Ratio SPY / RSP = 3,312):**  
    El SPY cotiza en 728,08 frente a un RSP (Equal Weight) en 219,83. Un ratio de 3,312 refleja una desconexión histórica donde un grupo sumamente reducido de megacaps sostiene artificialmente el índice general, mientras la mediana de las acciones del S&P 500 experimenta dificultades. Cuando la amplitud se reduce a estos extremos, la estructura de mercado pierde robustez pasiva: basta que el flujo vendedor agresivo impacte en los líderes para que el índice pierda tracción en cascada.
2.  **Régimen de Volatilidad (VIX = 21,77):**  
    El VIX se instala de forma neta por encima del umbral estructural de 20. Este cruce no es cosmético: activa mandatos estatutarios de control de riesgo (umbrales de VaR en mesas de negociación). Con un VIX en 21,77, la superficie de volatilidad implícita se tensa y empuja a los creadores de mercado hacia un entorno de **Gamma Corta** marginal. En gamma corta, los creadores de mercado no amortiguan la volatilidad: venden futuros agresivamente cuando el precio cae y compran cuando sube, actuando como aceleradores procíclicos del movimiento.
3.  **Termómetro Macro-Económico (Ratio Cobre/Oro COPX/GLD = 0,1831 & High Yield HYG/IEI = 0,6676):**  
    El ratio Cobre/Oro colapsado en 0,1831 confirma una preferencia explícita de los inversores institucionales por activos refugio y cobertura monetaria (Oro) por encima de la demanda industrial de crecimiento cíclico (Cobre). En consonancia, el ratio crediticio de alto rendimiento frente a deuda soberana (HYG/IEI = 0,6676) refleja prudencia en los diferenciales de crédito corporativo.

---

### 4. Mapeo de Posicionamiento de Opciones (Zonas de Dolor, Muros de Puts y Calls)

Analizando la estructura de la cadena de derivados sobre el SPY para el vencimiento actual (**2026-12-04**):

*   **Precio Actual SPY:** 728,08.
*   **Put/Call Ratio de Volumen:** **1,1193**.
*   **Soporte Estructural (Muro de Puts / Max Put OI):** **Strike 700,0**.
*   **Resistencia Estructural (Muro de Calls / Max Call OI):** **Strike 750,0**.

```
[Muro de Puts: 700.0] <---- (728.08 SPY Actual) ----> [Muro de Calls: 750.0]
    Zona de Peligro             Pivote de Riesgo            Zona de Absorción
    Mecánico / Sweep              VIX > 21 / Gamma -          Vendedora Pasiva
```

#### Dinámica de Flujo y Cobertura Dinámica
*   **Iniciativa de Cobertura (PCR 1,1193):** La demanda neta de opciones de venta (Puts) supera la de compras (Calls). Esto indica que los participantes institucionales están pagando sobreprecio por protección a la baja ante el deterioro de la liquidez.
*   **Comportamiento de los Dealers:** Al estar el precio en 728,08, nos encontramos a media distancia del muro protector en 700,0. Si el precio comienza a deslizarse hacia los niveles de 720-715, los algoritmos de cobertura de delta de los creadores de mercado deberán cortocircuitar inventario en el mercado de futuros E-mini de manera forzada, profundizando las velas bajistas intradiarias.
*   **El Muro de 750,0:** Funciona como un techo casi inexpugnable para la sesión; cualquier rally hacia 740-750 enfrentará una masiva absorción pasiva y desvanecimiento de primas (*short call delta decay*).

---

### 5. Conclusión y Escenario Más Probable para la Sesión / Semana

**Conclusión Macro y Microestructural:**  
Nos encontramos ante una trampa de liquidez oculta por la concentración de las megacaps. La liquidez neta del sistema está comprimida (5,775 B$) y carece del amortiguador del repo inverso. La combinación de VIX por encima de 21 y un Put/Call ratio superior a 1,11 evidencia que el mercado se encuentra a un catalizador adverso de experimentar un barrido de liquidez hacia el soporte estructural.

**Escenario Más Probable:**
*   **Escenario Base (Sesgo Defensivo / Rango Asimétrico a la Baja):**  
    El SPY oscilará con fricción entre los 722 y los 734 puntos. Todo intento de rebote hacia la franja 732–736 carecerá de volumen genuino y tenderá a ser vendido por desapalancamiento institucional y coberturas delta.
*   **Disparador de Ruptura (Fusible de VaR):**  
    Si el SPY pierde la zona de consolidación local de 720, el mercado ingresará en una fase de aceleración bajista técnica hacia el **Muro de Puts en 700,0**, impulsado por el barrido automático de órdenes de los creadores de mercado para rebalancear su inventario vendido.
*   **Invalidez Bajista:**  
    Solo una recuperación sólida y sostenida por encima de 738, acompañada de un retroceso del VIX por debajo de 20, desactivaría la presión vendedora inmediata.

---

### 6. Bloque JSON de Salida Estructurada

```json
{
  "sesion": "2026-12-04",
  "regimen_macro": "Liquidez Restrictiva / Drenaje Directo de Reservas",
  "regimen_volatilidad": "Tensión de Balance / Gamma Corta Marginal (VIX > 20)",
  "sesgo_direccional": "Bajista / Defensivo",
  "niveles_clave": {
    "precio_actual": 728.08,
    "soporte_critico_muro_puts": 700.0,
    "resistencia_techo_muro_calls": 750.0,
    "pivote_inmediato_control": 720.0
  },
  "metricas_cuantitativas": {
    "liquidez_neta_billones_usd": 5.775,
    "vix": 21.77,
    "put_call_ratio_volumen": 1.1193,
    "ratio_amplitud_spy_rsp": 3.312,
    "saldo_on_rrp_millones": 0.504
  },
  "accion_estrategica": "Reducir exposición en largos beta, cubrir carteras ante picos de volatilidad y buscar ventas en testeos a resistencias intermedias (734-738) con objetivo primario en 720 y objetivo estructural en 700."
}
```